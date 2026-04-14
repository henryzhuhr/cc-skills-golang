# I/O 与网络优化

网络和 I/O 瓶颈表现为 goroutine 阻塞在系统调用或等待响应。关键杠杆是连接复用、正确的超时设置和流式处理而非缓冲。

## HTTP Transport 配置

**诊断:** 1- `go tool pprof`（goroutine + 阻塞分析）——查找阻塞在 `net/http.(*Transport).dialConn` 或 `net/http.(*persistConn).readLoop` 的 goroutine；许多 goroutine 在此等待意味着连接池耗尽 2- `fgprof`——捕获 CPU 内和 CPU 外等待时间；查找即使 CPU 分析显示便宜但 HTTP 调用主导墙上时钟时间的情况 3- `go tool trace`——可视化 goroutine 生命周期；查找 goroutine 等待网络 I/O 而非处理的长间隔 4- Prometheus `go_goroutines`——监控生产环境 goroutine 计数；在稳定负载下持续上升表明来自配置不当的 HTTP 客户端的连接或 goroutine 泄漏

### 连接池

默认 `http.Transport` 的池设置保守——`MaxIdleConnsPerHost` 默认为 2。在高并发下，请求排队等待连接而非并行运行：

```go
// 错误——默认 transport，每个主机只有 2 个空闲连接
client := &http.Client{}

// 正确——为高并发服务间调用调优
var apiClient = &http.Client{
    Timeout: 30 * time.Second,
    Transport: &http.Transport{
        MaxIdleConns:          100,             // 所有主机的总空闲连接
        MaxIdleConnsPerHost:   20,              // 每个主机的空闲连接（默认只有 2！）
        MaxConnsPerHost:       50,              // 每个主机的总连接上限（0 = 无限制）
        IdleConnTimeout:       90 * time.Second,
        TLSHandshakeTimeout:  5 * time.Second,
        ResponseHeaderTimeout: 10 * time.Second,
    },
}
```

对于访问许多不同主机的网络爬虫，禁用 keep-alive 避免累积空闲连接：

```go
crawlerClient := &http.Client{
    Transport: &http.Transport{DisableKeepAlives: true},
}
```

### 超时设置

零值 `http.Client` 和 `http.Server` 没有超时设置。慢速或恶意对等方无限期保持连接打开，耗尽文件描述符和内存：

```go
// 服务器——始终设置超时以防止 Slowloris 攻击
server := &http.Server{
    Addr:         ":8080",
    Handler:      handler,
    ReadTimeout:  5 * time.Second,
    WriteTimeout: 10 * time.Second,
    IdleTimeout:  120 * time.Second,
}
```

### 排空响应体以复用连接

仅在完全读取响应体时，连接才会返回到池中。即使你不需要响应体，也要排空它：

```go
resp, err := client.Get(url)
if err != nil { return err }
defer resp.Body.Close()
_, _ = io.Copy(io.Discard, resp.Body) // 排空以启用连接复用
```

## 流式处理 vs 缓冲

**诊断:** 1- `go tool pprof -inuse_space`——查找来自 `io.ReadAll`、`bytes.Buffer.Grow` 或 `json.Unmarshal` 的大型单次分配（MB 级别）；这些表明在缓冲整个载荷而非流式处理

### 避免对大载荷使用 io.ReadAll

`io.ReadAll` 将整个流加载到内存中。对于大文件或 HTTP 响应，这会导致巨大的内存峰值：

```go
// 错误——2GB 文件 = 2GB 分配
data, _ := io.ReadAll(f)

// 正确——逐行处理，O(1) 内存
scanner := bufio.NewScanner(f)
for scanner.Scan() { processLine(scanner.Bytes()) }

// 正确——在 reader 和 writer 之间流式处理（32KB 内部缓冲区）
io.Copy(w, resp.Body)
```

对于小且有界的载荷（< 1MB），当大小已知时，`io.ReadAll` 是可以的。

### 流式 JSON

对于大 JSON 载荷使用 `json.NewDecoder` 而非 `json.Unmarshal`（后者缓冲整个响应体）：

```go
dec := json.NewDecoder(r)
for dec.More() {
    var item Item
    if err := dec.Decode(&item); err != nil { return err }
    process(item) // 一次处理一个
}
```

## JSON 性能

**诊断:** 1- `go tool pprof`（CPU 分析）——查找 `encoding/json.(*Decoder).Decode`、`reflect.Value.*` 或 `encoding/json.Marshal` 消耗大量 CPU；这些表明基于反射的 JSON 是瓶颈 2- `go test -bench -benchmem`——测量 marshal/unmarshal 的 ns/op 和 allocs/op；预期反射带来高分配计数；代码生成替代方案应显示 2-5 倍更少的分配

