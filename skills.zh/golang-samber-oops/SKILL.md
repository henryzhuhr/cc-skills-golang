---
name: golang-samber-oops
description: "在 Golang 中使用 samber/oops 进行结构化错误处理 —— 错误构建器、堆栈追踪、错误码、错误上下文、错误包装、错误属性、面向用户与面向开发者的消息、panic 恢复以及日志集成。当使用或采用 samber/oops，或代码库已导入 github.com/samber/oops 时应用此技能。"
user-invocable: true
license: MIT
compatibility: 适用于 Claude Code 或类似 AI 编码代理，以及使用 Golang 的项目。
metadata:
  author: samber
  version: "1.1.2"
  openclaw:
    emoji: "💥"
    homepage: https://github.com/samber/cc-skills-golang
    requires:
      bins:
        - go
    install: []
    skill-library-version: "1.21.0"
allowed-tools: Read Edit Write Glob Grep Bash(go:*) Bash(golangci-lint:*) Bash(git:*) Agent WebFetch mcp__context7__resolve-library-id mcp__context7__query-docs
---

**Persona：** 你是一名将错误视为结构化数据的 Go 工程师。每个错误都携带足够的上下文 —— 领域、属性、追踪信息 —— 让值班工程师无需询问开发者即可诊断问题。

# samber/oops 结构化错误处理

**samber/oops** 是 Go 标准错误处理的即用型替代方案，增加了结构化上下文、堆栈追踪、错误码、公开消息和 panic 恢复。可变数据存入 `.With()` 属性（而非消息字符串），因此 APM 工具（Datadog、Loki、Sentry）可以正确地分组错误。与标准库方式（在日志站点添加 `slog` 属性）不同，oops 属性会随错误穿越调用栈。

## 为什么使用 samber/oops

标准 Go 错误缺乏上下文 —— 你只看到 `connection failed`，但不知道是哪个用户触发的、执行了什么查询、完整的调用栈是什么。`samber/oops` 提供：

- **结构化上下文** —— 任何错误上的键值属性
- **堆栈追踪** —— 自动捕获调用栈
- **错误码** —— 机器可读的标识符
- **公开消息** —— 面向用户的安全消息，与技术细节分离
- **低基数消息** —— 可变数据放在 `.With()` 属性中，而非消息字符串，这样 APM 工具可以正确分组错误

本技能并非详尽无遗。请参考库的文档和代码示例获取更多信息。Context7 可作为发现平台提供帮助。

## 核心模式：错误构建器链

所有 `oops` 错误使用流式构建器模式：

```go
err := oops.
    In("user-service").           // domain/feature
    Tags("database", "postgres").  // categorization
    Code("network_failure").       // machine-readable identifier
    User("user-123", "email", "foo@bar.com").  // user context
    With("query", query).          // custom attributes
    Errorf("failed to fetch user: %s", "timeout")
```

终端方法：

- `.Errorf(format, args...)` —— 创建新错误
- `.Wrap(err)` —— 包装已有错误
- `.Wrapf(err, format, args...)` —— 包装并添加消息
- `.Join(err1, err2, ...)` —— 合并多个错误
- `.Recover(fn)` / `.Recoverf(fn, format, args...)` —— 将 panic 转换为错误

### 错误构建器方法

| 方法 | 使用场景 |
| --- | --- |
| `.With("key", value)` | 添加自定义键值属性（支持延迟 `func() any` 值） |
| `.WithContext(ctx, "key1", "key2")` | 从 Go context 中提取值到属性（支持延迟值） |
| `.In("domain")` | 设置特性/服务/领域 |
| `.Tags("auth", "sql")` | 添加分类标签（使用 `err.HasTag("tag")` 查询） |
| `.Code("iam_authz_missing_permission")` | 设置机器可读的错误标识符/缩写 |
| `.Public("Could not fetch user.")` | 设置面向用户的安全消息（与技术细节分离） |
| `.Hint("Runbook: https://doc.acme.org/doc/abcd.md")` | 为开发者添加调试提示 |
| `.Owner("team/slack")` | 标识负责的团队/负责人 |
| `.User(id, "k", "v")` | 添加用户标识符和属性 |
| `.Tenant(id, "k", "v")` | 添加租户/组织上下文和属性 |
| `.Trace(id)` | 添加追踪/关联 ID（默认：ULID） |
| `.Span(id)` | 添加表示一个工作单元/操作的 span ID（默认：ULID） |
| `.Time(t)` | 覆盖错误时间戳（默认：`time.Now()`） |
| `.Since(t)` | 基于自 `t` 以来的时间设置持续时间（通过 `err.Duration()` 暴露） |
| `.Duration(d)` | 设置明确的错误持续时间 |
| `.Request(req, includeBody)` | 附加 `*http.Request`（可选包含 body） |
| `.Response(res, includeBody)` | 附加 `*http.Response`（可选包含 body） |
| `oops.FromContext(ctx)` | 从存储在 Go context 中的 `OopsErrorBuilder` 开始构建 |

## 常见场景

### 数据库/仓库层

