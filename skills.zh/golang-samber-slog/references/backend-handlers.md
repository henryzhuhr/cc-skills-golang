# Backend Handlers

所有后端处理器均实现 `slog.Handler` 接口，并遵循 `Option{}.NewXxxHandler()` 构造函数模式。

## 通用 Option 字段

每个处理器的 `Option` 结构体包含：

| 字段 | 用途 |
| --- | --- |
| `Level` | 最低日志级别（默认：`slog.LevelDebug`） |
| `AddSource` | 在日志输出中包含源文件/行号 |
| `ReplaceAttr` | 在发出前修改属性的回调函数 |
| `Converter` | 目标格式的自定义 payload 构建器 |
| `AttrFromContext` | 从 `context.Context` 提取属性的函数切片 |

## 云平台后端

### Datadog —— `slog-datadog`

```go
import slogdatadog "github.com/samber/slog-datadog/v2"

handler := slogdatadog.Option{
    Level: slog.LevelInfo,
    // Service、Source、Hostname、Tags 通过 Datadog 客户端配置
}.NewDatadogHandler()
defer handler.(interface{ Stop(context.Context) error }).Stop(context.Background()) // 必需：刷新缓冲的日志
```

**批处理模式** 是默认模式 —— 日志被缓冲并定期发送（默认 5 秒）。关闭时调用 `Stop(ctx)`，否则缓冲的日志会丢失。处理器还暴露 `Flush(ctx)` 用于生命周期中途的刷新。对于同步传递，检查 Option 配置。

### Sentry —— `slog-sentry`

```go
import slogsentry "github.com/samber/slog-sentry/v2"

handler := slogsentry.Option{
    Level:   slog.LevelWarn,
    Hub:     sentry.CurrentHub(),
    AddSource: true,
}.NewSentryHandler()

// 关闭时刷新
defer sentry.Flush(2 * time.Second)
```

**识别的属性：** `error`（任何错误类型）、`request`（\*http.Request）、`dist`、`environment`、`release`、`server_name`、`transaction`。使用 `slog.Group("tags", ...)` 设置 Sentry 标签，使用 `slog.Group("user", ...)` 设置用户上下文。

**错误键：** 全局 `ErrorKeys = []string{"error", "err"}` —— 具有这些键的属性被视为错误对象。

### Loki —— `slog-loki`

```go
import slogloki "github.com/samber/slog-loki/v3"

lokiClient, _ := loki.New(lokiCfg)
defer lokiClient.Stop() // 必需：刷新缓冲的日志

handler := slogloki.Option{
    Level:  slog.LevelDebug,
    Client: lokiClient,
}.NewLokiHandler()
```

**Labels vs 元数据：** 默认情况下，属性作为 Loki labels 发送。对于高基数数据（请求 ID、trace ID），启用 `HandleRecordsWithMetadata: true` 以作为结构化元数据发送 —— 这避免 label 爆炸导致 Loki 性能下降。

### Graylog —— `slog-graylog`

```go
import sloggraylog "github.com/samber/slog-graylog/v2"

gelfWriter, _ := gelf.NewWriter("localhost:12201")
handler := sloggraylog.Option{
    Level:  slog.LevelDebug,
    Writer: gelfWriter,
}.NewGraylogHandler()
```

使用 GELF（Graylog Extended Log Format）通过 UDP 传输。

## 消息队列后端

### Kafka —— `slog-kafka`

```go
import slogkafka "github.com/samber/slog-kafka/v2"

writer := &kafka.Writer{
    Addr:  kafka.TCP("localhost:9092"),
    Topic: "logs",
    Async: true, // 非阻塞写入
}
handler := slogkafka.Option{
    Level:       slog.LevelDebug,
    KafkaWriter: writer,
    Timeout:     60 * time.Second,
}.NewKafkaHandler()
defer writer.Close() // 必需：刷新待发送的消息
```

### Fluentd —— `slog-fluentd`

```go
import slogfluentd "github.com/samber/slog-fluentd/v2"

client, _ := fluent.New(fluent.Config{
    FluentHost: "localhost", FluentPort: 24224,
})
handler := slogfluentd.Option{
    Level:  slog.LevelDebug,
    Client: client,
    Tag:    "api",
}.NewFluentdHandler()
defer client.Close()
```

### Logstash —— `slog-logstash`

```go
import sloglogstash "github.com/samber/slog-logstash/v2"

conn, _ := net.Dial("tcp", "localhost:9999")
handler := sloglogstash.Option{
    Level: slog.LevelDebug,
    Conn:  conn,
}.NewLogstashHandler()
defer conn.Close()
```