标准 `encoding/json` 包使用反射在运行时检查结构体字段。对于高吞吐服务，这产生大量 CPU 和分配开销。

**更快 JSON 的选项：**

- **自定义 `MarshalJSON`/`UnmarshalJSON`**——热路径类型的手写方法消除反射
- **代码生成库**——`easyjson`、`ffjson` 在构建时生成 marshal/unmarshal 方法，运行时无反射
- **直接替代品**——`github.com/goccy/go-json`、`github.com/json-iterator/go`、`github.com/bytedance/sonic` 提供 2-5 倍更好的性能
- **`encoding/json/v2`**（实验性）——比 v1 改进的性能

使用第三方 JSON 库时，请参考库的官方文档获取最新的 API 签名。

## Cgo 开销

**诊断:** 1- `go tool pprof`（CPU 分析 + threadcreate 分析）——查找消耗 CPU 的 `runtime.cgocall` 或 `runtime.asmcgocall`；高 threadcreate 计数意味着 cgo 调用将 goroutine 固定到 OS 线程 2- `go test -bench`——基准测试 cgo 调用循环 vs 纯 Go 等效版本；预期每次 cgo 穿越约 50-100ns 开销

每个通过 cgo 的 Go-to-C 调用由于栈切换、信号掩码操作和调度器协调花费约 50-100ns：

```go
// 错误——紧循环中每个元素的 cgo 开销占主导
for i, v := range values {
    values[i] = float64(C.sqrt(C.double(v))) // 每次调用 ~100ns 开销
}

// 正确——使用纯 Go 标准库（math.Sqrt 和 C 一样快且可内联）
for i, v := range values { values[i] = math.Sqrt(v) }

// 正确——当 C 代码不可避免时批量处理
C.batch_sqrt((*C.double)(&values[0]), C.int(len(values))) // 分摊开销
```

额外的 cgo 成本：goroutine 被固定到 OS 线程，C 代码无法被抢占（可能延迟 GC），边界处阻止函数内联。

## 缓冲 I/O

**诊断:** 1- `go test -bench`——基准测试缓冲 vs 非缓冲 I/O；预期由于减少系统调用次数带来 3-10 倍改进 2- `go tool trace`——查找快速连续出现的频繁短系统调用（`pread`、`pwrite`）；许多小 I/O 操作表明非缓冲访问

无缓冲的文件读/写每次操作发出一个系统调用。`bufio.Reader` 和 `bufio.Writer` 批量处理小操作，将系统调用减少 10 倍或更多：

```go
// 错误——每行一个系统调用
for _, line := range lines { f.WriteString(line + "\n") }

// 正确——缓冲，将写入批量化为更大的块
w := bufio.NewWriter(f)
for _, line := range lines { w.WriteString(line + "\n") }
w.Flush()
```

## 并发多阶段管道

**诊断:** 1- `go tool trace`——可视化各阶段的资源利用；查找顺序空闲间隔，此时 CPU、磁盘或网络在一个资源忙时处于空闲 2- `go tool pprof`（CPU + goroutine 分析）——确认每个阶段饱和不同的资源；如果多个阶段竞争同一资源（例如都是 CPU 密集型），并发不会有帮助

在罕见的场景中，当每个管道阶段饱和不同的资源（CPU、磁盘 I/O、网络）时，并发运行阶段而非顺序执行可以提高吞吐量——即使在阶段之间使用批处理。

### 不寻常的场景

假设处理记录：阶段 A 压缩（CPU 密集型），阶段 B 写入磁盘（I/O 密集型），阶段 C 上传到网络（网络密集型）。顺序执行浪费资源：

```
时间:    0       10      20      30      40      50
CPU:     AAAAAAAAAA|..........|..........|..........|
磁盘:    ..........|BBBBBBBBBB|..........|..........|
网络:    ..........|..........|CCCCCCCCCC|..........|
```

并发阶段让资源并行工作：

```
时间:    0       10      20      30      40      50
CPU:     AAAAAAAAAA|AA........|
磁盘:    ..........|BBBBBBBBBB|BB........|
网络:    ..........|..........|CCCCCCCCCC|CC........|
```

**代码模式：**

```go
// 每个阶段在自己的 goroutine 中运行，受通道缓冲区限制
compressedCh := make(chan []byte, 100)    // A → B 缓冲区
uploadedCh := make(chan bool, 100)        // B → C 缓冲区

// 阶段 A: CPU 密集型压缩
go func() {
    for record := range inputCh {
        compressed := compress(record)    // 饱和 CPU
        compressedCh <- compressed
    }
    close(compressedCh)
}()

// 阶段 B: I/O 密集型磁盘写入
go func() {
    for compressed := range compressedCh {
        diskFile.Write(compressed)        // 饱和磁盘 I/O
        uploadedCh <- true
    }
    close(uploadedCh)
}()

// 阶段 C: 网络密集型上传
go func() {
    for <-uploadedCh {
        client.Post(uploadURL, ...)       // 饱和网络
    }
}()
```

