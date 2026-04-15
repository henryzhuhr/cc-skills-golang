# Go 版本现代化

## Go 1.21 现代化项（2023 年 8 月）

Changelog: <https://go.dev/doc/go1.21>

### 使用内建 `min`、`max`、`clear` _(Go 1.21+)_

移除自定义实现。`min`/`max` 适用于任意有序类型，并支持可变参数：

```go
// Before
func minInt(a, b int) int {
    if a < b { return a }
    return b
}
x := minInt(a, b)

// After (Go 1.21+)
x := min(a, b)
smallest := min(a, b, c, d)
```

`clear` 可将 map 和 slice 清零：

```go
// Before
for k := range m { delete(m, k) }

// After (Go 1.21+)
clear(m)
```

### 使用 `log/slog` 替代第三方 logger _(Go 1.21+)_

`log/slog` 是标准库中的结构化日志包。新代码**应当**优先使用 `slog`，而不是 `zap`、`logrus` 或 `zerolog`。

```go
// Before: zap
logger, _ := zap.NewProduction()
logger.Info("request handled", zap.String("method", r.Method), zap.Int("status", status))

// Before: logrus
logrus.WithFields(logrus.Fields{"method": r.Method, "status": status}).Info("request handled")

// After (Go 1.21+): slog
slog.Info("request handled", "method", r.Method, "status", status)
// Or with type-safe attributes:
slog.Info("request handled", slog.String("method", r.Method), slog.Int("status", status))
```

**迁移建议**：对于已经深度依赖第三方 logger 的现有项目，迁移属于可选项。对于新项目，优先选择 `slog`。`samber/slog-*` 生态提供了多种 handler，可将 slog 输出路由到不同后端。Go 1.24 新增了 `slog.DiscardHandler`，可用于静默 logger。

### 使用 `slices` 包替代 `sort` 和手写循环 _(Go 1.21+)_

```go
// Before
sort.Strings(names)
sort.Slice(users, func(i, j int) bool { return users[i].Name < users[j].Name })

// After (Go 1.21+)
slices.Sort(names)
slices.SortFunc(users, func(a, b User) int { return cmp.Compare(a.Name, b.Name) })
```

```go
// Before: manual search
found := false
for _, v := range items { if v == target { found = true; break } }

// After (Go 1.21+)
found := slices.Contains(items, target)
```

```go
// Before: manual clone
clone := append([]string(nil), original...)

// After (Go 1.21+)
clone := slices.Clone(original)
```

### 使用 `maps` 包 _(Go 1.21+)_

```go
// Before
clone := make(map[string]int, len(original))
for k, v := range original { clone[k] = v }

// After (Go 1.21+)
clone := maps.Clone(original)
```

### 使用 `cmp.Or` 处理默认值 _(Go 1.22+)_

```go
// Before
addr := os.Getenv("ADDR")
if addr == "" { addr = ":8080" }

// After (Go 1.22+)
addr := cmp.Or(os.Getenv("ADDR"), ":8080")
```

### 使用 `sync.OnceFunc`、`sync.OnceValue`、`sync.OnceValues` _(Go 1.21+)_

```go
// Before
var (
    once   sync.Once
    client *http.Client
)
func getClient() *http.Client {
    once.Do(func() { client = &http.Client{Timeout: 10 * time.Second} })
    return client
}

// After (Go 1.21+)
var getClient = sync.OnceValue(func() *http.Client {
    return &http.Client{Timeout: 10 * time.Second}
})
```

### 使用增强版 `context` 函数 _(Go 1.21+)_

```go
ctx := context.WithoutCancel(parent)          // 从父 context 的取消信号中分离
ctx, cancel := context.WithTimeoutCause(parent, 5*time.Second, errTimeout)
ctx, cancel := context.WithDeadlineCause(parent, deadline, errDeadline)
stop := context.AfterFunc(ctx, func() { cleanup() })
```

---

## Go 1.22 现代化项（2024 年 2 月）

Changelog: <https://go.dev/doc/go1.22>

### 应当对整数使用 `range` _(Go 1.22+)_

```go
// Before
for i := 0; i < n; i++ { process(i) }

// After (Go 1.22+)
for i := range n { process(i) }

// When index isn't needed
for range 10 { fmt.Println("hello") }
```

### 删除循环变量影子副本 _(Go 1.22+)_

Go 1.22 改变了循环变量语义：每次迭代都会创建一个新变量。因此在 Go 1.22+ 代码库中，应删除用于避免闭包 bug 的循环变量捕获副本（`v := v`）。

**要求**：`go.mod` 中的 `go` 指令必须是 `go 1.22` 或更高版本，才能具备这一行为。

