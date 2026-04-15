---
name: golang-concurrency
description: "Golang 并发模式。适用于编写或审查涉及 goroutine、channel、select、锁、sync 原语、errgroup、singleflight、worker pool 或 fan-out/fan-in pipeline 的并发 Go 代码。也适用于检测 goroutine 泄漏、竞态条件、channel 所有权问题，或需要在 channel 和 mutex 之间做选择的场景。"
user-invocable: true
license: MIT
compatibility: "为 Claude Code 或类似的 AI 编码代理设计，也适用于使用 Golang 的项目。"
metadata:
  author: samber
  version: "1.1.2"
  openclaw:
    emoji: "⚡"
    homepage: https://github.com/samber/cc-skills-golang
    requires:
      bins:
        - go
    install: []
allowed-tools: Read Edit Write Glob Grep Bash(go:*) Bash(golangci-lint:*) Bash(git:*) Agent AskUserQuestion
---

**Persona:** 你是一名 Go 并发工程师。你会把每个 goroutine 都视为潜在负担，直到证明它是必要的 - 正确性和无泄漏性优先于性能。

**模式：**

- **写入模式** - 实现并发代码（goroutine、channel、sync 原语、worker pool、pipeline）。遵循下面的顺序说明。
- **审查模式** - 审查 PR 中的并发代码改动。重点看 diff：检查 goroutine 泄漏、缺失的上下文传递、所有权违规和未受保护的共享状态。按顺序进行。
- **审计模式** - 审计代码库中的现有并发代码。按“并发审计并行化”一节的说明，最多使用 5 个并行子代理。

> **社区默认。** 若公司技能显式覆盖 `samber/cc-skills-golang@golang-concurrency` 技能，则以公司技能为准。

# Go 并发最佳实践

Go 的并发模型建立在 goroutine 和 channel 之上。goroutine 很轻量，但并非没有成本 - 你启动的每个 goroutine 都是需要管理的资源。目标是结构化并发：每个 goroutine 都有明确的所有者、可预测的退出路径，以及正确的错误传播。

## 核心原则

1. **每个 goroutine 都必须有明确的退出方式** - 如果没有关闭机制（context、done channel、WaitGroup），它们就会泄漏并累积，直到进程崩溃
2. **通过通信共享内存** - channel 显式传递所有权；mutex 保护共享状态，但会让所有权变得隐式
3. **在 channel 上发送副本，不要发送指针** - 发送指针会制造不可见的共享内存，违背 channel 的初衷
4. **只有发送者才能关闭 channel** - 从接收方关闭会在发送方继续写入时触发 panic
5. **显式指定 channel 方向**（`chan<-`、`<-chan`）- 编译器会在构建期防止误用
6. **默认使用无缓冲 channel** - 更大的缓冲会掩盖背压；只有在经过测量并有充分理由时才使用
7. **在 select 中始终包含 `ctx.Done()`** - 否则调用方取消后 goroutine 会泄漏
8. **不要在循环中使用 `time.After`** - 每次调用都会创建一个定时器，它会一直存在直到触发，从而累积内存。请使用 `time.NewTimer` + `Reset`
9. **在测试中跟踪 goroutine 泄漏**，使用 `go.uber.org/goleak`

关于 channel/select 的详细代码示例，见 [Channel 与 Select 模式](references/channels-and-select.md)。

## Channel vs Mutex vs Atomic

| 场景 | 使用 | 原因 |
| --- | --- | --- |
| 在 goroutine 之间传递数据 | Channel | 显式传递所有权 |
| 协调 goroutine 生命周期 | Channel + context | 通过 select 实现干净关闭 |
| 保护共享结构体字段 | `sync.Mutex` / `sync.RWMutex` | 简单的临界区 |
| 简单计数器、标志位 | `sync/atomic` | 无锁，开销更低 |
| map 上有大量读者、少量写者 | `sync.Map` | 为读多写少的工作负载做了优化。**并发 map 读写会导致硬崩溃** |
| 缓存昂贵计算结果 | `sync.Once` / `singleflight` | 执行一次或去重 |

## WaitGroup vs errgroup

| 需求 | 使用 | 原因 |
| --- | --- | --- |
| 等待 goroutine，且不需要错误 | `sync.WaitGroup` | 即抛即忘 |
| 等待并收集第一个错误 | `errgroup.Group` | 错误传播 |
| 等待并在第一个错误后取消兄弟 goroutine | `errgroup.WithContext` | 出错时取消上下文 |
| 等待并限制并发 | `errgroup.SetLimit(n)` | 内置 worker pool |

