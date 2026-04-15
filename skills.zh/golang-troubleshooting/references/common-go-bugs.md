# 常见 Go Bug

→ 参见 `samber/cc-skills-golang@golang-safety` skill 了解 nil、slice 和 map 安全模式的深入内容。

## Nil 指针解引用

来自外部源的指针在解引用前**必须**检查。

这是最常见的 Go panic。堆栈跟踪会告诉你确切的行号。

```go
// 1. 未初始化的结构体字段
type Server struct {
    logger *log.Logger  // 如果构造函数中未设置则为 nil
}

// 2. 未检查的错误返回——如果 err != nil，val 可能为 nil/零值
val, err := doSomething()
val.Method()  // 如果 doSomething 返回了 nil val 和错误，则 panic

// 3. map 查找返回零值
m := map[string]*Config{}
cfg := m["missing"]  // cfg 为 nil
cfg.Timeout  // panic

// 4. 类型断言不使用 comma-ok
var i interface{} = "hello"
n := i.(int)        // panic
n, ok := i.(int)    // ok == false，不会 panic
```

## 接口 Nil 陷阱

**绝不**在接口可能包含类型化 nil指针时与 nil 比较。

接口中的类型化 nil指针**不等于** nil 接口：

```go
type MyError struct{ msg string }
func (e *MyError) Error() string { return e.msg }

func doWork() error {
    var err *MyError  // 类型化 nil 指针
    return err        // 返回了非 nil 接口，但内部包含 nil 指针！
}

func main() {
    if err := doWork(); err != nil {
        // 这里会执行——接口是非 nil 的
        fmt.Println(err)  // panic: Error() 中的 nil 指针
    }
}

// 修复：显式返回 nil，而不是返回类型化 nil 变量
func doWork() error {
    return nil
}
```

## `:=` 变量遮蔽

`:=` 简短声明会在内部作用域创建新变量，而不是给外部变量赋值。在遮蔽 `err` 时尤其危险，因为错误处理会静默失效。

```go
// 错误
func doWork() error {
    var err error
    if condition {
        result, err := someFunc() // BUG: 新的 err 变量，没有设置外部的 err
        if err != nil {
            return err
        }
        process(result)
    }
    return err // 永远是 nil——内部的 err 是不同变量
}

// 正确
func doWork() error {
    var err error
    if condition {
        var result ResultType
        result, err = someFunc() // 赋值给外部的 err
        if err != nil {
            return err
        }
        process(result)
    }
    return err
}
```

**检测：** `go vet -shadow` 或 `golang.org/x/tools/go/analysis/passes/shadow`。

## Slice 和 Map 陷阱

```go
// 1. nil map 写入会 panic
var m map[string]int
m["key"] = 1  // panic: assignment to entry in nil map
// 修复：m := make(map[string]int)
// 注意：nil map 读取没问题——会返回零值

// 2. Append 可能共享底层数组
a := []int{1, 2, 3}
b := a[:2]
b = append(b, 99)  // 覆盖了 a[2]!
// 修复：完整 slice 表达式——b := a[:2:2] 限制容量

// 3. 循环变量在 goroutine 中捕获（Go < 1.22）
for _, v := range items {
    go func() {
        process(v)  // v 是共享的，很可能是最后一个元素
    }()
}
// 修复：作为参数传递
for _, v := range items {
    go func(v Item) { process(v) }(v)
}
// 在 Go 1.22+ 中，循环变量是每次迭代独立的（无需修复）
```

## Defer 陷阱

```go
// 1. 参数在定义时立即求值
x := 1
defer fmt.Println(x)  // 打印 1，不是 2
x = 2

// 2. 循环中的 defer——直到函数返回才执行
for _, f := range files {
    file, _ := os.Open(f)
    defer file.Close()  // 所有 Close() 调用堆积到 return 时
}
// 修复：用闭包包裹
for _, f := range files {
    func() {
        file, _ := os.Open(f)
        defer file.Close()
        // 使用 file
    }()
}

// 3. 命名返回与 defer 的交互
func readFile() (err error) {
    f, err := os.Open("file.txt")
    if err != nil { return }
    defer func() {
        if closeErr := f.Close(); err == nil {
            err = closeErr  // 修改命名返回值
        }
    }()
    // ...
    return nil
}
```

