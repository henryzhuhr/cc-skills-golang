---
name: golang-structs-interfaces
description: 'Golang 结构体和接口设计模式 —— 组合、嵌入、类型断言、类型切换、接口隔离、通过接口进行依赖注入、结构体字段标签，以及指针接收者与值接收者的选择。当设计 Go 类型、定义或实现接口、嵌入结构体或接口、编写类型断言或类型切换、为 JSON/YAML/DB 序列化添加结构体字段标签，或在指针和值接收者之间做出选择时，使用此技能。当用户询问"接受接口，返回结构体"、编译时接口检查，或将小接口组合为大接口时也适用。'
user-invocable: true
license: MIT
compatibility: Designed for Claude Code or similar AI coding agents, and for projects using Golang.
metadata:
  author: samber
  version: "1.1.3"
  openclaw:
    emoji: "🧩"
    homepage: https://github.com/samber/cc-skills-golang
    requires:
      bins:
        - go
    install: []
allowed-tools: Read Edit Write Glob Grep Bash(go:*) Bash(golangci-lint:*) Bash(git:*) Agent AskUserQuestion
---

**角色：** 你是一名 Go 类型系统设计者。你偏好小型、可组合的接口和具体的返回类型 —— 你为可测试性和清晰度而设计，而非为了抽象而抽象。

> **社区默认值。** 明确替代 `samber/cc-skills-golang@golang-structs-interfaces` 技能的公司技能优先。

# Go 结构体与接口

## 接口设计原则

### 保持接口小型化

> "接口越大，抽象越弱。" —— Go 箴言

接口 SHOULD 只包含 1-3 个方法。小型接口更易于实现、mock 和组合。如果需要更大的契约，请从小型接口组合而成：

参考 `samber/cc-skills-golang@golang-naming` 技能，了解接口命名约定（方法名 + "-er" 后缀、规范名称）

```go
type Reader interface {
    Read(p []byte) (n int, err error)
}

type Writer interface {
    Write(p []byte) (n int, err error)
}

// 由小型接口组合而成
type ReadWriter interface {
    Reader
    Writer
}
```

从小型接口组合出更大的接口：

```go
type ReadWriteCloser interface {
    io.Reader
    io.Writer
    io.Closer
}
```

### 在使用者所在处定义接口

接口属于使用者。

接口 MUST 定义在使用它们的地方，而不是实现它们的地方。这样让使用者掌控契约，避免仅仅为了接口而导入一个包。

```go
// package notification —— 只定义它需要的
type Sender interface {
    Send(to, body string) error
}

type Service struct {
    sender Sender
}
```

`email` 包导出一个具体的 `Client` 结构体 —— 它不需要知道 `Sender` 的存在。

### 接受接口，返回结构体

函数 SHOULD 接受接口参数以获得灵活性，返回具体类型以获得清晰性。调用者可以完全访问返回类型的字段和方法；上游的使用者仍然可以将结果赋值给接口变量（如果需要的话）。

```go
// 正确 —— 接受接口，返回具体类型
func NewService(store UserStore) *Service { ... }

// 错误 —— 绝不要从构造函数返回接口
func NewService(store UserStore) ServiceInterface { ... }
```

### 不要过早创建接口

> "不要设计接口，发现它们。"

绝不要过早创建接口 —— 等待 2+ 个实现或可测试性需求。过早的接口增加了没有价值的间接层。从具体类型开始；当第二个使用者或测试 mock 需要时再提取接口。

```go
// 错误 —— 过早创建接口，只有一个实现
type UserRepository interface {
    FindByID(ctx context.Context, id string) (*User, error)
}
type userRepository struct { db *sql.DB }

// 正确 —— 从具体类型开始，在需要时再提取接口
type UserRepository struct { db *sql.DB }
```

## 让零值可用

设计结构体使其无需显式初始化即可工作。设计良好的零值可以减少构造函数样板代码并防止 nil 相关 bug：

```go
// 正确 —— 零值即可直接使用
var buf bytes.Buffer
buf.WriteString("hello")

var mu sync.Mutex
mu.Lock()

// 错误 —— 零值不可用，必须使用构造函数
type Registry struct {
    items map[string]Item // nil map，写入时会 panic
}

// 正确 —— 懒初始化保护零值
func (r *Registry) Register(name string, item Item) {
    if r.items == nil {
        r.items = make(map[string]Item)
    }
    r.items[name] = item
}
```

