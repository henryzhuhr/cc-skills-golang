# 操作符指南

samber/ro 提供 150+ 操作符，按类别组织。所有操作符都是泛型函数，接收和返回 `Observable[T]`，设计为通过 `Pipe` 链式调用。

## 管道构建

```go
// 类型化管道（Pipe1 到 Pipe25）— 编译时类型安全
result := ro.Pipe2(source, op1, op2)
result := ro.Pipe3(source, op1, op2, op3)

// 非类型化管道 — 使用 any，失去类型检查
result := ro.Pipe(source, op1, op2, op3)

// 可复用的操作符组合（柯里化）
transform := ro.PipeOp2(op1, op2) // 返回 func(Observable[A]) Observable[C]
result := transform(source)

// 同步收集
values, err := ro.Collect(observable)
```

## 创建操作符

从各种源创建可观察对象。通常是 `Pipe` 的第一个参数。

| 操作符 | 签名 | 用途 |
| --- | --- | --- |
| `Just` | `Just[T](values ...T) Observable[T]` | 发射指定值然后完成 |
| `Of` | `Of[T](values ...T) Observable[T]` | Just 的别名 |
| `FromSlice` | `FromSlice[T](items []T) Observable[T]` | 从现有切片创建 |
| `FromChannel` | `FromChannel[T](ch <-chan T) Observable[T]` | 将 Go channel 包装为可观察对象 |
| `Range` | `Range(start, end int) Observable[int]` | 发射整数序列 |
| `RangeWithStep` | `RangeWithStep(start, end, step int) Observable[int]` | 自定义步长的整数序列 |
| `RangeWithInterval` | `RangeWithInterval(start, end int, d time.Duration) Observable[int]` | 带延迟间隔的整数序列 |
| `RangeWithStepAndInterval` | `RangeWithStepAndInterval(start, end, step int, d time.Duration) Observable[int]` | 步长 + 间隔组合 |
| `Interval` | `Interval(d time.Duration) Observable[int64]` | 按间隔发射连续整数（无限） |
| `IntervalWithInitial` | `IntervalWithInitial(initial, d time.Duration) Observable[int64]` | 带初始延迟的间隔 |
| `Timer` | `Timer(d time.Duration) Observable[int64]` | 延迟后单次发射 |
| `Repeat` | `Repeat[T](item T, count int64) Observable[T]` | 重复发射值 N 次 |
| `RepeatWithInterval` | `RepeatWithInterval[T](item T, count int64, d time.Duration) Observable[T]` | 带延迟间隔的重复 |
| `Defer` | `Defer[T](factory func() Observable[T]) Observable[T]` | 订阅时惰性创建可观察对象 |
| `Future` | `Future[T](factory func() (T, error)) Observable[T]` | 从函数获取单个异步值 |
| `Start` | `Start(cb func() (any, error)) Observable[any]` | 执行回调并发射结果 |
| `Empty` | `Empty[T]() Observable[T]` | 立即完成，不发射值 |
| `Never` | `Never[T]() Observable[T]` | 永不发射或完成 |
| `Throw` | `Throw[T](err error) Observable[T]` | 立即报错 |

```go
// 自定义可观察对象，直接控制
obs := ro.NewObservable[int](func(ctx context.Context, observer ro.Observer[int]) error {
    observer.Next(1)
    observer.Next(2)
    observer.Complete()
    return nil
})
```

## 转换操作符

转换流中的每个值。

| 操作符 | 用途 |
| --- | --- |
| `Map[T, R](fn func(T) R)` | 转换每个值 T -> R |
| `MapI[T, R](fn func(T, int64) R)` | 带索引的 Map |
| `MapErr[T, R](fn func(T) (R, error))` | 可能失败的 Map — 错误会传播 |
| `MapWithContext[T, R](fn func(ctx, T) (ctx, R))` | 可访问 context 的 Map |
| `MapTo[T, R](output R)` | 将所有值替换为常量 |
| `FlatMap[T, R](fn func(T) Observable[R])` | 将每个值映射为可观察对象，扁平化结果 |
| `MergeMap[T, R](fn func(T) Observable[R])` | FlatMap 的别名 |
| `Scan[T, R](fn func(R, T) R, seed R)` | 运行累积，发射每个中间状态 |
| `Reduce[T, R](fn func(R, T) R, seed R)` | 累积，仅发射最终结果 |
| `GroupBy[T, K](fn func(T) K)` | 按键分区为分组可观察对象 |
| `Cast[T, U]()` | 类型转换值 |
| `Flatten[T]()` | 将 `Observable[[]T]` 扁平化为 `Observable[T]` |
| `Materialize[T]()` | 将值包装为 `Notification[T]`（next/error/complete） |
| `Dematerialize[T]()` | 将 `Notification[T]` 解包回值 |
| `Timestamp[T]()` | 发射带发射时间的 `TimestampValue[T]` |
| `TimeInterval[T]()` | 发射带距上次发射时间的 `IntervalValue[T]` |