```go
// Before (Go < 1.22)
for _, v := range items {
    v := v // shadow copy to avoid closure bug
    go func() { process(v) }()
}

// After (Go 1.22+): safe by default
for _, v := range items {
    go func() { process(v) }()
}
```

### `math/rand` 必须替换为 `math/rand/v2` _(Go 1.22+)_

```go
// Before
import "math/rand"
rand.Seed(time.Now().UnixNano()) // no longer needed
n := rand.Intn(100)

// After (Go 1.22+)
import "math/rand/v2"
n := rand.IntN(100) // IntN, not Intn
```

`math/rand/v2` 的关键变化：

- 不再需要全局 seed，会自动完成播种
- `Intn` -> `IntN`，`Int63n` -> `Int64N`（名称已变更）
- 提供 `rand.N[T]()` 泛型函数，适用于任意整数类型
- 算法更优（ChaCha8、PCG）
- `Read` 已移除，随机字节应使用 `crypto/rand`

### 使用增强版 `net/http` 路由 _(Go 1.22+)_

```go
// Before: gorilla/mux or chi
r := mux.NewRouter()
r.HandleFunc("/users/{id}", getUser).Methods("GET")

// After (Go 1.22+): stdlib
mux := http.NewServeMux()
mux.HandleFunc("GET /users/{id}", getUser)

func getUser(w http.ResponseWriter, r *http.Request) {
    id := r.PathValue("id")
}
```

### 使用 `strings.CutPrefix` 和 `strings.CutSuffix` _(Go 1.20+)_

```go
// Before
if strings.HasPrefix(s, "Bearer ") {
    token := strings.TrimPrefix(s, "Bearer ")
}

// After (Go 1.20+)
if token, ok := strings.CutPrefix(s, "Bearer "); ok {
    // use token
}
```

### 使用 `reflect.TypeFor[T]()` _(Go 1.22+)_

```go
// Before
t := reflect.TypeOf((*MyInterface)(nil)).Elem()

// After (Go 1.22+)
t := reflect.TypeFor[MyInterface]()
```

### 使用 `database/sql.Null[T]` _(Go 1.22+)_

```go
// Before
var name sql.NullString
var age  sql.NullInt64

// After (Go 1.22+)
var name sql.Null[string]
var age  sql.Null[int64]
```

---

## Go 1.23 现代化项（2024 年 8 月）

Changelog: <https://go.dev/doc/go1.23>

### 使用 iterators（对函数使用 `range`） _(Go 1.23+)_

Go 1.23 通过 `iter` 包引入了 range-over-func：

```go
// Before: collect all results into a slice
func AllUsers(db *sql.DB) ([]User, error) {
    rows, err := db.Query("SELECT ...")
    if err != nil { return nil, err }
    defer rows.Close()
    var users []User
    for rows.Next() {
        var u User
        rows.Scan(&u.ID, &u.Name)
        users = append(users, u)
    }
    return users, rows.Err()
}

// After (Go 1.23+): lazy iteration
func AllUsers(db *sql.DB) iter.Seq2[User, error] {
    return func(yield func(User, error) bool) {
        rows, err := db.Query("SELECT ...")
        if err != nil { yield(User{}, err); return }
        defer rows.Close()
        for rows.Next() {
            var u User
            if err := rows.Scan(&u.ID, &u.Name); err != nil {
                yield(User{}, err); return
            }
            if !yield(u, nil) { return }
        }
        if err := rows.Err(); err != nil { yield(User{}, err) }
    }
}
```

### 使用基于 iterator 的 `slices` 和 `maps` 函数 _(Go 1.23+)_

```go
// Sorted keys via iterator
for k := range slices.Sorted(maps.Keys(m)) {
    fmt.Println(k, m[k])
}

// Collect iterator into slice
users := slices.Collect(maps.Values(userMap))

// Chunk a slice into batches
for chunk := range slices.Chunk(items, 100) {
    processBatch(chunk)
}
```

### 使用 `unique` 包做值驻留 _(Go 1.23+)_

```go
// Before: manual string interning
var mu sync.Mutex
var interned = make(map[string]string)

// After (Go 1.23+)
handle := unique.Make(s)  // Handle[string], comparable, memory-efficient
s = handle.Value()
```

### Timer/Ticker 行为变化 _(Go 1.23+)_

当 `go.mod` 中声明 `go 1.23` 或更高版本时：

- `time.Timer` 和 `time.Ticker` 即使不调用 `Stop()` 也能被垃圾回收
- Timer channel 现在是无缓冲的（容量为 0，之前为 1）

当 timer 生命周期即将结束时，可删除那类仅因“防泄漏”而在 defer 中调用 `Stop()` 的不必要模式。

---

## Go 1.24 现代化项（2025 年 2 月）

Changelog: <https://go.dev/doc/go1.24>

