# 函数、方法与 Options

## 函数与方法

返回值的函数命名应像**名词**（它返回什么）。执行动作的函数命名应像**动词**（它做什么）。

```go
// Noun-like: returns something
func UserName() string { ... }
func DefaultConfig() Config { ... }

// Verb-like: performs an action
func WriteFile(name string, data []byte) error { ... }
func SendNotification(user *User) error { ... }
```

绝不要在函数名里重复 package 名：

```go
// Good: users call http.Get(), not http.HTTPGet()
package http
func Get(url string) (*Response, error)

// Bad: stutters at the call site
package http
func HTTPGet(url string) (*Response, error)
```

接收 format string 与可变参数（像 `fmt.Sprintf` 那样）的函数，名称 MUST 以 **`f`** 结尾：

```go
// Good
func Errorf(format string, args ...any) error
func Wrapf(err error, format string, args ...any) error
func Logf(format string, args ...any)

// Bad
func Error(format string, args ...any) error    // looks like it takes a plain string
func WrapError(err error, format string, args ...any) error
```

### Getter 与 Setter

Getter MUST NOT 使用 `Get` 前缀。Getter 就是字段名本身，只是首字母大写。

```go
// Good
func (u *User) Name() string        { return u.name }
func (u *User) SetName(name string)  { u.name = name }

// Bad
func (u *User) GetName() string      { return u.name }
```

只有在底层概念本身就包含 “get” 时才使用 `Get`（例如 HTTP GET）。对于昂贵或阻塞的操作，请使用 `Fetch` 或 `Compute`，向调用者表明这不是一个轻量读取。

**例外：布尔谓词保留 `Is`/`Has`/`Can` 前缀。** “不用 Get” 规则适用于取值 getter，不适用于布尔谓词。返回 `bool` 的方法 SHOULD 使用 `Is`/`Has`/`Can`，让它自然地读成一个问题。这遵循标准库模式（`reflect.Type.IsVariadic()`、`net.IP.IsLoopback()`、`big.Int.IsInt64()`）。

```go
// Good — boolean predicate keeps Is prefix
func (s *Server) IsHealthy() bool   { return s.healthy }

// Good — value getter omits Get prefix
func (s *Server) Port() int         { return s.port }

// Good — richer return type, bare name is fine (different semantics)
func (s *Server) Healthy() (HealthStatus, error)

// Bad — bare adjective for bool is ambiguous
func (s *Server) Healthy() bool     { return s.healthy }

// Bad — Get prefix on value getter is redundant
func (s *Server) GetPort() int      { return s.port }
```

### 构造函数

当 package 导出单一主类型时，构造函数命名为 `New`；当存在多个类型时，命名为 `NewTypeName`。

```go
// Single primary type — New is unambiguous
package ring
func New(size int) *Ring

// Multiple types — qualify with the type name
package http
func NewRequest(method, url string, body io.Reader) (*Request, error)
func NewServeMux() *ServeMux
```

### 命名返回值

命名返回值 SHOULD 只在能提升可读性时使用，典型场景是多个返回值具有相同类型，或返回值名称本身能起到文档作用。

```go
// Good — names clarify which int64 is which
func Copy(dst Writer, src Reader) (written int64, err error)
func ScanBytes(data []byte, atEOF bool) (advance int, token []byte, err error)

// Good — single error return, no name needed
func Write(p []byte) (int, error)

// Bad — names add no clarity
func Read(p []byte) (bytes int, e error)  // "bytes" shadows the package, "e" is non-standard
```

绝不要只为了启用裸 `return` 而使用命名返回值。除了极短函数外，裸返回都会损害可读性。

## Functional Options Pattern

当构造函数有 3 个以上且未来可能继续增加的可选参数时，请使用 **functional options pattern**，以获得干净且可扩展的 API。

- **Struct**：`ServerOptions`、`ClientOptions`（不是 `Opts`、`Params`、`Settings`、`Config`）
- **Function type**：`ServerOption`（单数，不是复数）
- **With\* functions**：`WithPort()`、`WithTimeout()`、`WithLogger()`
- **Factory**：`DefaultServerOptions()`