```go
// FlatMap: 对每个用户 ID，获取其订单（返回可观察对象）
orders := ro.Pipe2(
    userIDs,
    ro.FlatMap(func(id int) ro.Observable[Order] {
        return fetchOrders(id)
    }),
    ro.Filter(func(o Order) bool { return o.Status == "paid" }),
)

// Scan: 运行求和
ro.Pipe1(
    ro.Just(1, 2, 3, 4, 5),
    ro.Scan(func(acc, x int) int { return acc + x }, 0),
)
// 发射: 1, 3, 6, 10, 15
```

## 过滤操作符

从流中选择性地发射值。

| 操作符 | 用途 |
| --- | --- |
| `Filter[T](fn func(T) bool)` | 仅发射匹配谓词的值 |
| `FilterI[T](fn func(T, int64) bool)` | 带索引的 Filter |
| `FilterWithContext[T](fn func(ctx, T) (ctx, bool))` | 可访问 context 的 Filter |
| `Distinct[T comparable]()` | 仅发射唯一值 |
| `DistinctBy[T, K](fn func(T) K)` | 按 key 函数去重 |
| `Take[T](n int64)` | 发射前 N 个值然后完成 |
| `TakeLast[T](n int)` | 发射最后 N 个值 |
| `TakeWhile[T](fn func(T) bool)` | 当谓词为 true 时发射，然后完成 |
| `TakeUntil[T, S](signal Observable[S])` | 发射直到信号可观察对象发射 |
| `Skip[T](n int64)` | 跳过前 N 个值 |
| `SkipLast[T](n int)` | 跳过最后 N 个值 |
| `SkipWhile[T](fn func(T) bool)` | 当谓词为 true 时跳过 |
| `SkipUntil[T, S](signal Observable[S])` | 跳过直到信号发射 |
| `Head[T]()` | 仅第一个元素 |
| `Tail[T]()` | 除第一个外的所有元素 |
| `ElementAt[T](n int)` | 指定索引处的元素 |
| `ElementAtOrDefault[T](n int64, fallback T)` | 指定索引处的元素或默认值 |
| `Find[T](fn func(T) bool)` | 第一个匹配谓词的值 |
| `First[T](fn func(T) bool)` | 第一个匹配的值 |
| `Last[T](fn func(T) bool)` | 最后一个匹配的值 |
| `Contains[T](fn func(T) bool)` | 发射 bool：是否有值匹配 |

所有过滤操作符都有 `I`（带索引）、`WithContext` 和 `IWithContext` 变体。

## 组合操作符

将多个可观察对象合并为一个。

| 操作符 | 用途 |
| --- | --- |
| `Merge[T](sources ...Observable[T])` | 交叉发射所有源的值 |
| `MergeWith[T](obs ...Observable[T])` | 可链式调用的 merge |
| `MergeAll[T]()` | 通过合并扁平化 `Observable[Observable[T]]` |
| `Concat[T](obs ...Observable[T])` | 顺序：完成第一个后再开始第二个 |
| `ConcatWith[T](obs ...Observable[T])` | 可链式调用的 concat |
| `ConcatAll[T]()` | 通过顺序拼接扁平化 |
| `Zip2[A, B](a, b)` | 将 2 个源的值配对为 `lo.Tuple2` |
| `Zip3` ... `Zip6` | 将 3-6 个源压缩为对应的 `lo.Tuple` |
| `ZipWith[A, B](obsB)` | 可链式调用的 zip |
| `CombineLatest2[A, B](a, b)` | 任一源发射时发射组合的最新值 |
| `CombineLatest3` ... `CombineLatest5` | 组合 3-5 个源 |
| `CombineLatestWith[A, B](obsB)` | 可链式调用的 combine-latest |
| `Race[T](sources ...Observable[T])` | 从最先发射的源发射 |
| `Amb[T](sources ...)` | Race 的别名 |
| `StartWith[T](prefixes ...T)` | 在源发射前前置值 |
| `EndWith[T](suffixes ...T)` | 在源完成后追加值 |

