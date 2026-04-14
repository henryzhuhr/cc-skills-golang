# 采样策略

## 为什么要采样

高吞吐量服务产生巨大的日志量。在 10k RPS 且每条日志 1KB 的情况下，你产生 10MB/s — 每天 864GB。采样降低成本、网络带宽和存储，同时不丢失对关键事件的可见性。

关键要点：对噪声采样（Debug/Info），绝不对错误采样。将采样策略与基于级别的路由结合使用，使 Warn/Error 记录始终到达每个接收器。

## 策略比较

| 策略 | 构造函数 | 行为 | 开销 | 最适合 |
| --- | --- | --- | --- | --- |
| Uniform | `UniformSamplingOption` | 随机丢弃固定比例的所有记录 | 最小 | 开发/测试环境噪声减少 |
| Threshold | `ThresholdSamplingOption` | 每个间隔内先记录前 N 条，然后以比率 R 采样 | 低 | 生产环境 — 初始可见性然后限流 |
| Absolute | `AbsoluteSamplingOption` | 全局限制每个间隔内最多 N 条记录 | 中等 | 硬性成本/吞吐量上限 |
| Custom | `CustomSamplingOption` | 用户函数返回每条记录的采样率 | 可变 | 感知级别、感知时间、感知上下文的规则 |

## 均匀采样

最简单的策略。均匀丢弃固定比例的所有记录。

```go
import slogsampling "github.com/samber/slog-sampling"

option := slogsampling.UniformSamplingOption{
    Rate: 0.33, // 保留 33% 的记录
}

logger := slog.New(
    slogmulti.Pipe(option.NewMiddleware()).
        Handler(slog.NewJSONHandler(os.Stdout, nil)),
)
```

**警告：** 均匀采样以相同比率丢弃错误和警告以及调试日志。仅在开发/测试环境中使用，或与基于级别的路由结合使用，使高严重性记录绕过采样。

## 阈值采样

记录每个间隔内具有相同"哈希"的前 N 条记录，然后切换到基于比率的采样。哈希由 Matcher 确定。

```go
option := slogsampling.ThresholdSamplingOption{
    Tick:      5 * time.Second,
    Threshold: 10,               // 每个哈希的前 10 条记录：始终记录
    Rate:      0.1,              // 超过阈值后：10% 采样
    Matcher:   slogsampling.MatchByLevelAndMessage(), // 默认分组
}
```

**模式：** "在每 5 秒窗口内，显示每条消息的前 10 次出现。之后，显示每 10 次中的 1 次。"这保留了对新问题的初始可见性，同时限制了重复消息的噪声。

## 绝对采样

将总吞吐量限制在每个间隔内的固定记录数，无论存在多少唯一消息。

```go
option := slogsampling.AbsoluteSamplingOption{
    Tick:    1 * time.Second,
    Max:     1000,                           // 限制为每秒 1000 条记录
    Matcher: slogsampling.MatchAll(),        // 所有记录共享一个计数器
}
```

**使用场景：** 你有硬性预算 — 例如，"我们的日志后端最多处理 1000 条记录/秒"或"我们按摄入的 GB 数付费"。

## 自定义采样

完全控制：基于任何标准为每条记录返回采样率 [0.0, 1.0]。

```go
option := slogsampling.CustomSamplingOption{
    Sampler: func(ctx context.Context, record slog.Record) float64 {
        // 始终记录错误和警告
        if record.Level >= slog.LevelWarn {
            return 1.0
        }
        // 夜间：记录所有内容（流量低）
        if record.Time.Hour() < 6 || record.Time.Hour() > 22 {
            return 1.0
        }
        // 工作时间：对 info/debug 重度采样
        return 0.01 // 1%
    },
}
```

**使用场景：** 依赖于一天的时间、日志级别、特定属性或上下文值的复杂规则。比其他策略开销更高，因为函数在每条记录上运行。

## 匹配器 — 记录分组

匹配器决定如何对记录进行分组以进行阈值/绝对计数。具有相同哈希的记录共享一个计数器。

| 匹配器 | 分组依据 | 使用场景 |
| --- | --- | --- |
| `MatchAll()` | 所有记录共享一个计数器 | 全局吞吐量上限 |
| `MatchByLevel()` | 日志级别 | 每个级别不同速率 |
| `MatchByMessage()` | 消息文本 | 去重重复消息 |
| `MatchByLevelAndMessage()` | 级别 + 消息（默认） | 标准去重 |
| `MatchBySource()` | 源文件:行号 | 按调用点分组 |
| `MatchByAttribute(groups, key)` | 属性值 | 按模块、用户等分组 |
| `MatchByContextValue(key)` | Context 值 | 按请求范围的值分组 |

## 链式多个策略

堆叠采样策略实现分层控制：

```go
// 层 1：按消息去重（阈值）
threshold := slogsampling.ThresholdSamplingOption{
    Tick: 5 * time.Second, Threshold: 100, Rate: 0.1,
    Matcher: slogsampling.MatchByLevelAndMessage(),
}.NewMiddleware()

// 层 2：全局吞吐量上限（绝对）
absolute := slogsampling.AbsoluteSamplingOption{
    Tick: 1 * time.Second, Max: 1000,
    Matcher: slogsampling.MatchAll(),
}.NewMiddleware()

logger := slog.New(
    slogmulti.
        Pipe(threshold).  // 首先：按消息去重
        Pipe(absolute).   // 然后：全局上限
        Handler(handler),
)
```

## 管道排序

采样 MUST 是管道中的第一阶段。将其放在格式化或路由之后会在被丢弃的记录上浪费 CPU。

```
// 错误：先格式化再采样 — CPU 浪费在被丢弃的记录上
record → [Formatter] → [Sampling] → [Sink]

// 正确：先采样再格式化 — 仅处理幸存的记录
record → [Sampling] → [Formatter] → [Sink]
```

要使错误免于采样，使用 `FirstMatch` Router 使错误记录匹配第一个路由并跳过采样：

```go
logger := slog.New(
    slogmulti.Router().
        Add(sentryHandler, slogmulti.LevelIs(slog.LevelError)).  // 错误：不采样，first match 胜出
        Add(slogmulti.                                            // 其他所有：采样
            Pipe(samplingMiddleware).
            Handler(lokiHandler),
        ).
        FirstMatch().  // 在第一个匹配的路由处停止 — 错误不会落入采样路径
        Handler(),
)
```

## Hook 函数 — 采样的可观测性

通过 `OnAccepted` 和 `OnDropped` hook 追踪有多少记录被丢弃：

```go
var (
    acceptedCounter = prometheus.NewCounter(...)
    droppedCounter  = prometheus.NewCounter(...)
)

option := slogsampling.ThresholdSamplingOption{
    Tick: 5 * time.Second, Threshold: 10, Rate: 0.1,
    OnAccepted: func(ctx context.Context, record slog.Record) {
        acceptedCounter.Inc()
    },
    OnDropped: func(ctx context.Context, record slog.Record) {
        droppedCounter.Inc()
    },
}
```

这让你可以在 Prometheus/Grafana 中监控采样比率，并根据实际流量模式调整阈值。
