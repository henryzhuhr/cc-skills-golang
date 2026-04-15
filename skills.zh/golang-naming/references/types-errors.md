# 类型、常量与错误

## Interfaces

### 单方法 Interface

使用**方法名 + `-er`** 后缀来命名：

```go
type Reader interface {
    Read(p []byte) (n int, err error)
}

type Stringer interface {
    String() string
}

type Closer interface {
    Close() error
}
```

### 多方法 Interface

使用有描述性的**名词**命名，或由多个单方法 interface 组合而成：

```go
type ReadWriteCloser interface {
    Reader
    Writer
    Closer
}

type Handler interface {
    ServeHTTP(ResponseWriter, *Request)
}
```

### 规范的方法名

遵循已建立的 Go 方法名及其签名。如果你的类型实现 `Read`，它的签名 MUST 匹配 `io.Reader`。绝不要发明 `ReadData` 或 `ToString` 这样的变体，应直接使用 `String`。

| 方法名 | 预期 interface |
| ----------- | ------------------ |
| `Read`      | `io.Reader`        |
| `Write`     | `io.Writer`        |
| `Close`     | `io.Closer`        |
| `String`    | `fmt.Stringer`     |
| `Error`     | `error`            |
| `Len`       | `sort.Interface`   |
| `ServeHTTP` | `http.Handler`     |

## Structs

Struct 使用描述实体的 **MixedCaps 名词**命名。字段遵循导出/不导出规则。

```go
type Server struct {
    Addr     string        // exported
    Handler  http.Handler  // exported
    timeout  time.Duration // unexported
}
```

绝不要在 struct 名后面加 `Struct`、`Object` 或 `Data`，这些后缀不会提供额外信息。

## Constants

常量 MUST 使用 **MixedCaps**，绝不能使用 `ALL_CAPS`。名称应表达**角色**，而不是**字面值**。

```go
// Good — MixedCaps, name explains purpose
const MaxRetries = 3
const defaultTimeout = 30 * time.Second
const DefaultPort = 8080

// Bad — ALL_CAPS is not idiomatic Go
const MAX_RETRIES = 3
const DEFAULT_TIMEOUT = 30

// Bad — name is the value, not the purpose
const Three = 3
const Port8080 = 8080
```

### 枚举（iota）

为枚举值加上**类型名前缀**，以避免冲突，并提升调用点可读性。

```go
type Status int

const (
    StatusUnknown Status = iota // zero value = unknown/invalid
    StatusReady
    StatusRunning
    StatusDone
)

type Color int

const (
    ColorRed Color = iota + 1  // skip zero to catch uninitialized values
    ColorGreen
    ColorBlue
)
```

**始终保护零值。** `var s Status` 会悄悄变成 0；如果 0 映射到 `StatusReady` 这样的真实状态，代码就会表现得像是有人刻意选择了这个状态，实际上却不是。要么在 iota 0 放一个显式的 `Unknown` 哨兵值，要么从 `iota + 1` 开始。这不是可选项，未初始化的枚举是常见的静默 bug 来源。

## Errors

### 哨兵错误

哨兵错误变量使用 `Err` 前缀。错误字符串 SHOULD 包含 package 名前缀，这样在错误被 wrap 后仍能识别来源：

```go
// Good — package prefix identifies origin
var ErrNotFound = errors.New("mypackage: not found")
var ErrPermissionDenied = errors.New("mypackage: permission denied")
var ErrTimeout = errors.New("mypackage: operation timed out")

// Bad — bare strings lose origin when wrapped
var ErrNotFound = errors.New("not found")
```

### 错误类型

自定义错误类型使用 `Error` 后缀：

```go
type PathError struct {
    Op   string
    Path string
    Err  error
}

type SyntaxError struct {
    Offset int64
    msg    string
}
```

### 错误字符串

错误字符串 MUST **全部小写，包括缩略词**，并且 MUST NOT **以标点结尾**，因为它们经常会跟在其他上下文之后输出（`fmt.Errorf("parsing config: %w", err)`）。那些在标识符里通常大写的缩略词（`ID`、`URL`、`HTTP`），在错误字符串里都要变成小写。

```go
// Good — lowercase including acronyms, no punctuation
errors.New("image: unknown format")
errors.New("mypackage: invalid message id")     // "id" not "ID"
errors.New("mypackage: invalid url")             // "url" not "URL"
fmt.Errorf("decoding config: %w", err)

// Bad — capitalized, acronyms, punctuation
errors.New("Image: Unknown format.")
errors.New("mypackage: invalid message ID")      // ID should be lowercase in error strings
fmt.Errorf("Failed to decode config: %w.", err)
```
