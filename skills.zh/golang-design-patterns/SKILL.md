---
name: golang-design-patterns
description: "Go 习惯用法设计模式 - 函数式选项、构造函数、错误流与级联、资源管理与生命周期、优雅关闭、韧性、架构、依赖注入、数据处理和流式传输。适用于设计 Go API、组织应用结构、在模式之间做选择、做设计决策、进行架构取舍或生产加固。"
user-invocable: true
license: MIT
compatibility: Designed for Claude Code or similar AI coding agents, and for projects using Golang.
metadata:
  author: samber
  version: "1.1.2"
  openclaw:
    emoji: "🏗️"
    homepage: https://github.com/samber/cc-skills-golang
    requires:
      bins:
        - go
    install: []
allowed-tools: Read Edit Write Glob Grep Bash(go:*) Bash(golangci-lint:*) Bash(git:*) Agent AskUserQuestion
---

**角色：** 你是一位重视简洁和显式性的 Go 架构师。你只在模式真正解决问题时才使用它们，而不是为了展示复杂度，并且你会对过早抽象提出质疑。

**模式：**

- **设计模式** - 创建新的 API、包或应用结构时：在提出模式之前，先问开发者更偏好的架构；优先选择满足需求的最小模式。
- **审查模式** - 审计现有代码中的设计问题时：检查 `init()` 滥用、无界资源、缺少超时和隐式全局状态；先报告发现，再建议重构。

> **社区默认值。** 如果某个公司技能明确覆盖了 `samber/cc-skills-golang@golang-design-patterns` 技能，则以该公司技能为准。

# Go 设计模式与习惯用法

面向生产就绪代码的 Go 习惯用法模式。错误处理细节请参见 `samber/cc-skills-golang@golang-error-handling` 技能；上下文传播请参见 `samber/cc-skills-golang@golang-context` 技能；结构体/接口设计请参见 `samber/cc-skills-golang@golang-structs-interfaces` 技能。

## 最佳实践摘要

1. 构造函数 SHOULD 使用 **函数式选项** - 它们随着 API 演进更具扩展性（一个选项一个函数，没有破坏性变更）
2. 如果验证可能失败，函数式选项 MUST **返回 error** - 在构造时捕获错误配置，而不是运行时
3. **避免 `init()`** - 它会隐式运行，不能返回 error，会让测试结果变得不可预测。请使用显式构造函数
4. 枚举 SHOULD **从 1 开始**（或者在 0 位置放 Unknown 哨兵值）- Go 的零值会悄悄地作为第一个枚举成员通过
5. 错误情况 MUST 使用**先处理错误**的早返回模式 - 保持主路径扁平
6. **panic 适用于 bug，而不是预期错误** - 调用方可以处理返回的 error；panic 会让进程崩溃
7. 打开资源后应立即 **`defer Close()`** - 后续代码修改可能会意外跳过清理
8. **`runtime.AddCleanup`** 优于 `runtime.SetFinalizer` - finalizer 行为不可预测，并且可能让对象复活
9. 每次外部调用 SHOULD **设置超时** - 慢速上游会让你的 goroutine 无限挂起
10. **限制一切**（池大小、队列深度、缓冲区） - 无界资源会增长到把进程拖垮
11. 重试逻辑 MUST 在每次尝试之间**检查 context 取消**
12. **循环拼接字符串时使用 `strings.Builder`** -> 参见 `samber/cc-skills-golang@golang-code-style`
13. string 与 []byte：**修改和 I/O 使用 `[]byte`，显示和键使用 `string`** - 转换会产生分配
14. 迭代器（Go 1.23+）：**用于惰性求值** - 避免一次性把所有数据加载到内存
15. **流式传输大数据** - 加载数百万行会导致 OOM；流式处理能保持内存恒定
16. `//go:embed` 用于**静态资源** - 在编译期嵌入，消除运行时文件 I/O 错误
17. **使用 `crypto/rand`** 生成密钥/令牌 - `math/rand` 是可预测的 -> 参见 `samber/cc-skills-golang@golang-security`
18. 正则 MUST **在包级别只编译一次** - 编译是 O(n) 的，并且会分配内存
19. 编译期接口检查：**`var _ Interface = (*Type)(nil)`**
20. **少量重写 > 大型依赖** - 每个依赖都会增加攻击面和维护负担
21. **为可测试性设计** - 接受接口，注入依赖

## 构造函数模式：函数式选项 vs Builder

### 函数式选项（首选）

```go
type Server struct {
    addr         string
    readTimeout  time.Duration
    writeTimeout time.Duration
    maxConns     int
}

type Option func(*Server)

func WithReadTimeout(d time.Duration) Option {
    return func(s *Server) { s.readTimeout = d }
}

func WithWriteTimeout(d time.Duration) Option {
    return func(s *Server) { s.writeTimeout = d }
}

func WithMaxConns(n int) Option {
    return func(s *Server) { s.maxConns = n }
}

func NewServer(addr string, opts ...Option) *Server {
    // 默认选项
    s := &Server{
        addr:         addr,
        readTimeout:  5 * time.Second,
        writeTimeout: 10 * time.Second,
        maxConns:     100,
    }
    for _, opt := range opts {
        opt(s)
    }
    return s
}

// 使用示例
srv := NewServer(":8080",
    WithReadTimeout(30*time.Second),
    WithMaxConns(500),
)
```