## 错误处理陷阱

**静默吞掉错误**是"神秘" bug 的最常见来源：

```go
// 错误——静默失败
result, _ := doSomething()
json.Unmarshal(data, &config)
http.ListenAndServe(":8080", nil)

// 正确——处理或传播
result, err := doSomething()
if err != nil {
    return fmt.Errorf("doSomething: %w", err)
}
```

**查找被忽略的错误：**

```bash
go vet ./...

# 更彻底的方法
go install github.com/kisielk/errcheck@latest
errcheck ./...
```

**错误包装——使用 `%w`，而非 `%v`：**

```go
return fmt.Errorf("reading config from %s: %v", path, err)  // 错误——丢失错误链
return fmt.Errorf("reading config from %s: %w", path, err)  // 正确——保留 Is/As

// 检查特定错误——使用 errors.Is，而非 ==
if err == sql.ErrNoRows { ... }            // 错误——如果包装了就失效
if errors.Is(err, sql.ErrNoRows) { ... }   // 正确——遍历错误链

// 提取类型化错误
var pathErr *os.PathError
if errors.As(err, &pathErr) { ... }
```

## Context 误用

```go
// 1. 忘记取消——泄漏 goroutine
ctx, cancel := context.WithTimeout(ctx, 5*time.Second)
// 缺少：defer cancel()

// 2. 应该传播时使用 background context
go doWork(context.Background())  // 错误——无法从父级取消
go doWork(ctx)                   // 正确——尊重父级取消

// 3. 不检查 context 错误
err := doWork(ctx)
if err != nil {
    // 区分超时与其他错误
    if ctx.Err() == context.DeadlineExceeded {
        log.Printf("operation timed out")
    } else if ctx.Err() == context.Canceled {
        log.Printf("operation cancelled")
    } else {
        log.Printf("operation failed: %v", err)
    }
}

// 4. 后台工作超出请求 context 的生命周期
func handler(w http.ResponseWriter, r *http.Request) {
    // 错误——后台工作使用了请求 context，客户端断开时会被取消
    go processAsync(r.Context(), data)

    // 正确——为后台工作派生新 context（Go 1.21+）
    bgCtx := context.WithoutCancel(r.Context())
    go processAsync(bgCtx, data)
}
```

## 并发 Map 读/写（致命）

Map **绝不能**在没有同步的情况下并发访问。

与大多数 Go 运行时错误不同，并发 map 读/写是**致命错误**——**无法用 `recover()` 捕获**，会导致整个进程崩溃。在测试中很难捕获，因为它取决于时机。

```go
// 错误——致命：concurrent map read and map write
m := make(map[string]int)
go func() { m["key"] = 1 }()  // 并发写
go func() { _ = m["key"] }()  // 并发读——致命！

// 正确——使用 mutex 保护
var mu sync.RWMutex
m := make(map[string]int)
go func() { mu.Lock(); m["key"] = 1; mu.Unlock() }()
go func() { mu.RLock(); _ = m["key"]; mu.RUnlock() }()

// 或者对读多写少、key 集稳定的场景使用 sync.Map
```

**检测：** `go test -race ./...`——始终在 CI 中运行。

## 复制 sync 类型

Sync 类型**绝不能**被复制——使用指针接收者并通过指针传递。

所有 `sync` 类型（`Mutex`、`RWMutex`、`WaitGroup`、`Once`、`Cond`、`Map`、`Pool`）都不能被复制。通过值接收者、函数参数或结构体赋值复制它们会静默破坏同步。

```go
// 错误——值接收者复制了 Mutex
type Counter struct {
    mu    sync.Mutex
    count int
}

func (c Counter) Increment() { // BUG: 每次调用都复制了 mutex
    c.mu.Lock()
    c.count++
    c.mu.Unlock()
}

// 正确——指针接收者
func (c *Counter) Increment() {
    c.mu.Lock()
    defer c.mu.Unlock()
    c.count++
}
```

**检测：** `go vet` 检测 mutex 复制。适用于所有 sync 类型。

## WaitGroup.Add 放在 Goroutine 内部