### 使用泛型 type aliases _(Go 1.24+)_

```go
// Now valid (Go 1.24+)
type Set[T comparable] = map[T]struct{}
type Result[T any] = struct { Value T; Err error }
```

### 对目录作用域文件访问使用 `os.Root` _(Go 1.24+)_

**安全关键**：`os.Root` 会在操作系统层面防止路径穿越攻击（CWE-22）。处理用户提供的路径时，应使用 `os.Root` 替代所有手写的 `filepath.Clean` + `strings.HasPrefix` 校验。任何解析到 root 目录之外的 symlink 都会被拒绝。支持 `Open`、`Create`、`Stat`、`OpenFile`、`Mkdir`、`Remove` 等操作。

```go
// Before: manual path validation (risk of path traversal)
path := filepath.Join(baseDir, userInput)
data, err := os.ReadFile(path)

// After (Go 1.24+): safe directory-scoped access
root, err := os.OpenRoot("/opt/data")
if err != nil { return err }
defer root.Close()
f, err := root.Open(userInput) // cannot escape root directory
```

### 使用 `omitzero` JSON tag _(Go 1.24+)_

对于 `time.Time`、`bool` 和自定义类型，`omitzero` 比 `omitempty` 更准确：

```go
// Before: omitempty doesn't work well for time.Time
type Event struct {
    At time.Time `json:"at,omitempty"` // zero time.Time is NOT omitted
}

// After (Go 1.24+)
type Event struct {
    At time.Time `json:"at,omitzero"` // zero time.Time IS omitted
}
```

### 使用 `strings.SplitSeq`、`strings.FieldsSeq`、`strings.Lines` _(Go 1.24+)_

这些返回 iterator 的变体可以避免分配 `[]string`：

```go
// Before: allocates a []string
parts := strings.Split(csv, ",")
for _, part := range parts { process(part) }

// After (Go 1.24+): lazy, zero-allocation iteration
for part := range strings.SplitSeq(csv, ",") { process(part) }
```

### 在测试中应使用 `t.Context()` 替代手写 `context.Background()` _(Go 1.24+)_

```go
// Before
func TestFoo(t *testing.T) {
    ctx := context.Background()
}

// After (Go 1.24+): auto-cancelled when test ends
func TestFoo(t *testing.T) {
    ctx := t.Context()
}
```

### 在 benchmark 中必须使用 `b.Loop()` _(Go 1.24+)_

```go
// Before
func BenchmarkFoo(b *testing.B) {
    for i := 0; i < b.N; i++ { foo() }
}

// After (Go 1.24+)
func BenchmarkFoo(b *testing.B) {
    for b.Loop() { foo() }
}
```

### 使用 `runtime.AddCleanup` 替代 `runtime.SetFinalizer` _(Go 1.24+)_

```go
// Before
runtime.SetFinalizer(obj, func(o *Object) { o.Close() })

// After (Go 1.24+): more flexible, no cycle issues
runtime.AddCleanup(obj, func(resource Resource) { resource.Close() }, obj.resource)
```

### 使用 `weak` 包实现弱引用 _(Go 1.24+)_

```go
import "weak"

ptr := weak.Make(obj)
if v := ptr.Value(); v != nil {
    // object still alive
}
```

### 使用 `crypto/sha3`、`crypto/hkdf`、`crypto/pbkdf2` _(Go 1.24+)_

将 `golang.org/x/crypto` 子包替换为标准库等价实现：

```go
// Before
import "golang.org/x/crypto/sha3"
import "golang.org/x/crypto/hkdf"
import "golang.org/x/crypto/pbkdf2"

// After (Go 1.24+)
import "crypto/sha3"
import "crypto/hkdf"
import "crypto/pbkdf2"
```

### 在 `go.mod` 中使用 tool directives _(Go 1.24+)_

```go
// Before: tools.go with blank imports
//go:build tools
package tools
import (
    _ "golang.org/x/tools/cmd/stringer"
    _ "github.com/golangci/golangci-lint/cmd/golangci-lint"
)

// After (Go 1.24+): in go.mod
// tool (
//     golang.org/x/tools/cmd/stringer
//     github.com/golangci/golangci-lint/cmd/golangci-lint
// )
// Run: go tool stringer ./...
```

### 使用 `fmt.Appendf`、`fmt.Appendln` _(Go 1.19+，但常被忽略)_

```go
// Before
buf = append(buf, fmt.Sprintf("count: %d", n)...)

// After (Go 1.19+)
buf = fmt.Appendf(buf, "count: %d", n)
```

---

## Go 1.25 现代化项（2025 年 8 月）

Changelog: <https://go.dev/doc/go1.25>

### 使用 `sync.WaitGroup.Go` _(Go 1.25+)_

