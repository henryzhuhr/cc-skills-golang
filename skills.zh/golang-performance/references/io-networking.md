Here's the translated markdown:

# I/O 与网络优化

网络和 I/O 瓶颈通常表现为 goroutine 阻塞在系统调用上或等待响应。关键调节因素是连接复用、合理的超时设置，以及用流式处理替代缓冲。

## HTTP Transport 配置

**诊断：** 1- `go tool pprof`（goroutine + block profile）——查找阻塞在 `net/http.(*Transport).dialConn` 或 `net/http.(*persistConn).readLoop` 上的 goroutine；大量 goroutine 在此等待意味着连接池耗尽 2- `fgprof` ——同时捕获 on-CPU 和 off-CPU 等待时间；即使 CPU profile 显示 HTTP 调用开销很低，也要看 wall-clock 时间是否被其主导 3- `go tool trace` ——可视化 goroutine 生命周期；查找 goroutine 等待网络 I/O 而非进行处理的长时间间隙 4- Prometheus `go_goroutines` ——监控生产环境中的 goroutine 数量；在稳定负载下持续增长表明存在因 HTTP 客户端配置不当导致的连接或 goroutine 泄漏

### 连接池

默认的 `http.Transport` 使用保守的池设置——`MaxIdleConnsPerHost` 默认为 2。在高并发场景下，请求会排队等待连接而不是并行执行：

```go
// ✗ Bad — 默认 transport，每个主机只有 2 个空闲连接
client := &http.Client{}

// ✓ Good — 针对高并发的服务间调用进行调优
var apiClient = &http.Client{
    Timeout: 30 * time.Second,
    Transport: &http.Transport{
        MaxIdleConns:          100,             // 所有主机的总空闲连接数
        MaxIdleConnsPerHost:   20,              // 每主机的空闲连接数（默认只有 2！）
        MaxConnsPerHost:       50,              // 限制每主机的总连接数（0 = 不限制）
        IdleConnTimeout:       90 * time.Second,
        TLSHandshakeTimeout:  5 * time.Second,
        ResponseHeaderTimeout: 10 * time.Second,
    },
}
```

对于访问大量不同主机的网页爬虫，禁用 keep-alive 以避免累积空闲连接：

```go
crawlerClient := &http.Client{
    Transport: &http.Transport{DisableKeepAlives: true},
}
```

### 超时

零值的 `http.Client` 和 `http.Server` **没有**任何超时设置。缓慢或恶意的对端会无限期保持连接打开，耗尽文件描述符和内存：

```go
// Server — 始终设置超时以防止 Slowloris 攻击
server := &http.Server{
    Addr:         ":8080",
    Handler:      handler,
    ReadTimeout:  5 * time.Second,
    WriteTimeout: 10 * time.Second,
    IdleTimeout:  120 * time.Second,
}
```

### 排空响应体以复用连接

只有当响应体被完全读取后，连接才会被归还到连接池。即使你不需要响应体，也要排空它：

```go
resp, err := client.Get(url)
if err != nil { return err }
defer resp.Body.Close()
_, _ = io.Copy(io.Discard, resp.Body) // 排空以启用连接复用
```

## 流式处理 vs 缓冲

**诊断：** 1- `go tool pprof -inuse_space` ——查找来自 `io.ReadAll`、`bytes.Buffer.Grow` 或 `json.Unmarshal` 的大型单次分配（MB 级别）；这表明在缓冲整个载荷而非流式处理

### 避免对大载荷使用 io.ReadAll

`io.ReadAll` 会将整个流加载到内存中。对于大文件或 HTTP 响应，这会导致严重的内存尖峰：

```go
// ✗ Bad — 2GB 文件 = 2GB 分配
data, _ := io.ReadAll(f)

// ✓ Good — 逐行处理，O(1) 内存
scanner := bufio.NewScanner(f)
for scanner.Scan() { processLine(scanner.Bytes()) }

// ✓ Good — 在 reader 和 writer 之间流式传输（内部缓冲区 32KB）
io.Copy(w, resp.Body)
```

`io.ReadAll` 对于小型、有界的载荷（< 1MB）且大小已知的场景是合适的。

### 流式 JSON 处理

对大 JSON 载荷使用 `json.NewDecoder` 而非 `json.Unmarshal`（后者会缓冲整个响应体）：

```go
dec := json.NewDecoder(r)
for dec.More() {
    var item Item
    if err := dec.Decode(&item); err != nil { return err }
    process(item) // 每次处理一个条目
}
```

## JSON 性能