如果 `wg.Add(1)` 在 goroutine 内部调用而不是在启动之前，`wg.Wait()` 可能在所有 goroutine 启动之前就返回了——这是一种竞态条件，大多数时候测试能通过但会间歇性失败。

```go
// 错误
var wg sync.WaitGroup
for i := 0; i < n; i++ {
    go func() {
        wg.Add(1) // BUG: 可能在 wg.Wait() 返回之后才执行
        defer wg.Done()
        doWork()
    }()
}
wg.Wait()

// 正确
var wg sync.WaitGroup
for i := 0; i < n; i++ {
    wg.Add(1) // 在启动 goroutine 之前调用
    go func() {
        defer wg.Done()
        doWork()
    }()
}
wg.Wait()
```

## HTTP 错误响应后缺少 Return

在用 `http.Error()` 写入错误后，代码会继续执行。这可能导致双重写入、响应损坏或执行本应跳过的逻辑。

```go
// 错误
func handler(w http.ResponseWriter, r *http.Request) {
    if !authorized(r) {
        http.Error(w, "Forbidden", http.StatusForbidden)
        // BUG: 缺少 return——handler 继续执行
    }
    doSensitiveAction(r)
}

// 正确
func handler(w http.ResponseWriter, r *http.Request) {
    if !authorized(r) {
        http.Error(w, "Forbidden", http.StatusForbidden)
        return
    }
    doSensitiveAction(r)
}
```

## JSON 陷阱

### 数字到 `interface{}` 变成 `float64`

当反序列化到 `map[string]interface{}` 或 `interface{}` 时，所有 JSON 数字变成 `float64`。类型断言为 `int` 会 panic。大整数（> 2^53）会静默丢失精度。

```go
// 错误
var result map[string]interface{}
json.Unmarshal([]byte(`{"id": 1234567890123456789}`), &result)
id := result["id"].(int) // PANIC: 它是 float64，不是 int

// 正确——使用类型化结构体（推荐）
type Response struct {
    ID int64 `json:"id"`
}

// 正确——必须使用 interface{} 时用 json.Number
dec := json.NewDecoder(bytes.NewReader(data))
dec.UseNumber()
var result map[string]interface{}
dec.Decode(&result)
id, _ := result["id"].(json.Number).Int64()
```

### 未导出字段被静默忽略

以小写字母开头的字段对 `encoding/json` 不可见。Marshal 产生空输出，Unmarshal 跳过它们——两种情况都不会报错。

```go
// 错误
type User struct {
    name  string `json:"name"`  // 未导出——被静默忽略！
    email string `json:"email"` // 未导出——被静默忽略！
}
u := User{name: "Alice", email: "alice@example.com"}
data, _ := json.Marshal(u) // data 是 "{}"——没有错误

// 正确
type User struct {
    Name  string `json:"name"`
    Email string `json:"email"`
}
```

**检测：** `go vet` 会在未导出字段带有 JSON 结构体标签时发出警告。

## `strings.Trim` 与 `strings.TrimPrefix`

`strings.Trim` 将第二个参数视为要从两端剥离的**字符集合**，而不是子串。这会过度剥离。

```go
// 错误
s := strings.Trim("application/json", "application/")
// 结果："js"——从两端剥离了集合 {a,p,l,i,c,t,o,n,/} 中的所有字符！

// 正确
s := strings.TrimPrefix("application/json", "application/")
// 结果："json"
```

使用 `strings.TrimPrefix`/`strings.TrimSuffix` 移除子串。只有在你打算剥离一组字符时才使用 `strings.Trim`。

## 字符串长度与索引

字符串上的 `len()` 返回字节数，不是字符数。索引返回一个字节。对于多字节 UTF-8 字符，这会给出错误计数，切片时破坏数据。

```go
s := "Hello, 世界"
fmt.Println(len(s))    // 13（字节），不是 9（字符）
fmt.Println(s[:8])     // "Hello, \xe4"——损坏了！截断了多字节 rune

// 修复：使用 utf8.RuneCountInString 计算字符数
fmt.Println(utf8.RuneCountInString(s)) // 9

// 修复：转换为 []rune 进行基于字符的切片
runes := []rune(s)
fmt.Println(string(runes[:8])) // "Hello, 世"

// 修复：使用 for-range 遍历字符（runes），而非字节
for _, r := range s { ... } // 遍历 rune
```