```go
// Before
var wg sync.WaitGroup
wg.Add(1)
go func() {
    defer wg.Done()
    process()
}()
wg.Wait()

// After (Go 1.25+)
var wg sync.WaitGroup
wg.Go(func() {
    process()
})
wg.Wait()
```

### 在并发代码测试中使用 `testing/synctest` _(Go 1.25+，1.24 为实验性)_

```go
// Before
func TestConcurrent(t *testing.T) {
    var count atomic.Int32
    var wg sync.WaitGroup

    wg.Add(1)
    go func() {
        defer wg.Done()
        count.Add(1)
    }()

    wg.Wait()

    // Problem: Race conditions are hard to detect, timing-dependent,
    // and flaky tests are common
    if count.Load() != 1 {
        t.Fatal("expected 1")
    }
}

// After (Go 1.25+)
func TestConcurrent(t *testing.T) {
    synctest.Test(t, func(t *testing.T) {
        var count atomic.Int32
        go func() { count.Add(1) }()
        synctest.Wait() // wait for all goroutines to park
        if count.Load() != 1 { t.Fatal("expected 1") }
    })
}
```

**注意**：应使用 `synctest.Test`，不要使用自 Go 1.25 起已弃用的 `synctest.Run`。

### 使用 `runtime/trace.FlightRecorder` _(Go 1.25+)_

适合生产环境的轻量级常驻 ring-buffer tracing：

```go
fr := trace.NewFlightRecorder()
fr.Start()
// ... later, on error:
fr.WriteTo(file) // captures recent trace data
```

### 支持容器感知的 `GOMAXPROCS` _(Go 1.25+)_

Go 1.25 在 Linux 上会自动遵循 cgroup CPU 限制，可删除手工 workaround：

```go
// Before: using uber-go/automaxprocs
import _ "go.uber.org/automaxprocs"

// After (Go 1.25+): built-in, remove the import
// GOMAXPROCS is set automatically from cgroup CPU limits
```

### `encoding/json/v2`（实验性） _(Go 1.25+, GOEXPERIMENT=jsonv2)_

这是一次较大的 JSON 修订。**Experimental**：适合为新代码评估，但不要急于迁移现有生产系统。

---

## Go 1.26 现代化项（2026 年 2 月）

Changelog: <https://go.dev/doc/go1.26>

### 使用 `errors.AsType[T]()` _(Go 1.26+)_

```go
// Before
var pathErr *os.PathError
if errors.As(err, &pathErr) {
    fmt.Println(pathErr.Path)
}

// After (Go 1.26+)
if pathErr, ok := errors.AsType[*os.PathError](err); ok {
    fmt.Println(pathErr.Path)
}
```

### 使用增强版 `new()` _(Go 1.26+)_

```go
// Before: helper function needed
func ptr[T any](v T) *T { return &v }
cfg := Config{Timeout: ptr(30)}

// After (Go 1.26+)
cfg := Config{Timeout: new(30)}
```

### 使用 `crypto/hpke` _(Go 1.26+)_

Hybrid Public Key Encryption（RFC 9180）现已进入标准库。

### 默认启用 Green Tea GC _(Go 1.26+)_

GC 开销可降低 10-40%。应审视并酌情移除那些为旧版 GC 行为而设置的手工 GC 调优（`GOGC`、`GOMEMLIMIT`）。

### 现代化后的 `go fix` _(Go 1.26+)_

Go 1.26 重写了 `go fix`，可自动应用 modernize analyzers：

```bash
go fix ./...  # applies safe modernize transformations
```

---

## 通用现代化（适用于任意版本）

### 代码必须使用 `any` 而不是 `interface{}` _(Go 1.18+)_

```go
// Before
func process(data interface{}) interface{} { ... }

// After (Go 1.18+)
func process(data any) any { ... }
```

### 使用 generics 替代 `interface{}` + type assertions _(Go 1.18+)_

```go
// Before
func Contains(slice []interface{}, item interface{}) bool { ... }

// After (Go 1.18+)
func Contains[T comparable](slice []T, item T) bool { ... }
// Or better (Go 1.21+): slices.Contains
```

### 使用 `errors.Join` 替代 multi-error libraries _(Go 1.20+)_

```go
// Before: hashicorp/go-multierror or uber-go/multierr
errs = multierror.Append(errs, err1)
return errs.ErrorOrNil()

// After (Go 1.20+)
return errors.Join(err1, err2)
```

### 使用 `net.JoinHostPort` 替代 `fmt.Sprintf` _(any version)_

```go
// Before (broken for IPv6)
addr := fmt.Sprintf("%s:%d", host, port)

// After (handles IPv6 correctly: [::1]:8080)
addr := net.JoinHostPort(host, strconv.Itoa(port))
```