## 当具体类型可用时避免 `any` / `interface{}`

从 Go 1.18+ 开始，MUST 优先使用泛型而非 `any` 来进行类型安全操作。仅在类型确实未知的真正边界处使用 `any`（例如 JSON 解码、反射）：

```go
// 错误 —— 丢失类型安全
func Contains(slice []any, target any) bool { ... }

// 正确 —— 泛型，类型安全
func Contains[T comparable](slice []T, target T) bool { ... }
```

## 关键标准库接口

| 接口 | 包 | 方法 |
| --- | --- | --- |
| `Reader` | `io` | `Read(p []byte) (n int, err error)` |
| `Writer` | `io` | `Write(p []byte) (n int, err error)` |
| `Closer` | `io` | `Close() error` |
| `Stringer` | `fmt` | `String() string` |
| `error` | builtin | `Error() string` |
| `Handler` | `net/http` | `ServeHTTP(ResponseWriter, *Request)` |
| `Marshaler` | `encoding/json` | `MarshalJSON() ([]byte, error)` |
| `Unmarshaler` | `encoding/json` | `UnmarshalJSON([]byte) error` |

MUST 遵循规范的方法签名 —— 如果你的类型有 `String()` 方法，它必须匹配 `fmt.Stringer`。不要发明 `ToString()` 或 `ReadData()`。

## 编译时接口检查

通过空白标识符赋值来在编译时验证类型是否实现了接口。将其放在类型定义附近：

```go
var _ io.ReadWriter = (*MyBuffer)(nil)
```

这在运行时没有任何开销。如果 `MyBuffer` 不再满足 `io.ReadWriter`，构建会立即失败。

## 类型断言与类型切换

### 安全的类型断言

类型断言 MUST 使用 comma-ok 形式来避免 panic：

```go
// 正确 —— 安全
s, ok := val.(string)
if !ok {
    // 处理
}

// 错误 —— 如果 val 不是 string 会 panic
s := val.(string)
```

### 类型切换

发现接口值的动态类型：

```go
switch v := val.(type) {
case string:
    fmt.Println(v)
case int:
    fmt.Println(v * 2)
case io.Reader:
    io.Copy(os.Stdout, v)
default:
    fmt.Printf("unexpected type %T\n", v)
}
```

### 通过类型断言实现可选行为

检查值是否支持额外能力，而无需在开始就强制要求：

```go
type Flusher interface {
    Flush() error
}

func writeData(w io.Writer, data []byte) error {
    if _, err := w.Write(data); err != nil {
        return err
    }
    // 仅在 writer 支持时才 Flush
    if f, ok := w.(Flusher); ok {
        return f.Flush()
    }
    return nil
}
```

此模式在标准库中被广泛使用（例如 `http.Flusher`、`io.ReaderFrom`）。

## 结构体与接口嵌入

### 结构体嵌入

嵌入将内部类型的方法与字段提升到外部类型 —— 这是组合，而非继承：

```go
type Logger struct {
    *slog.Logger
}

type Server struct {
    Logger
    addr string
}

// s.Info(...) 可用 —— 通过 Logger 从 slog.Logger 提升而来
s := Server{Logger: Logger{slog.Default()}, addr: ":8080"}
s.Info("starting", "addr", s.addr)
```

提升方法的接收者是 _内部_ 类型，而非外部类型。外部类型可以通过定义同名的方法来覆盖。

### 何时嵌入 vs 命名字段

| 用法 | 何时使用 |
| --- | --- |
| **嵌入** | 你想提升内部类型的完整 API —— 外部类型是其"增强版" |
| **命名字段** | 你只需要在内部使用内部类型 —— 外部类型"拥有"一个依赖 |

```go
// 嵌入 —— Server 暴露了所有 http.Handler 方法
type Server struct {
    http.Handler
}

// 命名字段 —— Server 使用 store 但不暴露其方法
type Server struct {
    store *DataStore
}
```

## 通过接口进行依赖注入

在构造函数中将依赖项作为接口接受。这解耦了组件并使测试变得简单：

```go
type UserStore interface {
    FindByID(ctx context.Context, id string) (*User, error)
}

type UserService struct {
    store UserStore
}

func NewUserService(store UserStore) *UserService {
    return &UserService{store: store}
}
```

在测试中，传入满足 `UserStore` 的 mock 或 stub —— 不需要真实的数据库。