## `for` 循环中 `select`/`switch` 内的 `break`

在 `for` 循环内的 `select` 或 `switch` 中，裸 `break` 只退出 `select`/`switch`，不退出循环。

```go
// 错误
for {
    select {
    case msg := <-ch:
        if msg == "quit" {
            break // BUG: 只退出了 select，循环永远继续
        }
        process(msg)
    }
}

// 正确——使用带标签的 break
loop:
for {
    select {
    case msg := <-ch:
        if msg == "quit" {
            break loop // 退出 for 循环
        }
        process(msg)
    }
}
```

## `iota` 枚举零值

当 `iota` 从 0 开始时，类型的零值（来自未初始化变量、零值结构体字段或缺失的 JSON 字段）无法与第一个常量区分开。

```go
// 错误
type Status int
const (
    Active   Status = iota // 0——与零值相同！
    Inactive               // 1
)
type User struct {
    Status Status // 零值是 Active——但这是有意的吗？
}

// 正确——将 0 保留给"未知"
type Status int
const (
    StatusUnknown  Status = iota // 0——显式未设置哨兵
    StatusActive                 // 1
    StatusInactive               // 2
)
```

## `recover()` 仅在同一 Goroutine 中有效

`recover()` 只能捕获其被 defer 的 goroutine 中的 panic。子 goroutine 中的 panic 会崩溃整个程序——父 goroutine 无法捕获它。

```go
// 错误——main 中的 recover() 无法捕获子 goroutine 中的 panic
func main() {
    defer func() {
        if r := recover(); r != nil {
            fmt.Println("recovered:", r) // 永远不会执行到这里
        }
    }()
    go func() {
        panic("crash!") // 整个程序崩溃
    }()
    time.Sleep(time.Second)
}

// 正确——每个 goroutine 必须自行 recover
func main() {
    go func() {
        defer func() {
            if r := recover(); r != nil {
                log.Printf("goroutine recovered: %v", r)
            }
        }()
        panic("crash!") // 在 goroutine 内部恢复
    }()
    time.Sleep(time.Second)
}
```

## `os.Exit` 跳过 Deferred 函数

`os.Exit` 立即终止进程。没有 deferred 函数会执行——清理、刷新、关闭操作全部被跳过。`log.Fatal` 内部调用 `os.Exit(1)`，存在同样的问题。

```go
// 错误——deferred 清理永远不会运行
func main() {
    f, _ := os.Create("data.tmp")
    defer f.Close()       // 不会执行
    defer os.Remove(f.Name()) // 不会执行

    if err := process(); err != nil {
        log.Fatal(err) // 调用 os.Exit(1)——跳过所有 defer！
    }
}

// 正确——从 main 返回而不是直接 exit，或重构使 defer 能运行
func main() {
    if err := run(); err != nil {
        fmt.Fprintf(os.Stderr, "error: %v\n", err)
        os.Exit(1) // run() 返回时 defer 已经执行
    }
}

func run() error {
    f, _ := os.Create("data.tmp")
    defer f.Close()
    return process()
}
```

## `time.Time` 比较：`==` 与 `.Equal()`

`time.Time` 包含单调时钟读数。两个代表同一时刻的 `time.Time` 值可能不相等（`==`），如果一个有单调分量而另一个没有（例如一个来自 `time.Now()`，另一个从 JSON/数据库反序列化）。

```go
// 错误——同一时刻也可能失败
t1 := time.Now()
data, _ := t1.MarshalJSON()
var t2 time.Time
t2.UnmarshalJSON(data)
fmt.Println(t1 == t2) // false! t1 有单调分量，t2 没有

// 正确——.Equal() 忽略单调时钟
fmt.Println(t1.Equal(t2)) // true

// 同样：存储/比较时显式剥离单调分量
t1 = t1.Round(0) // 剥离单调读数
```

## `sql.Rows` 必须关闭

`sql.Rows` **必须**调用 `rows.Close()`——始终在查询后立即 defer。

忘记关闭 `sql.Rows` 会泄漏数据库连接。连接会一直保持到 `Rows` 被垃圾回收，但在高负载下连接池会先耗尽。