**诊断：** 1- `go tool pprof`（CPU profile）——查找 `encoding/json.(*Decoder).Decode`、`reflect.Value.*` 或 `encoding/json.Marshal` 占用大量 CPU；这表明基于反射的 JSON 处理成为了瓶颈 2- `go test -bench -benchmem` ——测量 marshal/unmarshal 的 ns/op 和 allocs/op；预期反射方案会产生大量分配；代码生成方案应显示 2-5 倍更少的分配

标准 `encoding/json` 包在运行时使用反射来检查结构体字段。对于高吞吐服务，这会产生显著的 CPU 和分配开销。

**更快的 JSON 方案：**

- **自定义 `MarshalJSON`/`UnmarshalJSON`** ——热路径类型的手写方法可消除反射
- **代码生成库** ——`easyjson`、`ffjson` 在构建时生成 marshal/unmarshal 方法，运行时无反射
- **直接替换库** ——`github.com/goccy/go-json`、`github.com/json-iterator/go`、`github.com/bytedance/sonic` 提供 2-5 倍的性能提升
- **`encoding/json/v2`**（实验性）——相比 v1 有更好的性能

使用第三方 JSON 库时，请参考该库的官方文档以获取最新的 API 签名和使用方式。

## Cgo 开销

**诊断：** 1- `go tool pprof`（CPU profile + threadcreate profile）——查找消耗 CPU 的 `runtime.cgocall` 或 `runtime.asmcgocall`；threadcreate 计数高意味着 cgo 调用正在将 goroutine 绑定到 OS 线程 2- `go test -bench` ——对 cgo 调用循环与等效的纯 Go 实现进行基准测试；预期每次 cgo 跨越有约 50-100ns 的开销

每个通过 cgo 的 Go-to-C 调用因栈切换、信号掩码操作和调度器协调而产生约 50-100ns 的开销：

```go
// ✗ Bad — cgo 每次调用的开销在紧密循环中占主导地位
for i, v := range values {
    values[i] = float64(C.sqrt(C.double(v))) // 每次调用约 100ns 开销
}

// ✓ Good — 使用纯 Go 标准库（math.Sqrt 和 C 一样快且可内联）
for i, v := range values { values[i] = math.Sqrt(v) }

// ✓ Good — 当无法避免使用 C 代码时进行批量处理
C.batch_sqrt((*C.double)(&values[0]), C.int(len(values))) // 摊薄每次调用的开销
```

cgo 的额外成本：goroutine 被绑定到 OS 线程、C 代码无法被抢占（可能延迟 GC），且在调用边界处阻止函数内联。

## 缓冲 I/O

**诊断：** 1- `go test -bench` ——对缓冲与非缓冲 I/O 进行基准测试；预期因减少系统调用次数可获得 3-10 倍的性能提升 2- `go tool trace` ——查找连续频繁的短时系统调用（`pread`、`pwrite`）；大量微小的 I/O 操作表明使用了非缓冲访问

非缓冲的文件读/写操作会为每次操作发起一个系统调用。`bufio.Reader` 和 `bufio.Writer` 将小操作批量化，可减少 10 倍以上的系统调用：

```go
// ✗ Bad — 每行一次系统调用
for _, line := range lines { f.WriteString(line + "\n") }

// ✓ Good — 缓冲写入，将写操作批量化为更大的块
w := bufio.NewWriter(f)
for _, line := range lines { w.WriteString(line + "\n") }
w.Flush()
```

## 并发多阶段管道

**诊断：** 1- `go tool trace` ——可视化各阶段的资源利用率；查找顺序执行的空闲间隙——当某个资源（CPU、磁盘、网络）忙碌时，其他资源处于空闲状态 2- `go tool pprof`（CPU + goroutine profile）——确认每个阶段饱和的是**不同的**资源；如果多个阶段竞争同一资源（如两者都是 CPU 密集型），并发不会有幫助

在罕见场景下，管道各阶段分别饱和**不同的**资源（CPU、磁盘 I/O、网络），此时并发运行各阶段而非顺序执行可以提高吞吐量——即使阶段之间有批处理。

### 什么是"罕见场景"

假设需要处理记录：阶段 A 压缩（CPU 密集型）、阶段 B 写入磁盘（I/O 密集型）、阶段 C 上传到网络（网络密集型）。顺序执行会浪费资源：

```
Time:    0       10      20      30      40      50
CPU:     AAAAAAAAAA|..........|..........|..........|
Disk:    ..........|BBBBBBBBBB|..........|..........|
Network: ..........|..........|CCCCCCCCCC|..........|
```

并发阶段让资源可以并行工作：

```
Time:    0       10      20      30      40      50
CPU:     AAAAAAAAAA|AA........|
Disk:    ..........|BBBBBBBBBB|BB........|
Network: ..........|..........|CCCCCCCCCC|CC........|
```