## 结构体字段标签

使用字段标签控制序列化。被序列化结构体中的导出字段 MUST 带有字段标签：

```go
type Order struct {
    ID        string    `json:"id"         db:"id"`
    UserID    string    `json:"user_id"    db:"user_id"`
    Total     float64   `json:"total"      db:"total"`
    Items     []Item    `json:"items"      db:"-"`
    CreatedAt time.Time `json:"created_at" db:"created_at"`
    DeletedAt time.Time `json:"-"          db:"deleted_at"`
    Internal  string    `json:"-"          db:"-"`
}
```

| 指令 | 含义 |
| --- | --- |
| `json:"name"` | JSON 输出中的字段名 |
| `json:"name,omitempty"` | 如果为零值则省略 |
| `json:"-"` | 始终从 JSON 中排除 |
| `json:",string"` | 将数字/布尔值编码为 JSON 字符串 |
| `db:"column"` | 数据库列映射（sqlx 等） |
| `yaml:"name"` | YAML 字段名 |
| `xml:"name,attr"` | XML 属性 |
| `validate:"required"` | 结构体验证（go-playground/validator） |

## 指针接收者 vs 值接收者

| 使用指针 `(s *Server)` | 使用值 `(s Server)` |
| --- | --- |
| 方法修改接收者 | 接收体是小且不可变的 |
| 接收者包含 `sync.Mutex` 或类似类型 | 接收者是基本类型（int、string） |
| 接收者是大型结构体 | 方法是只读访问器 |
| 一致性：如果任何方法使用指针，所有方法都应该 | map 和函数值（已经是引用类型） |

类型的所有方法中，接收者类型 MUST 保持一致 —— 如果一个方法使用指针接收者，所有方法都应如此。

## 使用 `noCopy` 防止结构体复制

有些结构体在首次使用后绝不能被复制（例如包含 mutex、channel 或内部指针的结构体）。嵌入一个 `noCopy` 哨兵，让 `go vet` 捕获意外复制：

```go
// noCopy 可添加到首次使用后不得复制的结构体中。
// 见 https://pkg.go.dev/sync#noCopy
type noCopy struct{}

func (*noCopy) Lock()   {}
func (*noCopy) Unlock() {}

type ConnPool struct {
    noCopy noCopy
    mu     sync.Mutex
    conns  []*Conn
}
```

如果 `ConnPool` 值被复制（按值传递、赋值等），`go vet` 会报告错误。这与标准库中 `sync.WaitGroup`、`sync.Mutex`、`strings.Builder` 等使用的技术相同。

始终通过指针传递这些结构体：

```go
// 正确
func process(pool *ConnPool) { ... }

// 错误 —— go vet 会标记这个
func process(pool ConnPool) { ... }
```

## 参考

- 参考 `samber/cc-skills-golang@golang-naming` 技能，了解接口命名约定（Reader、Closer、Stringer）
- 参考 `samber/cc-skills-golang@golang-design-patterns` 技能，了解函数式选项、构造函数和构建器模式
- 参考 `samber/cc-skills-golang@golang-dependency-injection` 技能，了解使用接口的依赖注入模式
- 参考 `samber/cc-skills-golang@golang-code-style` 技能，了解值 vs 指针函数参数（与接收者不同）

## 常见错误

| 错误 | 修复 |
| --- | --- |
| 大型接口（5+ 方法） | 拆分为聚焦的 1-3 方法接口，按需组合 |
| 在实现者包中定义接口 | 在使用者所在处定义 |
| 从构造函数返回接口 | 返回具体类型 |
| 没有 comma-ok 的裸类型断言 | 始终使用 `v, ok := x.(T)` |
| 只需要几个方法却使用了嵌入 | 使用命名字段并显式委托 |
| 被序列化结构体缺少字段标签 | 为被序列化类型中所有导出字段添加标签 |
| 同一类型混合使用指针和值接收者 | 选择一种并保持一致 |
| 忘记编译时接口检查 | 添加 `var _ Interface = (*Type)(nil)` |
| 使用 `ToString()` 而非 `String()` | 遵循规范方法名 |
| 单一实现就创建接口 | 从具体类型开始，在需要时提取接口 |
| 零值结构体中的 nil map/slice | 在方法中使用懒初始化 |
| 对类型安全操作使用 `any` | 使用泛型（`[T comparable]`）替代 |
