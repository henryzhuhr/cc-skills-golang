# Subject 指南

Subject 既是 Observable 也是 Observer — 它们可以接收值（通过 `Send`、`Error`、`Complete`）并被订阅。Subject 原生是**热**的：订阅者共享单次执行，后来的订阅者仅看到未来的发射（除非配置了重播）。

## 何时使用 Subject vs 冷可观察对象

| 用例 | 方式 |
| --- | --- |
| 来自已知源的数据管道（切片、channel、HTTP） | 冷可观察对象（默认） |
| 生产者和消费者解耦的事件总线 | Subject |
| 多个消费者需要相同的 WebSocket/定时器流 | 冷可观察对象 + `Share()` 或 `ShareReplay()` |
| 从非响应式命令式地推送值 | Subject |
| 回调 API 与响应式管道之间的桥接 | Subject（接收回调，发射到管道） |

## Subject 类型

### PublishSubject

标准多播。订阅者仅看到订阅**之后**发射的值。

```go
subject := ro.NewPublishSubject[string]()

// 订阅者 1
subject.Subscribe(ro.OnNext(func(s string) {
    fmt.Println("sub1:", s)
}))

subject.Send("hello")  // sub1 看到这个

// 订阅者 2（后来的）
subject.Subscribe(ro.OnNext(func(s string) {
    fmt.Println("sub2:", s)
}))

subject.Send("world")  // 两者都看到
subject.Complete()
```

**使用场景：** 广播事件，后来的订阅者不需要历史 — UI 事件、日志流、通知。

### BehaviorSubject

在订阅时立即向每个新订阅者重播**最后发射的值**（或初始值）。

```go
subject := ro.NewBehaviorSubject[int](0) // 初始值 = 0

// 订阅者 1 立即收到 0
subject.Subscribe(ro.OnNext(func(v int) {
    fmt.Println("sub1:", v) // 0, 然后 42
}))

subject.Send(42)

// 订阅者 2 立即收到 42（最新值）
subject.Subscribe(ro.OnNext(func(v int) {
    fmt.Println("sub2:", v) // 42
}))
```

**使用场景：** 订阅者需要当前状态 — 配置值、连接状态、最新价格。

### ReplaySubject

缓冲最后 **N 个值**并重播给每个新订阅者。

```go
subject := ro.NewReplaySubject[string](3) // 缓冲区大小 = 3

subject.Send("a")
subject.Send("b")
subject.Send("c")
subject.Send("d") // "a" 从缓冲区驱逐

// 后来的订阅者收到 "b"、"c"、"d"（最后 3 个）
subject.Subscribe(ro.OnNext(func(s string) {
    fmt.Println(s)
}))
```

**使用场景：** 后来的订阅者需要最近的历史 — 聊天消息、最近日志、最近 N 个股票行情。

### AsyncSubject

仅在 Subject 完成时发射**最后一个值**。如果 Subject 报错，不发射值。

```go
subject := ro.NewAsyncSubject[int]()

subject.Subscribe(ro.NewObserver(
    func(v int) { fmt.Println(v) },    // 仅收到 3
    func(err error) { },
    func() { fmt.Println("done") },
))

subject.Send(1)
subject.Send(2)
subject.Send(3)
subject.Complete() // 触发发射 3，然后 "done"
```

**使用场景：** 仅最终结果重要 — 计算结果、批次中的最后一个响应。

### UnicastSubject

仅允许**一个订阅者**。内部缓冲值直到该订阅者连接。

```go
subject := ro.NewUnicastSubject[int](100) // 缓冲区大小

subject.Send(1) // 缓冲
subject.Send(2) // 缓冲

// 单个订阅者收到缓冲 + 未来的值
subject.Subscribe(ro.OnNext(func(v int) {
    fmt.Println(v) // 1, 2, 然后未来的值
}))
// 第二次订阅会 panic 或报错
```

**使用场景：** 单个消费者带缓冲 — 作业队列、请求管道，恰好一个处理器处理事件。

## 冷转热转换

当你有一个冷可观察对象（例如 HTTP 请求）但需要多个订阅者共享它时：

### Share

```go
// 每个订阅 `cold` 的订阅者都会触发单独的 HTTP 请求
cold := httpPlugin.Get[Data](url)

// Share：单次执行，多个订阅者
hot := ro.Pipe1(cold, ro.Share[Data]())

hot.Subscribe(uiObserver)       // 共享一次 HTTP 调用
hot.Subscribe(metricsObserver)  // 相同数据，无额外请求
```

`Share` 使用引用计数：当第一个订阅者到达时源订阅，当最后一个离开时取消订阅。

### ShareReplay

```go
// 后来的订阅者获得最后 N 个值 + 未来的值
hot := ro.Pipe1(cold, ro.ShareReplay[Data](1))
```

### Connectable 可观察对象

精确控制共享订阅何时开始：

```go
connectable := ro.Connectable[Data](cold)

// 先设置订阅者
connectable.Subscribe(observer1)
connectable.Subscribe(observer2)

// 显式启动共享执行
sub, err := connectable.Connect(ctx)
```

## Subject 决策表

| Subject | 重播 | 订阅者 | 用例 |
| --- | --- | --- | --- |
| `PublishSubject` | 无 | 多个 | 事件总线、通知 |
| `BehaviorSubject` | 最后 1 个（+ 初始） | 多个 | 当前状态、配置 |
| `ReplaySubject` | 最后 N 个 | 多个 | 最近历史、聊天 |
| `AsyncSubject` | 最后 1 个（完成时） | 多个 | 最终计算结果 |
| `UnicastSubject` | 缓冲（订阅前） | 恰好 1 个 | 单消费者队列 |

## 常见 Subject 错误

| 错误 | 原因 | 修复方法 |
| --- | --- | --- |
| 在 `Complete()` 之后调用 `Send()` | 值被静默丢弃 — Subject 已终止 | 跟踪生命周期，不要复用已完成的 Subject |
| 当后来的订阅者需要历史时使用 PublishSubject | 后来的订阅者错过所有之前的事件 | 使用 BehaviorSubject（最后 1 个）或 ReplaySubject（最后 N 个） |
| 使用无界缓冲区的 ReplaySubject | 内存无限增长 | 设置显式的 `bufferSize` |
| 在 UnicastSubject 上多个订阅者 | Panic 或未定义行为 | 对多播使用 PublishSubject，对单消费者使用 UnicastSubject |
| 不在 Subject 上调用 `Complete()` | 订阅者永远等待，goroutine 泄漏 | 源完成时始终调用 `Complete()` 或 `Error()` |
