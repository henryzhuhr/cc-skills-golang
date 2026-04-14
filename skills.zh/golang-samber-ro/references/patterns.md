# 响应式模式

使用 samber/ro 构建生产级响应式管道的真实世界模式。

## 模式 1：带重试和超时的远程调用

用自动重试、指数退避、超时和回退包装远程调用（HTTP、gRPC、数据库）。

```go
result := ro.Pipe3(
    fetchUser(userID),  // ro.Observable[User] — 包装你的远程调用
    ro.Timeout[User](5*time.Second),
    ro.RetryWithConfig[User](ro.RetryConfig{
        Max:               3,
        Delay:             500 * time.Millisecond,
        BackoffMultiplier: 2.0,
        MaxDelay:          5 * time.Second,
    }),
    ro.Catch[User](func(err error) ro.Observable[User] {
        log.Printf("remote call failed after retries: %v, using cache", err)
        return getCachedUser(userID)
    }),
)

user, err := ro.Collect(result)
```

**为什么用 ro 而非普通调用：** 声明式的重试 + 超时 + 回退仅需 10 行代码，而手动实现需要 for 循环、sleep、context 和错误跟踪。

## 模式 2：持续事件流（热可观察对象）

在多个消费者之间共享单个长连接（WebSocket、SSE、消息队列）。

```go
// 包装任意事件流源的冷可观察对象
eventStream := ro.NewObservable[TickerEvent](func(ctx context.Context, obs ro.Observer[TickerEvent]) error {
    // 连接到你的流源（WebSocket、NATS、Kafka 等）
    for {
        event, err := streamSource.Read(ctx)
        if err != nil {
            return err
        }
        obs.Next(event)
    }
})

// Share: 一个连接，多个消费者
shared := ro.Pipe1(eventStream, ro.Share[TickerEvent]())

// 消费者 1：更新 UI
shared.Subscribe(ro.OnNext(func(e TickerEvent) {
    updateDashboard(e)
}))

// 消费者 2：记录指标
shared.Subscribe(ro.OnNext(func(e TickerEvent) {
    metrics.RecordTick(e.Symbol, e.Price)
}))

// 消费者 3：阈值告警
ro.Pipe1(shared, ro.Filter(func(e TickerEvent) bool {
    return e.Price > alertThreshold
})).Subscribe(ro.OnNext(sendAlert))
```

`rohttp` 插件提供 WebSocket 和 HTTP 流式可观察对象（参见 [插件生态系统](./plugin-ecosystem.md)）。

## 模式 3：多源扇入

合并来自多个独立源的事件，批量处理。

```go
combined := ro.Pipe2(
    ro.Merge(
        apiStream,
        pushStream,
        cronScheduleStream,
    ),
    ro.Distinct[Event](),
    ro.BufferWithTimeOrCount[Event](100, 5*time.Second),
    ro.Map(func(batch []Event) ProcessResult {
        return processBatch(batch)
    }),
)
```

**何时使用 Merge vs Concat vs Zip:**

| 操作符 | 行为 | 使用场景 |
| --- | --- | --- |
| `Merge` | 交错：任一源到达即发射 | 独立流，顺序无关 |
| `Concat` | 顺序：完成第一个再开始第二个 | 有序处理、回退链 |
| `Zip` | 配对：等待每个源各一个值 | 关联数据（用户 + 设置、请求 + 响应） |
| `CombineLatest` | 最新值：任一源变化时重新发射组合值 | 依赖状态（价格 * 数量、配置 + 数据） |

## 模式 4：依赖数据组合

组合来自多个相互依赖的异步源的数据。

```go
// 并行获取用户及其订单，然后组合
profile := ro.Pipe1(
    ro.CombineLatest2(
        fetchUser(userID),
        fetchOrders(userID),
    ),
    ro.Map(func(pair lo.Tuple2[User, []Order]) UserProfile {
        return UserProfile{
            User:   pair.A,
            Orders: pair.B,
        }
    }),
)
```

对于独立数据且每个源只需要一个值时：

```go
// Zip: 等待每个源各一个值后配对
configAndData := ro.Zip2(loadConfig(), loadData())
```

## 模式 5：使用 Scan 运行聚合

