# Sampling Strategies

## 为何采样

高吞吐服务产生巨大的日志量。在 10k RPS 下每条日志 1KB，产生 10MB/s —— 每天 864GB。采样可在不丢失关键事件可见性的情况下降低成本、网络带宽和存储。

关键洞察：对噪声（Debug/Info）采样，永远不对错误采样。将采样策略与基于级别的路由结合使用，使 Warn/Error 记录始终到达每个输出端。

## 策略对比

| 策略 | 构造函数 | 行为 | 开销 | 最适合 |
| --- | --- | --- | --- | --- |
| Uniform | `UniformSamplingOption` | 随机丢弃固定比例的所有记录 | 极低 | 开发/测试环境降噪 |
| Threshold | `ThresholdSamplingOption` | 每间隔记录前 N 条，然后按比率 R 采样 | 低 | 生产环境 —— 初始可见性后节流 |
| Absolute | `AbsoluteSamplingOption` | 全局每间隔上限 N 条记录 | 中 | 硬性成本/吞吐量上限 |
| Custom | `CustomSamplingOption` | 用户函数返回每条记录的采样率 | 可变 | 感知级别、感知时间、感知上下文的规则 |

## Uniform 采样

最简单的策略。均匀丢弃固定百分比的所有记录。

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

**警告：** Uniform 采样以相同比率丢弃错误和警告，与 Debug 日志无异。仅用于开发/测试环境，或与绕过采样的基于级别路由结合使用以放行高严重性记录。

## Threshold 采样

记录每个间隔内具有相同"哈希"的前 N 条记录，然后切换到基于比率的采样。哈希由 Matcher 确定。

```go
option := slogsampling.ThresholdSamplingOption{
    Tick:      5 * time.Second,
    Threshold: 10,               // 每哈希前 10 条记录：始终记录
    Rate:      0.1,              // 达到阈值后：10% 采样
    Matcher:   slogsampling.MatchByLevelAndMessage(), // 默认分组
}
```

**模式：** "让我看到每 5 秒窗口内每种消息的前 10 次出现。之后，每 10 次显示 1 次。"这保留了对新问题的初始可见性，同时限制了重复消息的噪声。

## Absolute 采样

无论有多少唯一消息存在，将总吞吐量上限固定为每个间隔的固定记录数。

```go
option := slogsampling.AbsoluteSamplingOption{
    Tick:    1 * time.Second,
    Max:     1000,                           // 上限 1000 条/秒
    Matcher: slogsampling.MatchAll(),        // 所有记录共享一个计数器
}
```

**何时使用：** 你有硬性预算 —— 例如"我们的日志后端最多能处理 1000 条/秒"或"我们按摄入的 GB 付费"。

## Custom 采样

完全控制：基于任何标准返回每条记录的采样率 [0.0, 1.0]。

```go
option := slogsampling.CustomSamplingOption{
    Sampler: func(ctx context.Context, record slog.Record) float64 {
        // 始终记录错误和警告
        if record.Level >= slog.LevelWarn {
            return 1.0
        }
        // 夜间时段：记录所有内容（低流量）
        if record.Time.Hour() < 6 || record.Time.Hour() > 22 {
            return 1.0
        }
        // 工作时段：对 info/debug 大量采样
        return 0.01 // 1%
    },
}
```

**何时使用：** 依赖一天中的时间、日志级别、特定属性或上下文值的复杂规则。比其他策略开销更高，因为函数对每条记录都执行。

## Matchers —— 记录分组

Matchers 决定记录如何被分组以进行阈值/绝对计数。具有相同哈希的记录共享一个计数器。

| Matcher | 分组依据 | 何时使用 |
| --- | --- | --- |
| `MatchAll()` | 所有记录共享一个计数器 | 全局吞吐量上限 |
| `MatchByLevel()` | 日志级别 | 不同级别不同速率 |
| `MatchByMessage()` | 消息文本 | 去重重复消息 |
| `MatchByLevelAndMessage()` | 级别 + 消息（默认） | 标准去重 |
| `MatchBySource()` | 源文件:行号 | 按调用点分组 |
| `MatchByAttribute(groups, key)` | 属性值 | 按模块、用户等分组 |
| `MatchByContextValue(key)` | 上下文值 | 按请求范围值分组 |

## 链式多个策略

堆叠采样策略实现分层控制：

```go
// 第 1 层：按消息去重（阈值）
threshold := slogsampling.ThresholdSamplingOption{
    Tick: 5 * time.Second, Threshold: 100, Rate: 0.1,
    Matcher: slogsampling.MatchByLevelAndMessage(),
}.NewMiddleware()

// 第 2 层：全局吞吐量上限（绝对）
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

## 管道顺序

采样必须是管道中的第一阶段。将其放在格式化或路由之后会在被丢弃的记录上浪费 CPU。

```
// 错误：先格式化再采样 —— 在被丢弃的记录上浪费 CPU
record → [Formatter] → [Sampling] → [Sink]

// 正确：先采样再格式化 —— 仅存活的记录被处理
record → [Sampling] → [Formatter] → [Sink]
```

要使错误免于采样，使用 `FirstMatch` Router 让错误记录匹配第一条路由并跳过采样：

```go
logger := slog.New(
    slogmulti.Router().
        Add(sentryHandler, slogmulti.LevelIs(slog.LevelError)).  // 错误：不采样，第一次匹配获胜
        Add(slogmulti.                                            // 其余：采样
            Pipe(samplingMiddleware).
            Handler(lokiHandler),
        ).
        FirstMatch().  // 在第一个匹配的路由处停止 —— 错误不会回退到采样路径
        Handler(),
)
```

## Hook 函数 —— 采样的可观测性

通过 `OnAccepted` 和 `OnDropped` hook 追踪丢弃了多少记录：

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

这让你在 Prometheus/Grafana 中监控采样比率，并根据实际流量模式调整阈值。