```go
// 错误——如果 rows 不关闭就会泄漏连接
rows, err := db.Query("SELECT id FROM users")
if err != nil { return err }
for rows.Next() {
    // ...
}
// rows 从未关闭——连接泄漏！

// 正确——始终 defer Close
rows, err := db.Query("SELECT id FROM users")
if err != nil { return err }
defer rows.Close()
for rows.Next() {
    // ...
}
if err := rows.Err(); err != nil { // 别忘了检查 rows.Err()
    return err
}
```

另外：单行查询使用 `db.QueryRow()`，非 SELECT 语句（INSERT、UPDATE、DELETE）使用 `db.Exec()`。对非 SELECT 使用 `db.Query()` 会泄漏连接，因为返回的 `Rows` 永远不会被迭代/关闭。

## 向已关闭的 Channel 写入会 Panic

向已关闭的 channel 发送数据会 panic。从已关闭的 channel 读取会立即返回零值（`ok == false`）。

```go
// 错误——panic: send on closed channel
ch := make(chan int, 1)
close(ch)
ch <- 1 // panic!

// 正确——只有发送方应该关闭，接收方绝不关闭
// 使用 done channel 或 context 来信号完成
func producer(ch chan<- int, done <-chan struct{}) {
    defer close(ch)
    for i := 0; ; i++ {
        select {
        case ch <- i:
        case <-done:
            return
        }
    }
}
```

**经验法则：** 只有发送方关闭 channel。如果有多个发送方，使用 `sync.Once` 或通过 `sync.WaitGroup` 协调。

## 已关闭 Channel 在 `select` 中导致忙循环

已关闭的 channel 始终可以接收（返回零值）。在 `select` 中，这导致 case 持续触发——CPU 燃烧的忙循环。

```go
// 错误——ch 关闭后，这个循环以 100% CPU 运行
for {
    select {
    case v := <-ch: // ch 关闭后持续触发
        process(v)   // 永远处理零值
    case <-done:
        return
    }
}

// 正确——关闭后将 channel 置为 nil
for {
    select {
    case v, ok := <-ch:
        if !ok {
            ch = nil // nil channel 在 select 中永远阻塞——禁用此 case
            continue
        }
        process(v)
    case <-done:
        return
    }
}
```

## 带 `default` 的 `select` 会空转 CPU

带 `default` case 的 `select` 永不阻塞。在 `for` 循环中，这创建了一个忙等待自旋循环，燃烧 CPU。

```go
// 错误——空转 100% CPU 等待消息
for {
    select {
    case msg := <-ch:
        process(msg)
    default:
        // 当 ch 没有数据时立即执行——紧密循环！
    }
}

// 正确——移除 default 以阻塞直到消息到达
for {
    select {
    case msg := <-ch:
        process(msg)
    case <-ctx.Done():
        return
    }
}

// 正确——如果需要非阻塞检查，添加小延迟或 ticker
for {
    select {
    case msg := <-ch:
        process(msg)
    default:
        time.Sleep(10 * time.Millisecond) // 让出 CPU
    }
}
```

## 整数转换静默截断

Go 的整数转换不检查溢出——它们静默截断。这在从用户输入或外部数据转换时尤其危险。

```go
// 错误——静默截断
var big int64 = 256
small := int8(big)
fmt.Println(small) // 0——静默溢出了！

var n int64 = math.MaxInt64
n32 := int32(n)
fmt.Println(n32) // -1——静默回绕了！

// 正确——转换前检查边界
func safeIntToInt32(n int64) (int32, error) {
    if n < math.MinInt32 || n > math.MaxInt32 {
        return 0, fmt.Errorf("value %d overflows int32", n)
    }
    return int32(n), nil
}
```

## `filepath.Join` 不能阻止路径穿越

`filepath.Join` 清理路径（解析 `..`）但不阻止逃逸基础目录。用户提供的路径可以穿越到预期根目录之外。