**代码模式：**

```go
// 每个阶段运行在独立的 goroutine 中，由 channel 缓冲区限制
compressedCh := make(chan []byte, 100)    // A → B 缓冲区
uploadedCh := make(chan bool, 100)        // B → C 缓冲区

// 阶段 A：CPU 密集型压缩
go func() {
    for record := range inputCh {
        compressed := compress(record)    // 饱和 CPU
        compressedCh <- compressed
    }
    close(compressedCh)
}()

// 阶段 B：I/O 密集型磁盘写入
go func() {
    for compressed := range compressedCh {
        diskFile.Write(compressed)        // 饱和磁盘 I/O
        uploadedCh <- true
    }
    close(uploadedCh)
}()

// 阶段 C：网络密集型上传
go func() {
    for <-uploadedCh {
        client.Post(uploadURL, ...)       // 饱和网络
    }
}()
```

每个阶段带批处理的情况下，总吞吐量 = min(A_throughput, B_throughput, C_throughput)。不并发时，吞吐量 = 各阶段的顺序总和。**只有当瓶颈不重叠时，并发阶段才有效。**

### 何时使用（何时不用）

**只有当以下所有条件都满足时，才使用并发管道：**

1. **资源饱和是可预测且不重叠的**——你已测量确认 A 饱和一种资源（如 CPU = 95%）、B 饱和另一种（磁盘 I/O = 90%）、C 饱和第三种（网络 = 85%）。重叠饱和意味着并发没有额外收益。
2. **瓶颈偏移不会损害延迟**——处理顺序无关紧要，或者记录可以乱序流经各阶段。
3. **缓冲开销可接受**——阶段间的 channel 会消耗内存。对于大记录，channel 缓冲区可能溢出系统限制。
4. **你已经对替代方案做了基准测试**——对顺序版本和并发版本都做 profile 测试。顺序 + 批处理往往更优，因为更简单且避免了上下文切换开销。

**以下情况避免使用并发管道：**

- **记录必须有序**——并发处理可能导致记录乱序；如果下游要求有序，你需要同步机制，这会抵消加速效果。
- **资源重叠**——如果 A 和 B 都竞争 CPU（如两者都做压缩），并发只会增加上下文切换开销，没有资源利用率收益。
- **延迟比吞吐更重要**——单个记录现在要经过 3 个并行阶段，增加了单条记录的延迟。
- **内存紧张**——每个阶段的 channel 缓冲区都是一个内存预算；深度缓冲的 channel 可能耗尽可用 RAM。

→ 详见 `samber/cc-skills-golang@golang-concurrency` skill 中的 channel 模式详解，以及何时使用 worker pool 替代。

## 批处理操作

**诊断：** 1- `go test -bench` ——对单条操作与批处理操作进行基准测试；预期在摊薄每次操作开销（系统调用、往返延迟）时，吞吐量可提升 N 倍 2- `go tool trace` ——查找重复的短时网络/磁盘操作及其间的空闲间隙；这些间隙代表了可通过批处理消除的浪费的往返时间

批处理将每次操作的开销（系统调用、网络往返、事务开销）摊薄到多个条目上。该模式适用于所有场景：I/O、数据库、网络，甚至内存中的处理。

### 数据库：批量插入而非逐行插入

逐行插入 1,000 条记录意味着 1,000 次网络往返、1,000 次查询解析和 1,000 次事务提交。而单次批量插入只需一次往返：

```go
// ✗ Bad — 1,000 次往返，约 500ms
for _, user := range users {
    db.Exec("INSERT INTO users (name, email) VALUES ($1, $2)", user.Name, user.Email)
}

// ✓ Good — 1 次往返，多行 VALUES，约 5ms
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

→ 详见 `samber/cc-skills-golang@golang-database` skill 中的批量模式详解和连接池配置。

### HTTP：批量 API 调用

当 API 支持时，用一次包含 N 个条目的请求替代 N 次独立的 HTTP 请求：

```go
// ✗ Bad — 100 次 HTTP 往返
for _, id := range ids {
    resp, _ := client.Get(fmt.Sprintf("/api/users/%s", id))
    // ...
}

// ✓ Good — 1 次 HTTP 请求，包含所有 ID
resp, _ := client.Post("/api/users/batch", "application/json",
    bytes.NewReader(marshalIDs(ids)))
```

### Channel：从流中批处理

从 channel 累积条目并批量处理，以减少每条条目的开销：

```go
func batchProcessor(in <-chan Item, batchSize int) {
    batch := make([]Item, 0, batchSize)
    ticker := time.NewTicker(100 * time.Millisecond) // 超时时也要刷新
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