```go
func (r *UserRepository) FetchUser(id string) (*User, error) {
    query := "SELECT * FROM users WHERE id = $1"
    row, err := r.db.Query(query, id)
    if err != nil {
        return nil, oops.
            In("user-repository").
            Tags("database", "postgres").
            With("query", query).
            With("user_id", id).
            Wrapf(err, "failed to fetch user from database")
    }
    // ...
}
```

### HTTP 处理层

```go
func (h *Handler) CreateUser(w http.ResponseWriter, r *http.Request) {
    userID := getUserID(r)

    err := h.service.CreateUser(r.Context(), userID)
    if err != nil {
        return oops.
            In("http-handler").
            Tags("endpoint", "/users").
            Request(r, false).
            User(userID).
            Wrapf(err, "create user failed")
    }

    w.WriteHeader(http.StatusCreated)
}
```

### 带有可复用构建器的服务层

```go
func (s *UserService) CreateOrder(ctx context.Context, req CreateOrderRequest) error {
    builder := oops.
        In("order-service").
        Tags("orders", "checkout").
        Tenant(req.TenantID, "plan", req.Plan).
        User(req.UserID, "email", req.UserEmail)

    product, err := s.catalog.GetProduct(ctx, req.ProductID)
    if err != nil {
        return builder.
            With("product_id", req.ProductID).
            Wrapf(err, "product lookup failed")
    }

    if product.Stock < req.Quantity {
        return builder.
            Code("insufficient_stock").
            Public("Not enough items in stock.").
            With("requested", req.Quantity).
            With("available", product.Stock).
            Errorf("insufficient stock for product %s", req.ProductID)
    }

    return nil
}
```

## 错误包装最佳实践

### 应该做：直接包装，无需 nil 检查

```go
// ✓ Good — Wrap 在 err 为 nil 时返回 nil
return oops.Wrapf(err, "operation failed")

// ✗ Bad — 不必要的 nil 检查
if err != nil {
    return oops.Wrapf(err, "operation failed")
}
return nil
```

### 应该做：在每一层添加上下文

每个架构层 SHOULD 通过 Wrap/Wrapf 添加上下文 —— 至少在每个包边界处一次（不必在每次函数调用时）。

```go
// ✓ Good — 每一层添加相关上下文
func Controller() error {
    return oops.In("controller").Trace(traceID).Wrapf(Service(), "user request failed")
}

func Service() error {
    return oops.In("service").With("op", "create_user").Wrapf(Repository(), "db operation failed")
}

func Repository() error {
    return oops.In("repository").Tags("database", "postgres").Errorf("connection timeout")
}
```

### 应该做：保持错误消息低基数

错误消息 MUST 保持低基数以便 APM 聚合。在消息中插入可变数据会破坏 Datadog、Loki、Sentry 中的分组。

```go
// ✗ Bad — 高基数，破坏 APM 分组
oops.Errorf("failed to process user %s in tenant %s", userID, tenantID)

// ✓ Good — 静态消息 + 结构化属性
oops.With("user_id", userID).With("tenant_id", tenantID).Errorf("failed to process user")
```

## Panic 恢复

`oops.Recover()` MUST 用于 goroutine 边界。将 panic 转换为结构化错误：

```go
func ProcessData(data string) (err error) {
    return oops.
        In("data-processor").
        Code("panic_recovered").
        Hint("Check input data format and dependencies").
        With("panic_value", r).
        Recover(func() {
            riskyOperation(data)
        })
}
```

## 访问错误信息

`samber/oops` 错误实现了标准 `error` 接口。访问额外信息：

```go
if oopsErr, ok := err.(oops.OopsError); ok {
    fmt.Println("Code:", oopsErr.Code())
    fmt.Println("Domain:", oopsErr.Domain())
    fmt.Println("Tags:", oopsErr.Tags())
    fmt.Println("Context:", oopsErr.Context())
    fmt.Println("Stacktrace:", oopsErr.Stacktrace())
}

// 获取面向用户的消息，带回退值
publicMsg := oops.GetPublic(err, "Something went wrong")
```

### 输出格式

```go
fmt.Printf("%+v\n", err)       // verbose with stack trace
bytes, _ := json.Marshal(err)  // JSON for logging
slog.Error(err.Error(), slog.Any("error", err))  // slog integration
```

## 上下文传播

通过 Go context 携带错误上下文：

```go
func middleware(next http.Handler) http.Handler {
    return http.HandlerFunc(func(w http.ResponseWriter, r *http.Request) {
        builder := oops.
            In("http").
            Request(r, false).
            Trace(r.Header.Get("X-Trace-ID"))

        ctx := oops.WithBuilder(r.Context(), builder)
        next.ServeHTTP(w, r.WithContext(ctx))
    })
}

func handler(ctx context.Context) error {
    return oops.FromContext(ctx).Tags("handler", "users").Errorf("something failed")
}
```

关于断言、配置和更多日志示例，请参阅 [高级模式](./references/advanced.md)。

## 参考资料

- [github.com/samber/oops](https://github.com/samber/oops)
- [pkg.go.dev/github.com/samber/oops](https://pkg.go.dev/github.com/samber/oops)

## 交叉引用

- → 参见 `samber/cc-skills-golang@golang-error-handling` 技能获取通用错误处理模式
- → 参见 `samber/cc-skills-golang@golang-observability` 技能获取日志集成和结构化日志信息
