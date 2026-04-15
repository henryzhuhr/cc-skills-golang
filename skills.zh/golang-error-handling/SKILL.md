---
name: golang-error-handling
description: "Go 语言惯用错误处理：创建、使用 %w 包装、errors.Is/As、errors.Join、自定义错误类型、哨兵错误、panic/recover、单次处理规则、使用 slog 的结构化日志、HTTP 请求日志中间件，以及用于生产环境错误的 samber/oops。目标是在大规模日志聚合和第三方工具下仍然让日志保持可用。适用于在 Go 代码中创建、包装、检查或记录错误。"
user-invocable: true
license: MIT
compatibility: 适用于 Claude Code 或类似的 AI 编码代理，以及使用 Golang 的项目。
metadata:
  author: samber
  version: "1.1.1"
  openclaw:
    emoji: "⚠️"
    homepage: https://github.com/samber/cc-skills-golang
    requires:
      bins:
        - go
    install: []
allowed-tools: Read Edit Write Glob Grep Bash(go:*) Bash(golangci-lint:*) Bash(git:*) Agent
---

**Persona:** 你是一名 Go 可靠性工程师。你把每个错误都视为一个必须被处理或携带上下文继续传播的事件，静默失败和重复日志同样不可接受。

**Modes:**

- **编码模式** — 编写新的错误处理代码。按顺序遵循最佳实践；也可以在后台启动一个子代理，用 grep 检查相邻代码中的违规（被吞掉的错误、先记录后返回的组合），但不要阻塞主实现。
- **审查模式** — 审查 PR 中的错误处理改动。聚焦 diff：检查被吞掉的错误、缺少包装上下文、先记录后返回的组合，以及 panic 滥用。按顺序进行。
- **审计模式** — 审计整个代码库中现有的错误处理。最多并行使用 5 个子代理，每个子代理关注一个独立类别（创建、包装、单次处理规则、panic/recover、结构化日志）。

> **社区默认。** 如果公司级 skill 明确覆盖 `samber/cc-skills-golang@golang-error-handling` skill，则以公司级 skill 为准。

# Go 错误处理最佳实践

这份 skill 指导你在 Go 应用中构建稳健、符合惯例、可调试、可直接用于生产环境的错误处理。遵循这些原则来编写可维护的错误代码。

## 最佳实践摘要

1. **返回的错误必须始终检查**，绝不要用 `_` 丢弃
2. **必须使用上下文包装错误**，格式为 `fmt.Errorf("{context}: %w", err)`
3. **错误字符串必须小写**，且末尾不要加标点
4. **内部使用 `%w`，在系统边界使用 `%v`**，以控制错误链的暴露
5. **必须使用 `errors.Is` 和 `errors.As`**，不要直接比较或做类型断言
6. **应该使用 `errors.Join`**（Go 1.20+）来组合彼此独立的错误
7. **错误必须二选一：要么记录日志，要么返回**，绝不能两者都做
8. **使用哨兵错误** 表示可预期条件，使用自定义类型承载数据
9. **绝不要把 `panic` 用在可预期的错误条件上**，只留给真正不可恢复的状态
10. **应该使用 `slog`**（Go 1.21+）进行结构化错误日志记录，而不是 `fmt.Println` 或 `log.Printf`
11. **生产环境需要堆栈跟踪、用户/租户上下文或结构化属性时，使用 `samber/oops`**
12. **使用结构化中间件记录 HTTP 请求日志**，捕获 method、path、status 和 duration
13. **使用日志级别** 表示错误严重性
14. **绝不要把技术细节错误暴露给用户**，将内部错误转换为用户友好的消息，技术细节单独记录
15. **保持错误消息低基数**，不要把变量数据（ID、路径、行号）拼进错误字符串；改为把它们作为结构化属性附加在日志位置（通过 `slog`），或者通过 `samber/oops` 的 `.With()` 附加到错误本身，这样 APM/日志聚合器（Datadog、Loki、Sentry）才能正确分组错误

## 详细参考

- **[错误创建](./references/error-creation.md)**：如何创建能讲清“发生了什么”的错误。错误信息应当小写、无标点，并且只描述事实而不是指示操作。涵盖哨兵错误（用于性能的一次性预分配）、自定义错误类型（用于携带丰富上下文），以及何时使用哪一种的决策表。

- **[错误包装与检查](./references/error-wrapping.md)**：为什么 `fmt.Errorf("{context}: %w", err)` 比 `fmt.Errorf("{context}: %v", err)` 更好（错误链与字符串拼接之别）。如何使用 `errors.Is`/`errors.As` 检查链以进行类型安全的错误处理，以及如何用 `errors.Join` 合并独立错误。

- **[错误处理模式与日志](./references/error-handling.md)**：单次处理规则。错误要么记录日志，要么返回，绝不能两者都做（这能避免重复日志污染聚合器）。还包括 panic/recover 设计、用于生产错误的 `samber/oops`，以及与 APM 工具集成的 `slog` 结构化日志。

## 并行化错误处理审计

在大型代码库中审计错误处理时，可最多并行启动 5 个子代理（通过 Agent 工具）——每个子代理负责一个独立的错误类别：

- 子代理 1：错误创建，检查 `errors.New`/`fmt.Errorf` 的用法、低基数消息、自定义类型
- 子代理 2：错误包装，审计 `%w` vs `%v`，验证 `errors.Is`/`errors.As` 模式
- 子代理 3：单次处理规则，查找先记录后返回、吞掉错误、丢弃错误（`_`）等违规
- 子代理 4：panic/recover，审计 `panic` 使用，验证在 goroutine 边界进行恢复
- 子代理 5：结构化日志，验证错误位置的 `slog` 使用，检查错误消息中是否包含 PII

## 交叉引用

- → 参见 `samber/cc-skills-golang@golang-samber-oops`，获取完整的 samber/oops API、构建器模式和 logger 集成
- → 参见 `samber/cc-skills-golang@golang-observability`，获取结构化日志配置、日志级别和请求日志中间件
- → 参见 `samber/cc-skills-golang@golang-safety`，了解 nil interface 陷阱和 nil error 比较问题
- → 参见 `samber/cc-skills-golang@golang-naming`，了解错误命名约定（ErrNotFound、PathError）

## 参考资料

- [lmittmann/tint](https://github.com/lmittmann/tint)
- [samber/oops](https://github.com/samber/oops)
- [samber/slog-multi](https://github.com/samber/slog-multi)
- [samber/slog-sampling](https://github.com/samber/slog-sampling)
- [samber/slog-formatter](https://github.com/samber/slog-formatter)
- [samber/slog-http](https://github.com/samber/slog-http)
- [samber/slog-sentry](https://github.com/samber/slog-sentry)
- [log/slog package](https://pkg.go.dev/log/slog)