```go
// Zip: 将用户与其设置配对
ro.Zip2(userStream, settingsStream)
// 发射: lo.Tuple2[User, Settings]

// CombineLatest: 任一变化时重新发射
ro.CombineLatest2(priceStream, quantityStream)
// 每次任一更新时发射最新的 (price, quantity) 对
```

## 数学与聚合

| 操作符 | 用途 |
| --- | --- |
| `Count[T]()` | 发射值的计数 |
| `Sum[T Numeric]()` | 所有值的总和 |
| `Average[T Numeric]()` | 平均值，float64 |
| `Max[T Numeric]()` | 最大值 |
| `Min[T Numeric]()` | 最小值 |
| `Abs()` | 绝对值（float64） |
| `Ceil()` / `Floor()` / `Round()` / `Trunc()` | 舍入（float64） |
| `CeilWithPrecision(n)` / `FloorWithPrecision(n)` | 带小数位的舍入 |
| `Clamp[T](lower, upper)` | 将值约束到范围 |

## 错误处理

| 操作符 | 用途 |
| --- | --- |
| `Catch[T](fn func(error) Observable[T])` | 捕获错误，切换到恢复可观察对象 |
| `OnErrorReturn[T](value T)` | 用回退值替换错误 |
| `OnErrorResumeNextWith[T](obs ...Observable[T])` | 错误时继续备用可观察对象 |
| `Retry[T]()` | 错误时无限重试 |
| `RetryWithConfig[T](cfg RetryConfig)` | 带最大尝试次数、延迟、退避的重试 |
| `ThrowIfEmpty[T](fn func() error)` | 流空完成时报错 |

```go
// 指数退避的 RetryConfig
ro.RetryWithConfig[Response](ro.RetryConfig{
    Max:               3,
    Delay:             time.Second,
    BackoffMultiplier: 2.0,
    MaxDelay:          10 * time.Second,
})
```

## 时间与缓冲

| 操作符 | 用途 |
| --- | --- |
| `Delay[T](d time.Duration)` | 延迟整个流 |
| `DelayEach[T](d time.Duration)` | 每次发射之间的延迟 |
| `Timeout[T](d time.Duration)` | 在持续时间范围内无发射则报错 |
| `ThrottleTime[T](d time.Duration)` | 忽略距上次发射 duration 内的值 |
| `ThrottleWhen[T, t](tick Observable[t])` | 按信号限流 |
| `SampleTime[T](d time.Duration)` | 按间隔发射最新值 |
| `SampleWhen[T, t](tick Observable[t])` | 按信号采样 |
| `BufferWithCount[T](n int)` | 收集 N 项，发射为 `[]T` |
| `BufferWithTime[T](d time.Duration)` | 在时间窗口内收集 |
| `BufferWithTimeOrCount[T](n, d)` | 满足任一条件即缓冲发射 |
| `BufferWhen[T, B](boundary Observable[B])` | 缓冲直到信号 |
| `WindowWhen[T, B](boundary Observable[B])` | 窗口化为嵌套可观察对象 |
| `Pairwise[T]()` | 发射连续对 |

## 副作用（Tap / Do）

执行代码但不改变流。`Do` 是 `Tap` 的别名。

| 操作符 | 用途 |
| --- | --- |
| `Tap[T](onNext, onError, onComplete)` | 对所有事件的副作用 |
| `TapOnNext[T](fn func(T))` | 对值的副作用 |
| `TapOnError[T](fn func(error))` | 对错误的副作用 |
| `TapOnComplete[T](fn func())` | 对完成的副作用 |
| `TapOnSubscribe[T](fn func())` | 对订阅的副作用 |
| `TapOnFinalize[T](fn func())` | 对拆卸的副作用 |

