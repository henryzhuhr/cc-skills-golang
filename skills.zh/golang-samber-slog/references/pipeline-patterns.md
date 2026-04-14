# 管道模式

每个 `slog-multi` 组合模式的完整代码示例。

## Fanout — 广播到所有

顺序将每条记录发送到每个处理器。延迟 = 所有处理器延迟之和。

```go
import slogmulti "github.com/samber/slog-multi"

logger := slog.New(
    slogmulti.Fanout(
        slog.NewJSONHandler(os.Stdout, nil),           // stdout
        slog.NewTextHandler(logFile, nil),              // 文件
        slogsentry.Option{Level: slog.LevelError}.NewSentryHandler(), // Sentry
    ),
)
```

**使用场景：** 每个目标必须接收每条记录（审计日志、合规性）。**不使用场景：** 处理器有不同的记录需求（使用 Router）或高延迟（使用 Pool）。

## Router — 基于谓词的路由

将记录路由到谓词匹配的 ALL 处理器。除非添加了默认处理器，否则不匹配的记录无处可去。

```go
logger := slog.New(
    slogmulti.Router().
        Add(sentryHandler, slogmulti.LevelIs(slog.LevelError)).
        Add(slackHandler, slogmulti.LevelIs(slog.LevelWarn)).
        Add(lokiHandler, slogmulti.LevelIs(slog.LevelInfo, slog.LevelDebug)).
        Add(slog.NewJSONHandler(os.Stdout, nil)). // 兜底：无谓词
        Handler(),
)
```

**内置谓词：**

```go
slogmulti.LevelIs(slog.LevelError)             // 匹配指定级别
slogmulti.LevelIsNot(slog.LevelDebug)          // 排除级别
slogmulti.MessageIs("payment processed")       // 精确消息匹配
slogmulti.MessageIsNot("healthcheck")          // 排除精确消息
slogmulti.MessageContains("timeout")           // 部分消息匹配
slogmulti.MessageNotContains("debug")          // 排除部分消息
slogmulti.AttrValueIs("module", "billing")     // 匹配属性值
slogmulti.AttrKindIs(slog.KindString)          // 匹配属性类型
```

**自定义谓词：**

```go
func recordMatchRegion(region string) func(ctx context.Context, r slog.Record) bool {
    return func(ctx context.Context, r slog.Record) bool {
        match := false
        r.Attrs(func(attr slog.Attr) bool {
            if attr.Key == "region" && attr.Value.String() == region {
                match = true
                return false
            }
            return true
        })
        return match
    }
}

logger := slog.New(
    slogmulti.Router().
        Add(slackUS, recordMatchRegion("us")).
        Add(slackEU, recordMatchRegion("eu")).
        Handler(),
)
```

**警告：** 不匹配任何谓词的记录会被静默丢弃。始终添加兜底处理器（无谓词），除非你有意丢弃不匹配的记录。

## FirstMatch — 短路路由

类似 Router 但在第一个匹配的处理器处停止。每条记录恰好发往一个目标。

```go
logger := slog.New(
    slogmulti.Router().
        Add(queryHandler, matchQueryLogs).     // 优先级 1
        Add(requestHandler, matchRequestLogs). // 优先级 2
        Add(defaultHandler).                   // 回退
        FirstMatch().
        Handler(),
)
```

**使用场景：** 基于优先级的路由，每条记录应恰好被处理一次。顺序很重要 — 将最特定的处理器放在最前面。

## Failover — 顺序回退

按顺序尝试处理器直到一个成功（返回 `nil` 错误）。如果主处理器失败，回退到备用处理器。

```go
logger := slog.New(
    slogmulti.Failover()(
        slogloki.Option{Level: slog.LevelDebug, Client: lokiClient}.NewLokiHandler(),
        slog.NewJSONHandler(localFile, nil), // 回退到本地文件
        slog.NewTextHandler(os.Stderr, nil), // 最后手段
    ),
)
```

**使用场景：** 可能不可靠的网络接收器（Loki、Logstash、远程 syslog）。主处理器处理 99.9% 的流量；回退捕获剩余的。

## Pool — 负载均衡分发

将每条记录随机分发到池中的一个处理器。当你有等效的处理器并希望分散负载时很有用。

```go
logger := slog.New(
    slogmulti.Pool()(
        lokiHandler1, // 分片 1
        lokiHandler2, // 分片 2
        lokiHandler3, // 分片 3
    ),
)
```

