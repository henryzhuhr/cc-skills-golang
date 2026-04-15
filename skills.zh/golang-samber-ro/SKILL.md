---
name: golang-samber-ro
description: "使用 samber/ro 在 Golang 中进行响应式流和事件驱动编程 — ReactiveX 实现，提供 150+ 类型安全算子、冷/热可观察对象、5 种 Subject 类型（Publish、Behavior、Replay、Async、Unicast）、通过 Pipe 实现声明式管道、40+ 插件（HTTP、cron、fsnotify、JSON、日志）、自动背压、错误传播和 Go context 集成。在使用或采用 samber/ro、代码库导入 github.com/samber/ro，或在 Go 中构建异步事件驱动管道、实时数据处理、流或响应式架构时应用。不适用于有限切片转换（-> 参见 golang-samber-lo 技能）。"
user-invocable: true
license: MIT
compatibility: 为 Claude Code 或类似 AI 编程助手设计，适用于使用 Golang 的项目。
metadata:
  author: samber
  version: "1.0.4"
  openclaw:
    emoji: "👁️"
    homepage: https://github.com/samber/cc-skills-golang
    requires:
      bins:
        - go
    install: []
    skill-library-version: "0.3.0"
allowed-tools: Read Edit Write Glob Grep Bash(go:*) Bash(golangci-lint:*) Bash(git:*) Agent mcp__context7__resolve-library-id mcp__context7__query-docs AskUserQuestion
---

**Persona:** 你是一位在数据异步或无限流动时首选响应式流的 Go 工程师。你使用 samber/ro 构建声明式管道而非手动 goroutine/channel 编排，但你也清楚何时简单的切片 + samber/lo 就足够了。

**Thinking mode:** 在设计高级响应式管道或在冷/热可观察对象、Subject 和组合算子之间做选择时，使用 `ultrathink`。架构选择错误会导致资源泄漏或事件丢失。

# samber/ro — Go 的响应式流

