# Nil 安全深入分析

## Nil 指针接收者

对外部来源的指针接收者调用方法前，必须检查 nil。在 nil 指针上调用方法不一定总是 panic——取决于方法是否解引用了接收者：

```go
type Logger struct {
    prefix string
}

// ✓ 对 nil 安全但绝不要这样做 — 没有解引用 l
func (l *Logger) IsEnabled() bool {
    return l != nil
}

// ✗ 对 nil 会 panic — 解引用 l 来访问 prefix
func (l *Logger) Log(msg string) {
    fmt.Printf("[%s] %s\n", l.prefix, msg)
}

var l *Logger
l.IsEnabled() // false — 正常工作
l.Log("test") // panic: nil pointer dereference
```

无论如何，绝不要在 nil 指针上调用方法。

### 设计 nil 安全的接收者

当 nil 接收者是有效状态时（例如可选组件），显式地对其进行防护：

```go
func (l *Logger) Log(msg string) {
    if l == nil {
        return // 如果未配置 logger 则静默跳过
    }
    fmt.Printf("[%s] %s\n", l.prefix, msg)
}
```

这种模式对可选依赖很有用，但要谨慎使用——nil 接收者通常表示 bug，而非有意为之的状态。当 nil 是预期值时要做好文档说明。

## Nil 函数值

绝不要依赖 nil 函数值——调用前始终验证。调用 nil `func` 变量会 panic：

```go
// ✗ 错误 — 如果 callback 从未设置会 panic
type Worker struct {
    onComplete func(result string)
}

func (w *Worker) Finish(result string) {
    w.onComplete(result) // 如果 onComplete 为 nil 则 panic
}

// ✓ 正确 — 调用前检查
func (w *Worker) Finish(result string) {
    if w.onComplete != nil {
        w.onComplete(result)
    }
}
```

### 默认函数模式

提供无操作的默认值，避免在每个调用点进行 nil 检查：

```go
func NewWorker(opts ...Option) *Worker {
    w := &Worker{
        onComplete: func(string) {}, // 无操作的默认值
    }
    for _, opt := range opts {
        opt(w)
    }
    return w
}
```

## Nil 与 Error 比较

### 正确返回 nil error

与 nil 的接口比较必须考虑 nil 接口陷阱。返回 `error` 的函数必须返回 untyped `nil`，而非 typed nil 指针：

```go
// ✗ 错误 — 返回非 nil 的 error 接口
func validate(s string) error {
    var err *ValidationError // typed nil
    if s == "" {
        err = &ValidationError{Field: "name"}
    }
    return err // 即使 err 为 nil，接口也是非 nil 的
}

// ✓ 正确 — 显式返回 nil
func validate(s string) error {
    if s == "" {
        return &ValidationError{Field: "name"}
    }
    return nil
}
```

### 用 nil 检查 error 链

`errors.Is(err, nil)` 仅在 err 真正为 nil 时返回 `true`。它对 nil 接口陷阱没有帮助——陷阱发生在 error 到达 `errors.Is` 之前。

## 泛型代码中的 Nil

### `comparable` 约束与 nil

泛型代码必须正确处理类型参数的零值。受 `comparable` 约束的类型参数可以用 `==` 比较，但 nil 并非总是有效值：

```go
// ✗ 令人困惑 — T 可能可 nil 也可能不可 nil
func IsZero[T comparable](v T) bool {
    var zero T
    return v == zero // 可以工作，但 *Foo 的"零值"是 nil，int 的是 0
}

// ✓ 更好 — 明确"空"的含义
func IsNil[T interface{ ~*U }, U any](v T) bool {
    return v == nil
}
```

### 无约束类型参数的 nil 检查

你无法将无约束的类型参数与 nil 比较：

```go
// ✗ 无法编译
func Check[T any](v T) bool {
    return v == nil // 编译错误: 无法将 T 与 nil 比较
}

// ✓ 正确 — 使用 reflect 或约束为指针类型
func IsNilPtr[T any](v *T) bool {
    return v == nil
}
```

## Nil 安全 API 模式

### 带默认值的构造函数

通过构造函数要求初始化，使外部调用者不可能使用零值：

```go
type Client struct {
    httpClient *http.Client
    baseURL    string
}

// 构造函数保证非 nil 字段
func NewClient(baseURL string) *Client {
    return &Client{
        httpClient: http.DefaultClient,
        baseURL:    baseURL,
    }
}
```

### 延迟初始化提升零值可用性

当你希望零值可用但需要内部资源时：

```go
type Cache struct {
    mu   sync.Mutex
    data map[string]any
}

func (c *Cache) Get(key string) (any, bool) {
    c.mu.Lock()
    defer c.mu.Unlock()
    if c.data == nil {
        return nil, false
    }
    v, ok := c.data[key]
    return v, ok
}

func (c *Cache) Set(key string, val any) {
    c.mu.Lock()
    defer c.mu.Unlock()
    if c.data == nil {
        c.data = make(map[string]any)
    }
    c.data[key] = val
}
```

→ 参阅 `samber/cc-skills-golang@golang-error-handling` skill 了解 nil error 比较的陷阱。