输出格式：JSON，包含 `@timestamp`、`level`、`message`、`error`、`extra` 字段。

## 通知后端

### Slack —— `slog-slack`

```go
import slogslack "github.com/samber/slog-slack/v2"

// 通过 webhook
handler := slogslack.Option{
    Level:      slog.LevelError,
    WebhookURL: "https://hooks.slack.com/services/...",
    Channel:    "alerts",
}.NewSlackHandler()

// 通过 bot token
handler := slogslack.Option{
    Level:    slog.LevelError,
    BotToken: "xoxb-...",
    Channel:  "alerts",
}.NewSlackHandler()
```

### Telegram —— `slog-telegram`

```go
import slogtelegram "github.com/samber/slog-telegram/v2"

handler := slogtelegram.Option{
    Level:    slog.LevelError,
    Token:    "your-bot-token",
    Username: "@your-channel",
}.NewTelegramHandler()
```

### Webhook —— `slog-webhook`

```go
import slogwebhook "github.com/samber/slog-webhook/v2"

handler := slogwebhook.Option{
    Level:    slog.LevelError,
    Endpoint: "https://webhook.site/your-id",
    Timeout:  10 * time.Second,
}.NewWebhookHandler()
```

## 存储后端

### Parquet —— `slog-parquet`

```go
import slogparquet "github.com/samber/slog-parquet/v2"

buffer := slogparquet.NewParquetBuffer(bucket, "logs/", 10000, 5*time.Minute)
defer buffer.Flush(true) // 必需：同步刷新剩余记录

handler := slogparquet.Option{
    Level:  slog.LevelDebug,
    Buffer: buffer,
}.NewParquetHandler()
```

使用 Thanos `objstore.Bucket` 进行云存储（S3、GCS、Azure）。记录被缓冲并在达到 `maxRecords` 或 `maxInterval` 时作为 Parquet 文件写入。

## 日志桥接

将 `slog.Handler` 接口桥接到传统日志框架。用于从 Zap/Zerolog/Logrus 增量迁移到 slog 的过程中。

### slog-zap

```go
import slogzap "github.com/samber/slog-zap/v2"

zapLogger, _ := zap.NewProduction()
handler := slogzap.Option{
    Level:  slog.LevelDebug,
    Logger: zapLogger,
}.NewZapHandler()
slog.SetDefault(slog.New(handler))
// 现在所有 slog.Info() 调用都通过 Zap 路由
```

### slog-zerolog

```go
import slogzerolog "github.com/samber/slog-zerolog/v2"

zerologLogger := zerolog.New(zerolog.ConsoleWriter{Out: os.Stderr})
handler := slogzerolog.Option{
    Level:  slog.LevelDebug,
    Logger: &zerologLogger,
}.NewZerologHandler()
```

### slog-logrus

```go
import sloglogrus "github.com/samber/slog-logrus/v2"

handler := sloglogrus.Option{
    Level:  slog.LevelDebug,
    Logger: logrus.StandardLogger(),
}.NewLogrusHandler()
```

## 优雅关闭清单

在内部缓冲记录且必须在关闭时关闭的处理器：

| 处理器 | 关闭方法 | 不执行的后果 |
| --- | --- | --- |
| `slog-datadog` | `handler.Stop(ctx)` | 缓冲的日志丢失（默认 5 秒批次） |
| `slog-loki` | `lokiClient.Stop()` | 待推送的请求被丢弃 |
| `slog-kafka` | `writer.Close()` | 待发送的消息永远不会发出 |
| `slog-parquet` | `buffer.Flush(true)` | 部分 Parquet 文件未刷新到存储 |

对于非批处理处理器（Sentry、Slack、Telegram、Webhook），日志同步发送 —— 无需关闭，但建议使用 `sentry.Flush(timeout)`。

```go
// 生产关闭模式
func main() {
    lokiClient, _ := loki.New(lokiCfg)
    defer lokiClient.Stop() // 刷新缓冲的日志

    lokiHandler := slogloki.Option{
        Level: slog.LevelDebug, Client: lokiClient,
    }.NewLokiHandler()

    // 使用信号处理实现优雅关闭
    ctx, stop := signal.NotifyContext(context.Background(), os.Interrupt)
    defer stop()

    // ... 启动服务器 ...
    <-ctx.Done()
    // defer 的 Stop() 在此处执行，刷新缓冲的日志
}
```
