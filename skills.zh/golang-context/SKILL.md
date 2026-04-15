---
name: golang-context
description: "Golang 中对 context.Context 的惯用用法 - 创建、传播、取消、超时、截止时间、context 值，以及跨服务追踪。适用于任何 Go 代码中涉及 context.Context 的场景。"
user-invocable: true
license: MIT
compatibility: 适用于 Claude Code 或类似的 AI 编码代理，以及使用 Golang 的项目。
metadata:
  author: samber
  version: "1.1.1"
  openclaw:
    emoji: "🔗"
    homepage: https://github.com/samber/cc-skills-golang
    requires:
      bins:
        - go
    install: []
allowed-tools: Read Edit Write Glob Grep Bash(go:*) Bash(golangci-lint:*) Bash(git:*) Agent
---

> **社区默认项。** 任何显式覆盖 `samber/cc-skills-golang@golang-context` 的公司级技能都具有更高优先级。

# Go context.Context 最佳实践

`context.Context` 是 Go 用于在 API 边界和 goroutine 之间传播取消信号、截止时间以及请求范围值的机制。可以把它看作一次请求的“会话” - 它把属于同一工作单元的所有操作串联起来。

## 最佳实践摘要

1. 同一个 context MUST 贯穿整个请求生命周期：HTTP handler → service → DB → external APIs
2. `ctx` MUST 是第一个参数，命名为 `ctx context.Context`
3. NEVER 把 context 存进 struct - 应通过函数参数显式传递
4. NEVER 传入 `nil` context - 如果不确定就用 `context.TODO()`
5. 在 `WithCancel`/`WithTimeout`/`WithDeadline` 后，`cancel()` MUST 立即使用 `defer` 释放
6. `context.Background()` MUST 只在顶层使用（main、init、tests）
7. **使用 `context.TODO()`** 作为占位符：你知道这里需要 context，但暂时还没有
8. NEVER 在请求路径中途新建 `context.Background()`
9. Context value 的 key MUST 使用未导出类型，以避免冲突
10. Context values MUST 只携带请求范围元数据 - NEVER 传递函数参数
11. 当启动必须超过父请求生命周期的后台工作时，**使用 `context.WithoutCancel`**（Go 1.21+）

## 创建 Context

| 场景 | 使用方式 |
| --- | --- |
| 入口点（main、init、test） | `context.Background()` |
| 函数需要 context，但调用方暂时还没提供 | `context.TODO()` |
| 在 HTTP handler 内部 | `r.Context()` |
| 需要取消控制 | `context.WithCancel(parentCtx)` |
| 需要截止时间/超时 | `context.WithTimeout(parentCtx, duration)` |

## Context 传播：核心原则

最重要的规则是：**让同一个 context 贯穿整个调用链**。只要传播正确，取消父 context 就会自动取消所有下游工作。

```go
// ✗ 不佳 - 新建了一个 context，打断了调用链
func (s *OrderService) Create(ctx context.Context, order Order) error {
    return s.db.ExecContext(context.Background(), "INSERT INTO orders ...", order.ID)
}

// ✓ 正确 - 传递调用方的 context
func (s *OrderService) Create(ctx context.Context, order Order) error {
    return s.db.ExecContext(ctx, "INSERT INTO orders ...", order.ID)
}
```

## 深入阅读

- **[取消、超时与截止时间](./references/cancellation.md)** - 取消如何传播：`WithCancel` 用于手动取消，`WithTimeout` 用于在一段时间后自动取消，`WithDeadline` 用于绝对时间截止。包括并发代码中监听（`<-ctx.Done()`）的模式、`AfterFunc` 回调，以及 `WithoutCancel` 适用于必须超出父请求生命周期的操作（例如审计日志）。

- **[Context 值与跨服务追踪](./references/values-tracing.md)** - 安全的 context value 模式：使用未导出 key 类型避免命名空间冲突，什么时候该用 context value（request ID、user ID），什么时候该用函数参数。追踪 context 的传播：OpenTelemetry trace headers、用于日志聚合的 correlation ID，以及在服务边界间对 context 进行编组/解组。

- **[HTTP 服务与服务调用中的 Context](./references/http-services.md)** - HTTP handler 的 context：使用 `r.Context()` 实现请求范围取消、接入中间件，并向服务层传播。HTTP client 模式：`NewRequestWithContext`、客户端超时，以及对 context 感知的重试。数据库操作：始终使用 `*Context` 变体（`QueryContext`、`ExecContext`）以遵守截止时间。

## 交叉引用

- → 查看 `samber/cc-skills-golang@golang-concurrency` 技能，了解使用 context 的 goroutine 取消模式
- → 查看 `samber/cc-skills-golang@golang-database` 技能，了解 context 感知的数据库操作（QueryContext、ExecContext）
- → 查看 `samber/cc-skills-golang@golang-observability` 技能，了解基于 OpenTelemetry 的 trace context 传播
- → 查看 `samber/cc-skills-golang@golang-design-patterns` 技能，了解超时与韧性模式

## 用 Linters 强制检查

很多 context 相关的坑都能被 linters 自动发现：`govet`、`staticcheck`。→ 查看 `samber/cc-skills-golang@golang-linter` 技能，了解配置与用法。