```go
// 错误——用户可以逃逸基础目录
base := "/srv/files"
userInput := "../../etc/passwd"
path := filepath.Join(base, userInput)
// path = "/etc/passwd"——逃逸了！

// 正确——验证结果留在基础目录内
func safePath(base, userInput string) (string, error) {
    path := filepath.Join(base, userInput)
    if !strings.HasPrefix(filepath.Clean(path), filepath.Clean(base)+string(os.PathSeparator)) {
        return "", fmt.Errorf("path traversal attempt: %s", userInput)
    }
    return path, nil
}
```

## 指针接收者接口实现

类型 `T` 的值无法满足要求 `*T` 接收者方法的接口。但 `*T` 同时满足要求 `T` 或 `*T` 方法的接口。

```go
type Sizer interface {
    Size() int
}

type File struct{ size int }
func (f *File) Size() int { return f.size } // 指针接收者

var s Sizer
s = File{}   // 编译错误：File 没有实现 Sizer（*File 实现了）
s = &File{}  // 正确——*File 有 Size 方法

// 这是因为编译器不能总是获取值的地址
// （例如 map 值、返回值）。指针接收者 = 需要指针。
```

## 热路径中的 `regexp.MustCompile`

长生命周期的 regexp **必须**在包级别编译一次——不在被反复调用的函数内部。短生命周期、只用一次的 regexp（例如 CLI 或测试中）可以内联使用。

`regexp.MustCompile` 每次调用都编译正则。在热路径（循环、HTTP handler）中，这很昂贵且浪费。

```go
// 错误——每次调用都重新编译正则
func isEmail(s string) bool {
    re := regexp.MustCompile(`^[a-zA-Z0-9._%+-]+@[a-zA-Z0-9.-]+\.[a-zA-Z]{2,}$`)
    return re.MatchString(s)
}

// 正确——在包级别编译一次
var emailRe = regexp.MustCompile(`^[a-zA-Z0-9._%+-]+@[a-zA-Z0-9.-]+\.[a-zA-Z]{2,}$`)

func isEmail(s string) bool {
    return emailRe.MatchString(s)
}
```

## `init()` 排序脆弱

`init()` 函数在包内按源文件顺序运行，在跨包时按依赖顺序运行。但依赖这个顺序会创建脆弱的、难以调试的初始化序列。同一文件中的多个 `init()` 从上到下运行，但跨文件时按文件名排序——添加一个文件就会改变顺序。

```go
// 错误——init() 依赖另一个 init() 先运行——脆弱！
var db *sql.DB

func init() {
    // 假设 config init() 已经运行了——脆弱！
    db, _ = sql.Open("postgres", config.DatabaseURL)
}

// 正确——使用显式初始化
func main() {
    cfg := loadConfig()
    db := setupDatabase(cfg)
    startServer(db)
}
```

优先在 `main()` 中显式初始化而不是使用 `init()`。只有真正自包含的设置（注册驱动、编解码器）才使用 `init()`。

## Map 迭代顺序是随机的

Go 故意随机化 map 迭代顺序。假设特定顺序的代码会产生不一致的结果。

```go
// 错误——每次运行输出顺序都不同
m := map[string]int{"a": 1, "b": 2, "c": 3}
for k, v := range m {
    fmt.Printf("%s=%d ", k, v) // 每次顺序不同！
}

// 正确——需要排序时对 key 排序
keys := make([]string, 0, len(m))
for k := range m {
    keys = append(keys, k)
}
sort.Strings(keys)
for _, k := range keys {
    fmt.Printf("%s=%d ", k, m[k])
}
```

这在测试中（非确定性输出比较）、序列化（非确定性 JSON/输出）和日志记录（令人困惑的 diff）中尤其危险。

## `switch` 中的 `fallthrough` 无条件执行

与 C 不同，Go 的 `switch` case 默认不穿透。但当你显式使用 `fallthrough` 时，它会**无条件执行下一个 case 体**——不会检查下一个 case 的条件。

```go
// 令人惊讶：fallthrough 不检查下一个条件
switch x := 5; {
case x > 10:
    fmt.Println(">10")
    fallthrough
case x > 0:
    fmt.Println(">0")
    fallthrough
case x < 0:
    fmt.Println("<0") // 执行了，尽管 5 不小于 0！
}
// 输出：>0, <0

// fallthrough 几乎不需要。优先列出多个值：
switch status {
case "active", "enabled":
    enable()
}
```