全部都有 `WithContext` 变体。`Do`、`DoOnNext`、`DoOnError`、`DoOnComplete`、`DoOnSubscribe`、`DoOnFinalize` 是别名。

## 可连接与共享

| 操作符 | 用途 |
| --- | --- |
| `Share[T]()` | 冷 → 热，带引用计数 |
| `ShareWithConfig[T](cfg ShareConfig[T])` | 带重置选项的共享 |
| `ShareReplay[T](bufferSize int)` | 共享 + 向晚到订阅者重放最后 N 个值 |
| `ShareReplayWithConfig[T](n, cfg)` | 带重置选项的 ShareReplay |
| `Serialize[T]()` | 队列化发射以确保串行交付 |

```go
// ShareConfig 控制生命周期重置
ro.ShareConfig[T]{
    ResetOnComplete:       true,  // 完成时重新订阅
    ResetOnError:          true,  // 错误时重新订阅
    ResetOnReferenceCount: true,  // 计数降至 0 时重新订阅
}
```

## Context 操作符

| 操作符 | 用途 |
| --- | --- |
| `ContextReset[T](ctx context.Context)` | 替换管道 context |
| `ContextWithValue[T](key, value any)` | 向 context 添加值 |
| `ContextWithTimeout[T](d time.Duration)` | 添加超时 |
| `ContextWithDeadline[T](t time.Time)` | 添加截止时间 |
| `ContextMap[T](fn func(ctx) ctx)` | 转换 context |
| `ThrowOnContextCancel[T]()` | context 取消时报错 |

## 条件操作符

| 操作符 | 用途 |
| --- | --- |
| `All[T](fn func(T) bool)` | 发射 bool：是否所有值都匹配 |
| `DefaultIfEmpty[T](value T)` | 源空完成时发射默认值 |
| `ThrowIfEmpty[T](fn func() error)` | 空时报错 |
| `Iif[T](pred func() bool, a, b Observable[T])` | 在两个可观察对象之间选择 |
| `While[T](cond func() bool)` | 条件为 true 时重复 |
| `DoWhile[T](cond func() bool)` | 至少执行一次，条件为 true 时重复 |
| `SequenceEqual[T](obsB Observable[T])` | 发射 bool：两个流是否匹配 |

## 终止操作符

| 操作符 | 用途 |
| --- | --- |
| `Collect[T](obs Observable[T]) ([]T, error)` | 阻塞，返回所有值的切片 |
| `CollectWithContext[T](ctx, obs) ([]T, ctx, error)` | 带 context 的 Collect |
| `ToSlice[T]()` | 操作符：完成时发射 `[]T` |
| `ToChannel[T](size int)` | 转换为 `<-chan Notification[T]` |
| `ToMap[T, K, V](fn func(T) (K, V))` | 收集到 map 中 |

## Observer 与 Subscription

```go
// 完整观察者（推荐）
observer := ro.NewObserver[T](onNext, onError, onComplete)

// 可感知 context 的观察者
observer := ro.NewObserverWithContext[T](onNext, onError, onComplete)

// 便捷快捷方式
observer := ro.OnNext[T](func(v T) { ... })
observer := ro.PrintObserver[T]()  // 调试：打印所有事件
observer := ro.NoopObserver[T]()   // 丢弃所有事件

// Subscription 生命周期
sub := observable.Subscribe(observer)
sub.Wait()          // 阻塞直到完成或错误
sub.Unsubscribe()   // 取消并清理
sub.IsActive()      // 检查是否仍在运行
sub.GetError()      // 获取终止错误
```

## 调度

| 操作符 | 用途 |
| --- | --- |
| `SubscribeOn[T](bufferSize int)` | 在异步调度器上运行订阅 |
| `ObserveOn[T](bufferSize int)` | 在异步调度器上投递通知 |

## 并发模式

```go
// 安全（默认）：同步发射
ro.NewObservable[T](fn)
ro.NewSafeObservable[T](fn)

// 不安全：无同步，调用方必须保证单 goroutine 访问
ro.NewUnsafeObservable[T](fn)

// 最终安全：允许短暂的非同步期，然后同步
ro.NewEventuallySafeObservable[T](fn)
```