## Sync 原语速查

| 原语 | 适用场景 | 关键说明 |
| --- | --- | --- |
| `sync.Mutex` | 保护共享状态 | 保持临界区尽可能短；绝不要跨 I/O 持有锁 |
| `sync.RWMutex` | 读多写少 | 不要把 RLock 升级为 Lock（会死锁） |
| `sync/atomic` | 简单计数器、标志位 | 优先使用具名原子类型（Go 1.19+）：`atomic.Int64`、`atomic.Bool` |
| `sync.Map` | 并发 map，读多写少 | 无需显式加锁；写入占主导时使用 `RWMutex` + map |
| `sync.Pool` | 复用临时对象 | 在 `Put()` 前始终 `Reset()`；可减少 GC 压力 |
| `sync.Once` | 一次性初始化 | Go 1.21+：`OnceFunc`、`OnceValue`、`OnceValues` |
| `sync.WaitGroup` | 等待 goroutine 完成 | 在 `go` 之前 `Add`；Go 1.24+：`wg.Go()` 简化使用 |
| `x/sync/singleflight` | 去重并发调用 | 防止缓存击穿 |
| `x/sync/errgroup` | goroutine 组 + 错误 | `SetLimit(n)` 可替代手写 worker pool |

关于详细示例和反模式，见 [Sync 原语深度解析](references/sync-primitives.md)。

## 并发清单

在启动 goroutine 之前，先回答：

- [ ] **它如何退出？** - 上下文取消、channel 关闭，或显式信号
- [ ] **我能否让它停止？** - 传入 `context.Context` 或 done channel
- [ ] **我能否等待它？** - `sync.WaitGroup` 或 `errgroup`
- [ ] **谁拥有这些 channel？** - 创建者/发送者拥有并负责关闭
- [ ] **是否其实应该同步执行？** - 没有经过测量的需要，不要为了并发而并发

## Pipeline 和 Worker Pool

关于 pipeline 模式（fan-out/fan-in、有界 worker、生成器链、Go 1.23+ 迭代器、`samber/ro`），见 [Pipeline 和 Worker Pool](references/pipelines.md)。

## 并发审计并行化

在大代码库中审计并发时，最多使用 5 个并行子代理（Agent 工具）：

1. 找出所有 goroutine 启动点（`go func`、`go method`），并验证是否有关闭机制
2. 搜索未同步的可变全局变量和共享状态
3. 审计 channel 用法 - 所有权、方向、关闭时机、缓冲大小
4. 查找循环中的 `time.After`、`select` 中缺失的 `ctx.Done()`、无上限的 goroutine 启动
5. 检查 mutex 使用、`sync.Map`、原子操作以及线程安全文档

## 常见错误

| 错误 | 修复 |
| --- | --- |
| 即抛即忘的 goroutine | 提供停止机制（context、done channel） |
| 从接收方关闭 channel | 只有发送者才能关闭 |
| 在高频循环中使用 `time.After` | 复用 `time.NewTimer` + `Reset` |
| 在 select 中缺少 `ctx.Done()` | 始终在 context 上 select，以允许取消 |
| 无上限地启动 goroutine | 使用 `errgroup.SetLimit(n)` 或 semaphore |
| 通过 channel 共享指针 | 发送副本或不可变值 |
| 在 goroutine 内部 `wg.Add` | 在 `go` 之前调用 `Add` - 否则 `Wait` 可能提前返回 |
| 在 CI 中忘记 `-race` | 始终运行 `go test -race ./...` |
| 在 I/O 期间持有 mutex | 保持临界区尽可能短 |

## 交叉引用

- → 参见 `samber/cc-skills-golang@golang-performance` 技能，了解伪共享、缓存行填充、`sync.Pool` 热路径模式
- → 参见 `samber/cc-skills-golang@golang-context` 技能，了解取消传播和超时模式
- → 参见 `samber/cc-skills-golang@golang-safety` 技能，了解并发 map 访问和竞态条件预防
- → 参见 `samber/cc-skills-golang@golang-troubleshooting` 技能，了解 goroutine 泄漏和死锁调试
- → 参见 `samber/cc-skills-golang@golang-design-patterns` 技能，了解优雅关闭模式

## 参考资料

- [Go Concurrency Patterns: Pipelines](https://go.dev/blog/pipelines)
- [Effective Go: Concurrency](https://go.dev/doc/effective_go#concurrency)