在流值之间维护运行状态 — 适用于仪表板、分析、监控。

```go
type Stats struct {
    Count int
    Sum   float64
    Avg   float64
    Max   float64
}

statsStream := ro.Pipe2(
    metricsStream,
    ro.Scan(func(acc Stats, v float64) Stats {
        acc.Count++
        acc.Sum += v
        acc.Avg = acc.Sum / float64(acc.Count)
        if v > acc.Max {
            acc.Max = v
        }
        return acc
    }, Stats{}),
    ro.SampleTime[Stats](5*time.Second), // 每 5 秒发射一次统计
)
```

**Scan vs Reduce：** `Scan` 发射每个中间状态（适用于实时仪表板）。`Reduce` 仅发射最终累积值（适用于批量摘要）。

## 模式 6：错误恢复级联

分层多个错误恢复策略。

```go
resilient := ro.Pipe3(
    primaryDataSource,
    // 策略 1：重试瞬时失败
    ro.RetryWithConfig[Data](ro.RetryConfig{
        Max:   2,
        Delay: time.Second,
    }),
    // 策略 2：回退到备用源
    ro.Catch[Data](func(err error) ro.Observable[Data] {
        log.Warn("primary failed, trying secondary", "err", err)
        return secondaryDataSource
    }),
    // 策略 3：返回缓存/默认值
    ro.OnErrorReturn[Data](cachedDefault),
)
```

**顺序很重要：** 先重试（瞬时错误），然后回退源（持久错误），最后默认值（完全失败）。

## 模式 7：文件系统监控

通过防抖响应文件变更。

```go
import rofsnotify "github.com/samber/ro/plugins/fsnotify"

watcher := ro.Pipe3(
    rofsnotify.Watch("/etc/app/config/"),
    ro.Filter(func(e fsnotify.Event) bool {
        return e.Op&fsnotify.Write != 0
    }),
    ro.ThrottleTime[fsnotify.Event](2*time.Second), // 对快速保存防抖
    ro.Map(func(e fsnotify.Event) Config {
        return reloadConfig(e.Name)
    }),
)

watcher.Subscribe(ro.NewObserver(
    func(cfg Config) { applyConfig(cfg) },
    func(err error) { log.Error("config watch failed", "err", err) },
    func() { log.Info("config watcher stopped") },
))
```

## 模式 8：优雅关闭

使用 context 或信号可观察对象干净地终止无限流。

```go
import rosignal "github.com/samber/ro/plugins/signal"

// 方法 1：OS 信号
shutdown := rosignal.Notify(syscall.SIGTERM, syscall.SIGINT)

sub := ro.Pipe1(
    workStream,
    ro.TakeUntil[Work, os.Signal](shutdown),
).Subscribe(ro.NewObserver(
    processWork,
    handleError,
    func() { log.Info("gracefully stopped") },
))

sub.Wait() // 阻塞直到 SIGTERM/SIGINT

// 方法 2：Context 取消
ctx, cancel := context.WithCancel(context.Background())

sub := ro.Pipe2(
    workStream,
    ro.ContextReset[Work](ctx),
    ro.ThrowOnContextCancel[Work](),
).Subscribe(worker)

// 之后：cancel() 触发干净关闭
```

## 模式 9：带日志记录的事件驱动管道

每个阶段都有可观测性的完整生产级管道。

```go
import roslog "github.com/samber/ro/plugins/observability/slog"

pipeline := ro.Pipe5(
    eventSource,
    ro.TapOnSubscribe[Event](func() {
        slog.Info("pipeline started")
    }),
    ro.Filter(func(e Event) bool { return e.Valid() }),
    roslog.TapOnNext[Event](logger, slog.LevelDebug), // 记录每个事件
    ro.Map(enrichEvent),
    ro.BufferWithTimeOrCount[EnrichedEvent](50, 10*time.Second),
    ro.MapErr(func(batch []EnrichedEvent) (Result, error) {
        return persistBatch(batch)
    }),
    ro.TapOnError[Result](func(err error) {
        slog.Error("pipeline error", "err", err)
        metrics.IncrCounter("pipeline.errors", 1)
    }),
    ro.RetryWithConfig[Result](ro.RetryConfig{Max: 3, Delay: time.Second}),
)
```