**使用场景：** 多个等效接收器，需要吞吐量分配。延迟 = 单个处理器延迟（不像 Fanout 是求和）。

## Pipe — 中间件链

链接中间件函数，在记录到达最终处理器之前拦截、转换或丰富记录。

```go
logger := slog.New(
    slogmulti.
        Pipe(samplingMiddleware).              // 步骤 1：丢弃噪声
        Pipe(piiScrubbingMiddleware).          // 步骤 2：遮蔽 PII
        Pipe(traceInjectionMiddleware).        // 步骤 3：添加 trace_id
        Pipe(slogmulti.RecoverHandlerError(    // 步骤 4：捕获处理器 panic
            func(ctx context.Context, record slog.Record, err error) {
                log.Println("handler error:", err)
            },
        )).
        Handler(slog.NewJSONHandler(os.Stdout, nil)),
)
```

## 内联处理器和中间件

无需定义完整结构体即可快速创建处理器。

```go
// 内联处理器 — 用于测试或简单消费者
handler := slogmulti.NewHandleInlineHandler(
    func(ctx context.Context, groups []string, attrs []slog.Attr, record slog.Record) error {
        fmt.Printf("LOG: %s %s\n", record.Level, record.Message)
        return nil
    },
)

// 内联中间件 — 拦截和转换记录
middleware := slogmulti.NewHandleInlineMiddleware(
    func(ctx context.Context, record slog.Record, next func(context.Context, slog.Record) error) error {
        record.AddAttrs(slog.String("service", "my-api"))
        return next(ctx, record)
    },
)
```

## AttrFromContext — 请求范围属性

HTTP 中间件（`slog-gin`、`slog-echo` 等）将请求属性注入到 context 中。后端处理器通过 `AttrFromContext` 提取它们。

```go
// 后端处理器从 context 提取 trace_id
handler := slogsentry.Option{
    Level: slog.LevelError,
    AttrFromContext: []func(ctx context.Context) []slog.Attr{
        func(ctx context.Context) []slog.Attr {
            if traceID := ctx.Value("trace_id"); traceID != nil {
                return []slog.Attr{slog.String("trace_id", traceID.(string))}
            }
            return nil
        },
    },
}.NewSentryHandler()
```

**重要：** `AttrFromContext` 仅在 context 实际包含预期值时有效。这需要 HTTP 中间件（如 `slog-gin`）先填充 context。没有中间件时，`AttrFromContext` 静默返回 nil。

## 完整生产级管道

规范排序：采样 → 中间件（PII、trace） → 路由 → 接收器。

```go
import (
    slogmulti "github.com/samber/slog-multi"
    slogsampling "github.com/samber/slog-sampling"
    slogformatter "github.com/samber/slog-formatter"
    slogsentry "github.com/samber/slog-sentry/v2"
    slogloki "github.com/samber/slog-loki/v3"
)

// 1. 采样：每 5 秒前 20 条，然后 10%
sampling := slogsampling.ThresholdSamplingOption{
    Tick: 5 * time.Second, Threshold: 20, Rate: 0.1,
}.NewMiddleware()

// 2. PII 清洗
pii := slogformatter.NewFormatterMiddleware(
    slogformatter.PIIFormatter("user"),
    slogformatter.IPAddressFormatter("client_ip"),
)

// 3. 错误恢复
recovery := slogmulti.RecoverHandlerError(func(ctx context.Context, r slog.Record, err error) {
    log.Printf("slog handler error: %v", err)
})

// 4. 接收器
sentryHandler := slogsentry.Option{Level: slog.LevelError}.NewSentryHandler()
lokiHandler := slogloki.Option{Level: slog.LevelDebug, Client: lokiClient}.NewLokiHandler()
defer lokiClient.Stop() // 刷新缓冲的日志

// 5. 组合 — 错误绕过采样，其他所有记录被采样
logger := slog.New(
    slogmulti.
        Pipe(pii).            // 对所有记录清洗 PII
        Pipe(recovery).       // 捕获 panic
        Handler(
            slogmulti.Router().
                Add(sentryHandler, slogmulti.LevelIs(slog.LevelError)).  // 错误：不采样
                Add(slogmulti.                                            // 其他所有：采样
                    Pipe(sampling).
                    Handler(lokiHandler),
                ).
                FirstMatch().  // 在第一个匹配的路由处停止 — 错误不会落入采样路径
                Handler(),
        ),
)
slog.SetDefault(logger)
```