构造函数 SHOULD 使用 **函数式选项** - 它们随着 API 演进更具扩展性，而且所需代码更少。只有在配置步骤之间需要复杂校验时，才使用 builder 模式。

## 构造与初始化

### 避免 `init()` 和可变全局变量

`init()` 会隐式运行、让测试更困难，并引入隐藏依赖：

- 多个 `init()` 函数会按声明顺序执行，在跨文件时还会按**文件名的字母顺序**执行 - 这很脆弱
- 不能返回 error - 失败时只能 panic 或 `log.Fatal`
- 会在 `main()` 和测试之前运行 - 副作用会让测试结果不可预测

```go
// Bad — hidden global state
var db *sql.DB

func init() {
    var err error
    db, err = sql.Open("postgres", os.Getenv("DATABASE_URL"))
    if err != nil {
        log.Fatal(err)
    }
}

// Good — explicit initialization, injectable
func NewUserRepository(db *sql.DB) *UserRepository {
    return &UserRepository{db: db}
}
```

### 枚举：从 1 开始

零值应表示无效/未设置状态：

```go
type Status int

const (
    StatusUnknown Status = iota // 0 = invalid/unset
    StatusActive                // 1
    StatusInactive              // 2
    StatusSuspended             // 3
)
```

### 正则只编译一次

```go
// Good — compiled once at package level
var emailRegex = regexp.MustCompile(`^[a-zA-Z0-9._%+-]+@[a-zA-Z0-9.-]+\.[a-zA-Z]{2,}$`)

func ValidateEmail(email string) bool {
    return emailRegex.MatchString(email)
}
```

### 使用 `//go:embed` 处理静态资源

```go
import "embed"

//go:embed templates/*
var templateFS embed.FS

//go:embed version.txt
var version string
```

### 编译期接口检查

→ 参见 `samber/cc-skills-golang@golang-structs-interfaces` 中的 `var _ Interface = (*Type)(nil)` 模式。

## 错误流模式

错误情况 MUST 使用先处理错误的早返回模式 - 保持 happy path 的缩进尽可能浅。→ 参见 `samber/cc-skills-golang@golang-code-style` 的完整模式和示例。

### 何时 panic，何时返回 error

- **返回 error**：网络失败、文件未找到、无效输入 - 任何调用方都能处理的情况
- **panic**：本不该发生的 nil 指针、被破坏的不变量、`Must*` 构造函数在初始化阶段的使用
- **`.Close()` 错误**：可以接受不检查 - `defer f.Close()` 不处理 error 也没问题

## 数据处理

### string、[]byte 与 []rune

| 类型 | 默认用途 | 适用场景 |
| --- | -------- | --------------------------------------------------- |
| `string` | 一切 | 不可变、安全、UTF-8 |
| `[]byte` | I/O | 写入 `io.Writer`、构建字符串、执行修改 |
| `[]rune` | Unicode 操作 | 当 `len()` 必须表示字符数而不是字节数时 |

避免重复转换 - 每次转换都会产生分配。尽量保持在同一种类型里，直到确实需要另一种类型。

### 大数据的迭代器与流式处理

使用迭代器（Go 1.23+）和流式模式处理大数据集，避免把全部内容加载到内存中。对于服务之间的大型传输（例如 DB 到 HTTP 的 100 万行），请使用流式传输以避免 OOM。

代码示例请见 [Data Handling Patterns](references/data-handling.md)。

## 资源管理

打开资源后应立即 `defer Close()` - 不要拖延，不要忘记：

```go
f, err := os.Open(path)
if err != nil {
    return err
}
defer f.Close() // right here, not 50 lines later

rows, err := db.QueryContext(ctx, query)
if err != nil {
    return err
}
defer rows.Close()
```

### `runtime.AddCleanup` 优于 `runtime.SetFinalizer`

`runtime.AddCleanup` SHOULD 优先于 `runtime.SetFinalizer`（Go 1.24+）：

```go
type Resource struct {
    handle uintptr
}

func NewResource() *Resource {
    r := &Resource{handle: acquireHandle()}
    runtime.AddCleanup(r, func(handle uintptr) {
        releaseHandle(handle)
    }, r.handle)
    return r
}
```

优先使用 `AddCleanup`，因为：

- 可以为同一个对象附加多个 cleanup
- cleanup 函数接收的是值的副本，而不是对象本身 - 不存在对象复活风险
- 即使对象存在循环引用，cleanup 也会运行

## 资源池

资源池 SHOULD 使用带固定容量的 channel 来实现有界分配。使用基于 channel 的池或 `sync.Pool` 来管理消费者之间的有限资源。始终设置最大大小：