每个阶段的批处理，总吞吐量 = min(A_吞吐量, B_吞吐量, C_吞吐量)。没有并发时，吞吐量 = 阶段的顺序总和。**仅当瓶颈不重叠时，并发阶段才有帮助。**

### 何时使用（何时不使用）

**仅当以下所有条件都为真时才使用并发管道：**

1. **资源饱和可预测且不重叠**——你测量到 A 饱和一个资源（例如 CPU = 95%），B 饱和另一个（磁盘 I/O = 90%），C 饱和第三个（网络 = 85%）。重叠的饱和意味着并发没有收益。
2. **瓶颈转移不损害延迟**——处理顺序不重要，或者记录可以在阶段之间无序流动。
3. **缓冲开销可接受**——阶段间通道消耗内存。对于大记录，通道缓冲区可能溢出系统限制。
4. **你已经基准测试了替代方案**——对顺序和并发版本都做性能分析。顺序 + 批处理通常胜出，因为它更简单且避免上下文切换开销。

**在以下情况避免并发管道：**

- **记录必须有序**——并发处理可能重排序记录；如果下游期望有序，你需要抵消速度提升的同步。
- **资源重叠**——如果 A 和 B 都竞争 CPU（例如都压缩），并发导致上下文切换开销而无资源利用增益。
- **延迟比吞吐量更重要**——单个记录现在并行穿过 3 个阶段，增加每记录延迟。
- **内存紧张**——每个阶段的通道缓冲区是一个内存预算；深度缓冲的通道会耗尽可用 RAM。

→ 参见 `samber/cc-skills-golang@golang-concurrency` 技能了解详细的通道模式和何时使用工作池。

## 批量操作

**诊断:** 1- `go test -bench`——基准测试单项 vs 批量操作；当分摊每次操作开销（系统调用、往返）时，预期吞吐量 N 倍改进 2- `go tool trace`——查找重复的短网络/磁盘操作，之间有空闲间隔；这些间隔代表批处理可消除的浪费往返时间

批处理将每次操作开销（系统调用、网络往返、事务成本）分摊到许多项。该模式适用于各处：I/O、数据库、网络甚至内存中处理。

### 数据库：批量插入而非逐行

一次插入 1,000 行意味着 1,000 次往返、1,000 次查询解析和 1,000 次事务提交。单次批量插入一次往返搞定：

```go
// 错误——1,000 次往返，~500ms
for _, user := range users {
    db.Exec("INSERT INTO users (name, email) VALUES ($1, $2)", user.Name, user.Email)
}

// 正确——1 次往返使用多行 VALUES，~5ms
const batchSize = 1000
for i := 0; i < len(users); i += batchSize {
    end := min(i+batchSize, len(users))
    batch := users[i:end]
    // 构建多行 INSERT 或使用 COPY 协议
    tx, _ := db.Begin()
    stmt, _ := tx.Prepare(pq.CopyIn("users", "name", "email"))
    for _, u := range batch { stmt.Exec(u.Name, u.Email) }
    stmt.Exec()
    tx.Commit()
}
```

→ 参见 `samber/cc-skills-golang@golang-database` 技能了解详细的批量模式和连接池配置。

### HTTP：批量 API 调用

发送一个包含 N 个项的请求，而非 N 个独立的 HTTP 请求（当 API 支持时）：

```go
// 错误——100 次 HTTP 往返
for _, id := range ids {
    resp, _ := client.Get(fmt.Sprintf("/api/users/%s", id))
    // ...
}

// 正确——1 次 HTTP 请求包含所有 ID
resp, _ := client.Post("/api/users/batch", "application/json",
    bytes.NewReader(marshalIDs(ids)))
```

### 通道：从流中批量处理

从通道累积项并批量处理以减少每项开销：

```go
func batchProcessor(in <-chan Item, batchSize int) {
    batch := make([]Item, 0, batchSize)
    ticker := time.NewTicker(100 * time.Millisecond) // 超时也刷新
    defer ticker.Stop()
    for {
        select {
        case item, ok := <-in:
            if !ok { flush(batch); return }
            batch = append(batch, item)
            if len(batch) >= batchSize { flush(batch); batch = batch[:0] }
        case <-ticker.C:
            if len(batch) > 0 { flush(batch); batch = batch[:0] }
        }
    }
}
```