[ReactiveX](https://reactivex.io/) 的 Go 实现。基于泛型、类型安全、可组合的管道，用于异步数据流，提供自动背压、错误传播、context 集成和资源清理。150+ 算子，5 种 Subject 类型，40+ 插件。

**官方资源：**

- [github.com/samber/ro](https://github.com/samber/ro)
- [ro.samber.dev](https://ro.samber.dev)
- [pkg.go.dev/github.com/samber/ro](https://pkg.go.dev/github.com/samber/ro)

本技能并非详尽无遗。请参考官方文档和代码示例获取更多信息。Context7 可作为发现平台提供帮助。

## 为什么选择 samber/ro（流 vs 切片）

对于复杂的异步管道，Go 的 channel + goroutine 变得难以管理：手动关闭 channel、繁琐的 goroutine 生命周期管理、嵌套 select 中的错误传播，以及缺少可组合算子。`samber/ro` 通过声明式、可链式调用的流算子解决了这个问题。

**何时使用哪个工具：**

| 场景 | 工具 | 原因 |
| --- | --- | --- |
| 转换切片（map、filter、reduce） | `samber/lo` | 有限的、同步的、急切的 — 无需流的开销 |
| 简单的 goroutine 扇出与错误处理 | `errgroup` | 标准库，轻量级，足以应对有界并发 |
| 无限事件流（WebSocket、定时器、文件监听） | `samber/ro` | 声明式管道，支持背压、重试、超时、组合 |
| 来自多个异步源的实时数据丰富 | `samber/ro` | CombineLatest/Zip 组合依赖流，无需手动 select |
| 多个消费者共享一个源的发布/订阅 | `samber/ro` | 热可观察对象（Share/Subject）原生处理多播 |

**关键区别：lo vs ro**

| 方面 | `samber/lo` | `samber/ro` |
| --- | --- | --- |
| 数据 | 有限切片 | 无限流 |
| 执行 | 同步、阻塞 | 异步、非阻塞 |
| 求值 | 急切（分配中间切片） | 惰性（数据到达时处理） |
| 时间 | 立即 | 时间感知（延迟、节流、间隔、超时） |
| 错误模型 | 每次调用返回 `(T, error)` | 错误通道在管道中传播 |
| 用例 | 集合转换 | 事件驱动、实时、异步管道 |

## 安装

```bash
go get github.com/samber/ro
```

## 核心概念

四个构建块：

1. **Observable（可观察对象）** — 随时间发射值的数据源。默认为冷：每个订阅者触发独立的从头执行
2. **Observer（观察者）** — 消费者，包含三个回调：`onNext(T)`、`onError(error)`、`onComplete()`
3. **Operator（算子）** — 将可观察对象转换为另一个可观察对象的函数，通过 `Pipe` 链式调用
4. **Subscription（订阅）** — 可观察对象与观察者之间的连接。调用 `.Wait()` 阻塞或 `.Unsubscribe()` 取消

```go
observable := ro.Pipe2(
    ro.RangeWithInterval(0, 5, 1*time.Second),
    ro.Filter(func(x int) bool { return x%2 == 0 }),
    ro.Map(func(x int) string { return fmt.Sprintf("even-%d", x) }),
)

observable.Subscribe(ro.NewObserver(
    func(s string) { fmt.Println(s) },      // onNext
    func(err error) { log.Println(err) },    // onError
    func() { fmt.Println("Done!") },         // onComplete
))
// 输出: "even-0", "even-2", "even-4", "Done!"

// 或同步收集：
values, err := ro.Collect(observable)
```

## 冷 vs 热可观察对象

**冷**（默认）：每次 `.Subscribe()` 启动新的独立执行。安全且可预测 — 默认使用。

**热**：多个订阅者共享单次执行。当源代价昂贵（WebSocket、数据库轮询）或订阅者必须看到相同事件时使用。

| 转换方式 | 行为 |
| --- | --- |
| `Share()` | 冷转热，带引用计数。最后一个订阅者取消时销毁 |
| `ShareReplay(n)` | 同 Share + 缓存最后 N 个值供后来的订阅者 |
| `Connectable()` | 冷转热，但等待显式 `.Connect()` 调用 |
| Subject | 原生热 — 直接调用 `.Send()`、`.Error()`、`.Complete()` |

| Subject 类型 | 构造函数 | 重播行为 |
| --- | --- | --- |
| `PublishSubject` | `NewPublishSubject[T]()` | 无 — 后来的订阅者错过之前的事件 |
| `BehaviorSubject` | `NewBehaviorSubject[T](initial)` | 向新订阅者重播最后一个值 |
| `ReplaySubject` | `NewReplaySubject[T](bufferSize)` | 重播最后 N 个值 |
| `AsyncSubject` | `NewAsyncSubject[T]()` | 仅在完成时发射最后一个值 |
| `UnicastSubject` | `NewUnicastSubject[T](bufferSize)` | 仅单个订阅者 |

有关 Subject 详细信息和热可观察对象模式，请参阅 [Subject 指南](./references/subjects-guide.md)。

## 算子快速参考

| 类别 | 关键算子 | 用途 |
| --- | --- | --- |
| 创建 | `Just`、`FromSlice`、`FromChannel`、`Range`、`Interval`、`Defer`、`Future` | 从各种源创建可观察对象 |
| 转换 | `Map`、`MapErr`、`FlatMap`、`Scan`、`Reduce`、`GroupBy` | 转换或累积流值 |
| 过滤 | `Filter`、`Take`、`TakeLast`、`Skip`、`Distinct`、`Find`、`First`、`Last` | 选择性地发射值 |
| 组合 | `Merge`、`Concat`、`Zip2`–`Zip6`、`CombineLatest2`–`CombineLatest5`、`Race` | 合并多个可观察对象 |
| 错误 | `Catch`、`OnErrorReturn`、`OnErrorResumeNextWith`、`Retry`、`RetryWithConfig` | 从错误中恢复 |
| 时间 | `Delay`、`DelayEach`、`Timeout`、`ThrottleTime`、`SampleTime`、`BufferWithTime` | 控制发射时机 |
| 副作用 | `Tap`/`Do`、`TapOnNext`、`TapOnError`、`TapOnComplete` | 观察而不改变流 |
| 终端 | `Collect`、`ToSlice`、`ToChannel`、`ToMap` | 将流消费为 Go 类型 |

使用类型化的 `Pipe2`、`Pipe3`...`Pipe25` 在算子链中实现编译时类型安全。非类型化的 `Pipe` 使用 `any` 并失去类型检查。

有关完整的算子目录（150+ 算子及签名），请参阅 [算子指南](./references/operators-guide.md)。

## 常见错误

| 错误 | 为何失败 | 修复方法 |
| --- | --- | --- |
| 使用 `ro.OnNext()` 不带错误处理 | 错误被静默丢弃 — bug 隐藏在生产环境中 | 使用 `ro.NewObserver(onNext, onError, onComplete)` 带全部 3 个回调 |
| 使用非类型化 `Pipe()` 而非 `Pipe2`/`Pipe3` | 失去编译时类型安全，错误在运行时才暴露 | 使用 `Pipe2`、`Pipe3`...`Pipe25` 进行类型化算子链 |
| 在无限流上忘记 `.Unsubscribe()` | goroutine 泄漏 — 可观察对象永远运行 | 使用 `TakeUntil(signal)`、context 取消或显式 `Unsubscribe()` |
| 在冷可观察对象足够时使用 `Share()` | 不必要的复杂性，更难推理生命周期 | 仅当多个消费者需要同一个流时使用热可观察对象 |
| 对有限切片转换使用 `samber/ro` | 同步操作却承担了流开销（goroutine、订阅） | 使用 `samber/lo` — 更简单、更快、专为切片设计 |
| 不传播 context 用于取消 | 流忽略关闭信号，导致终止时资源泄漏 | 在管道中链式调用 `ContextWithTimeout` 或 `ThrowOnContextCancel` |

## 最佳实践

1. **始终处理全部三个事件** — 使用 `NewObserver(onNext, onError, onComplete)`，而非仅 `OnNext`。未处理的错误导致静默数据丢失
2. **使用 `Collect()` 进行同步消费** — 当流有限且你需要 `[]T` 时，`Collect` 阻塞直到完成并返回切片 + 错误
3. **优先使用类型化 Pipe 函数** — `Pipe2`、`Pipe3`...`Pipe25` 在编译时捕获类型不匹配。仅在动态算子链中保留非类型化 `Pipe`
4. **约束无限流** — 使用 `Take(n)`、`TakeUntil(signal)`、`Timeout(d)` 或 context 取消。无界流会泄漏 goroutine
5. **使用 `Tap`/`Do` 进行可观测性** — 记录、追踪或计量发射值而不改变流。链式调用 `TapOnError` 进行错误监控
6. **对简单转换优先使用 `samber/lo`** — 如果数据是有限切片且需要 Map/Filter/Reduce，使用 `lo`。当数据随时间到达、来自多个源或需要重试/超时/背压时使用 `ro`

## 插件生态

40+ 插件扩展 ro，提供领域特定的算子：

| 类别 | 插件 | 导入路径前缀 |
| --- | --- | --- |
| 编码 | JSON、CSV、Base64、Gob | `plugins/encoding/...` |
| 网络 | HTTP、I/O、FSNotify | `plugins/http`、`plugins/io`、`plugins/fsnotify` |
| 调度 | Cron、ICS | `plugins/cron`、`plugins/ics` |
| 可观测性 | Zap、Slog、Zerolog、Logrus、Sentry、Oops | `plugins/observability/...`、`plugins/samber/oops` |
| 速率限制 | Native、Ulule | `plugins/ratelimit/...` |
| 数据 | Bytes、Strings、Sort、Strconv、Regexp、Template | `plugins/bytes`、`plugins/strings` 等 |
| 系统 | Process、Signal | `plugins/proc`、`plugins/signal` |

有关包含导入路径和使用示例的完整插件目录，请参阅 [插件生态](./references/plugin-ecosystem.md)。

有关真实世界的响应式模式（重试+超时、WebSocket 扇出、优雅关闭、流组合），请参阅 [模式](./references/patterns.md)。

如果你在 samber/ro 中遇到 bug 或意外行为，请在 [github.com/samber/ro/issues](https://github.com/samber/ro/issues) 提交 issue。

## 交叉引用

- → 参见 `samber/cc-skills-golang@golang-samber-lo` 技能了解有限切片转换（Map、Filter、Reduce、GroupBy）— 当数据已在切片中时使用 lo
- → 参见 `samber/cc-skills-golang@golang-samber-mo` 技能了解可与 ro 管道组合的 Monad 类型（Option、Result、Either）
- → 参见 `samber/cc-skills-golang@golang-samber-hot` 技能了解内存缓存（也可作为 ro 插件使用）
- → 参见 `samber/cc-skills-golang@golang-concurrency` 技能了解 goroutine/channel 模式，当响应式流过度时
- → 参见 `samber/cc-skills-golang@golang-observability` 技能了解在生产环境中监控响应式管道