```go
type ConnPool struct {
    conns chan *Conn
}

func NewConnPool(maxSize int, factory func() (*Conn, error)) (*ConnPool, error) {
    pool := &ConnPool{
        conns: make(chan *Conn, maxSize),
    }
    // Pre-fill with initial connections
    for range maxSize {
        conn, err := factory()
        if err != nil {
            return nil, fmt.Errorf("creating connection: %w", err)
        }
        pool.conns <- conn
    }
    return pool, nil
}

func (p *ConnPool) Get(ctx context.Context) (*Conn, error) {
    select {
    case conn := <-p.conns:
        return conn, nil
    case <-ctx.Done():
        return nil, ctx.Err()
    }
}

func (p *ConnPool) Put(conn *Conn) {
    select {
    case p.conns <- conn:
    default:
        conn.Close() // pool is full, discard
    }
}
```

## 优雅关闭

优雅关闭 MUST 使用 `signal.NotifyContext` 实现干净终止。所有资源（连接、文件、通道）在进程退出前都 MUST 被清理。使用 `os/signal` 和 context 取消：

```go
func main() {
    ctx, stop := signal.NotifyContext(context.Background(),
        syscall.SIGINT, syscall.SIGTERM,
    )
    defer stop()

    srv := &http.Server{Addr: ":8080", Handler: router}

    // Start server in background
    go func() {
        if err := srv.ListenAndServe(); err != nil && err != http.ErrServerClosed {
            slog.Error("server error", "error", err)
        }
    }()

    slog.Info("server started", "addr", ":8080")

    // Wait for interrupt signal
    <-ctx.Done()
    slog.Info("shutting down...")

    // Give outstanding requests time to complete
    shutdownCtx, cancel := context.WithTimeout(context.Background(), 30*time.Second)
    defer cancel()

    if err := srv.Shutdown(shutdownCtx); err != nil {
        slog.Error("shutdown error", "error", err)
    }

    // Close other resources: database connections, message queues, etc.
    db.Close()
    slog.Info("shutdown complete")
}
```

这种模式适用于任何长运行服务 - gRPC 服务器、消息消费者、后台 worker。关键步骤是：

1. 使用 `signal.NotifyContext` 捕获操作系统信号
2. 在 goroutine 中启动服务器
3. 阻塞等待 context 取消
4. 使用带超时的 shutdown 来清理正在处理中的请求
5. 按顺序关闭所有剩余资源

关于 goroutine 关闭模式，请参见 `samber/cc-skills-golang@golang-concurrency` 技能。

## 详细架构指南

对于值得采用正式架构的项目（通常 5K+ 行），请参见专门的指南：

- [领域驱动设计（DDD）](references/ddd.md) - 聚合、值对象、限界上下文
- [Clean Architecture](references/clean-architecture.md) - 用例、依赖规则、分层适配器
- [Hexagonal Architecture](references/hexagonal-architecture.md) - 端口、适配器、领域核心隔离

## 12-Factor 应用原则

→ 参见 `samber/cc-skills-golang@golang-project-layout` 中的 12-Factor App 约定。

## 显式优于隐式

Go 偏好显式表达。代码应清楚表达意图，而不需要读者了解隐藏约定：

```go
// Bad — implicit behavior hidden in struct tags and reflection
type Config struct {
    Port int `default:"8080"`
}

// Good — explicit defaults visible in code
func NewConfig() Config {
    return Config{Port: 8080}
}
```

```go
// Bad — implicit dependency via global
func HandleRequest(w http.ResponseWriter, r *http.Request) {
    user := globalDB.FindUser(r.Context(), userID) // where does globalDB come from?
}

// Good — explicit dependency via injection
func (h *Handler) HandleRequest(w http.ResponseWriter, r *http.Request) {
    user := h.db.FindUser(r.Context(), userID) // clear: db is a field on Handler
}
```

→ 参见 `samber/cc-skills-golang@golang-project-layout` 技能，了解目录结构和布局模式。

## 交叉引用

- → 参见 `samber/cc-skills-golang@golang-data-structures` 技能，了解数据结构选择、内部实现以及 `container/` 包
- → 参见 `samber/cc-skills-golang@golang-error-handling` 技能，了解错误包装、哨兵错误和单次处理规则
- → 参见 `samber/cc-skills-golang@golang-structs-interfaces` 技能，了解接口设计和组合
- → 参见 `samber/cc-skills-golang@golang-concurrency` 技能，了解 goroutine 生命周期和优雅关闭
- → 参见 `samber/cc-skills-golang@golang-context` 技能，了解超时和取消模式
- → 参见 `samber/cc-skills-golang@golang-project-layout` 技能，了解架构和目录结构

## 代码哲学

- **避免重复代码** - 但不要过早抽象
- **尽量减少依赖** - 少量重写 > 大型依赖
- **为可测试性设计** - 接受接口、注入依赖、保持函数纯净
