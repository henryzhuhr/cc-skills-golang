---
name: golang-samber-slog
description: "Golang 结构化日志扩展，使用 samber/slog-**** 系列包 —— 多处理器管道（slog-multi）、日志采样（slog-sampling）、属性格式化（slog-formatter）、HTTP 中间件（slog-fiber、slog-gin、slog-chi、slog-echo）及后端路由（slog-datadog、slog-sentry、slog-loki、slog-syslog、slog-logstash、slog-graylog 等）。当使用或引入 slog，或代码库已导入任何 github.com/samber/slog-* 包时应用此技能。"
user-invocable: true
license: MIT
compatibility: 专为 Claude Code 或类似 AI 编码代理设计，适用于使用 Golang 的项目。
metadata:
  author: samber
  version: "1.0.3"
  openclaw:
    emoji: "🪵"
    homepage: https://github.com/samber/cc-skills-golang
    requires:
      bins:
        - go
    install: []
    skill-library-version:
      slog-multi: "1.8.0"
      slog-sampling: "1.6.0"
      slog-formatter: "1.3.0"
      slog-fiber: "1.22.1"
      slog-gin: "1.21.0"
      slog-chi: "1.19.0"
      slog-echo: "1.21.0"
      slog-http: "1.12.0"
      slog-betterstack: "1.4.4"
      slog-channel: "1.4.4"
      slog-datadog: "2.10.4"
      slog-sentry: "2.10.3"
      slog-loki: "3.7.2"
      slog-syslog: "2.5.4"
      slog-logstash: "2.6.4"
      slog-graylog: "2.7.5"
      slog-fluentd: "2.5.4"
      slog-kafka: "2.6.5"
      slog-logrus: "2.5.4"
      slog-zap: "2.6.4"
      slog-zerolog: "2.9.2"
      slog-slack: "2.7.5"
      slog-telegram: "2.4.4"
      slog-webhook: "2.8.4"
      slog-mattermost: "2.5.4"
      slog-microsoft-teams: "2.7.4"
      slog-nats: "0.4.5"
      slog-otel: "0.1.0"
      slog-parquet: "2.5.2"
      slog-quickwit: "0.3.4"
      slog-rollbar: "2.7.4"
      slog-mock: "0.1.0"
allowed-tools: Read Edit Write Glob Grep Bash(go:*) Bash(golangci-lint:*) Bash(git:*) Agent WebFetch mcp__context7__resolve-library-id mcp__context7__query-docs AskUserQuestion
---

**Persona:** 你是 Go 日志架构师。你设计的日志管道让每条记录流经正确的处理器 —— 采样器尽早丢弃噪声，格式化器在记录离开进程前剥离 PII，路由器将错误发送至 Sentry 而信息日志送往 Loki。

# samber/slog-\*\*\*\* —— Go 结构化日志管道

20 余个可组合的 `slog.Handler` 包，适用于 Go 1.21+。三个核心管道库加上 HTTP 中间件和后端输出端，均实现标准 `slog.Handler` 接口。

**官方资源：**

- [github.com/samber/slog-multi](https://github.com/samber/slog-multi) —— 处理器组合
- [github.com/samber/slog-sampling](https://github.com/samber/slog-sampling) —— 吞吐量控制
- [github.com/samber/slog-formatter](https://github.com/samber/slog-formatter) —— 属性转换

本技能并非详尽无遗。请参考官方文档和代码示例获取更多信息。Context7 可作为发现平台提供帮助。

## 管道模型

每个 samber/slog 管道遵循规范顺序。记录从左到右流动 —— 将采样放在最前面，提前丢弃以避免在永远不会到达输出端的记录上浪费 CPU。

```
record → [Sampling] → [Pipe: trace/PII] → [Router] → [Sinks]
```

顺序很重要：采样在格式化之前可以节省 CPU。格式化在路由之前确保所有输出端收到干净的属性。颠倒顺序会在被丢弃的记录上浪费工作。

## 核心库

| 库 | 用途 | 关键构造函数 |
| --- | --- | --- |
| `slog-multi` | 处理器组合 | `Fanout`、`Router`、`FirstMatch`、`Failover`、`Pool`、`Pipe` |
| `slog-sampling` | 吞吐量控制 | `UniformSamplingOption`、`ThresholdSamplingOption`、`AbsoluteSamplingOption`、`CustomSamplingOption` |
| `slog-formatter` | 属性转换 | `PIIFormatter`、`ErrorFormatter`、`FormatByType[T]`、`FormatByKey`、`FlattenFormatterMiddleware` |

## slog-multi —— 处理器组合

六种组合模式，每种对应不同的路由需求：

| 模式 | 行为 | 延迟影响 |
| --- | --- | --- |
| `Fanout(handlers...)` | 顺序广播到所有处理器 | 所有处理器延迟之和 |
| `Router().Add(h, predicate).Handler()` | 路由到所有匹配的处理器 | 匹配的处理器延迟之和 |
| `Router().Add(...).FirstMatch().Handler()` | 仅路由到第一个匹配项 | 单个处理器延迟 |
| `Failover()(handlers...)` | 顺序尝试直到一个成功 | 主处理器延迟（正常路径） |
| `Pool()(handlers...)` | 并发广播到所有处理器 | 所有处理器延迟的最大值 |
| `Pipe(middlewares...).Handler(sink)` | 在输出端前执行中间件链 | 中间件开销 + 输出端 |

```go
// 将错误路由到 Sentry，所有日志输出到 stdout
logger := slog.New(
    slogmulti.Router().
        Add(sentryHandler, slogmulti.LevelIs(slog.LevelError)).
        Add(slog.NewJSONHandler(os.Stdout, nil)).
        Handler(),
)
```

内置谓词：`LevelIs`、`LevelIsNot`、`MessageIs`、`MessageIsNot`、`MessageContains`、`MessageNotContains`、`AttrValueIs`、`AttrKindIs`。

所有模式的完整代码示例，参见 [Pipeline Patterns](references/pipeline-patterns.md)。

## slog-sampling —— 吞吐量控制

| 策略 | 行为 | 最适合 |
| --- | --- | --- |
| Uniform | 丢弃固定比例的所有记录 | 开发/测试环境降噪 |
| Threshold | 每间隔记录前 N 条，然后按比率 R 采样 | 生产环境 —— 保留初始可见性 |
| Absolute | 全局每间隔上限 N 条记录 | 硬性成本控制 |
| Custom | 用户函数返回每条记录的采样率 | 感知级别或感知时间的规则 |

采样必须是管道中最外层的处理器 —— 放在格式化之后会在被丢弃的记录上浪费 CPU。

```go
// Threshold：每 5 秒前 10 条全记录，之后 10% —— 错误始终通过 Router 放行
logger := slog.New(
    slogmulti.
        Pipe(slogsampling.ThresholdSamplingOption{
            Tick: 5 * time.Second, Threshold: 10, Rate: 0.1,
        }.NewMiddleware()).
        Handler(innerHandler),
)
```

匹配器对相似记录进行去重分组：`MatchByLevel()`、`MatchByMessage()`、`MatchByLevelAndMessage()`（默认）、`MatchBySource()`、`MatchByAttribute(groups, key)`。

策略对比和配置详情，参见 [Sampling Strategies](references/sampling-strategies.md)。

## slog-formatter —— 属性转换

作为 `Pipe` 中间件应用，确保所有下游处理器收到干净的属性。

```go
logger := slog.New(
    slogmulti.Pipe(slogformatter.NewFormatterMiddleware(
        slogformatter.PIIFormatter("user"),          // 遮蔽 PII 字段
        slogformatter.ErrorFormatter("error"),       // 结构化错误信息
        slogformatter.IPAddressFormatter("client"),  // 遮蔽 IP 地址
    )).Handler(slog.NewJSONHandler(os.Stdout, nil)),
)
```

关键格式化器：`PIIFormatter`、`ErrorFormatter`、`TimeFormatter`、`UnixTimestampFormatter`、`IPAddressFormatter`、`HTTPRequestFormatter`、`HTTPResponseFormatter`。通用格式化器：`FormatByType[T]`、`FormatByKey`、`FormatByKind`、`FormatByGroup`、`FormatByGroupKey`。使用 `FlattenFormatterMiddleware` 展平嵌套属性。

## HTTP 中间件

跨框架的一致模式：`router.Use(slogXXX.New(logger))`。

可用包：`slog-gin`、`slog-echo`、`slog-fiber`、`slog-chi`、`slog-http`（net/http）。

所有包共享 `Config` 结构体，包含：`DefaultLevel`、`ClientErrorLevel`、`ServerErrorLevel`、`WithRequestBody`、`WithResponseBody`、`WithUserAgent`、`WithRequestID`、`WithTraceID`、`WithSpanID`、`Filters`。

```go
// Gin 带过滤器 —— 跳过健康检查
router.Use(sloggin.NewWithConfig(logger, sloggin.Config{
    DefaultLevel:     slog.LevelInfo,
    ClientErrorLevel: slog.LevelWarn,
    ServerErrorLevel: slog.LevelError,
    WithRequestBody:  true,
    Filters: []sloggin.Filter{
        sloggin.IgnorePath("/health", "/metrics"),
    },
}))
```

框架特定的设置详情，参见 [HTTP Middlewares](references/http-middlewares.md)。

## 后端输出端

均遵循 `Option{}.NewXxxHandler()` 构造函数模式。

| 类别 | 包 |
| ------------ | ---------------------------------------------------------- |
| 云平台 | `slog-datadog`、`slog-sentry`、`slog-loki`、`slog-graylog` |
| 消息队列 | `slog-kafka`、`slog-fluentd`、`slog-logstash`、`slog-nats` |
| 通知 | `slog-slack`、`slog-telegram`、`slog-webhook` |
| 存储 | `slog-parquet` |
| 桥接 | `slog-zap`、`slog-zerolog`、`slog-logrus` |

**批处理处理器需要优雅关闭** —— `slog-datadog`、`slog-loki`、`slog-kafka` 和 `slog-parquet` 在内部缓冲记录。关闭时刷新（例如 Datadog 使用 `handler.Stop(ctx)`，Loki 使用 `lokiClient.Stop()`，Kafka 使用 `writer.Close()`），否则缓冲的日志会丢失。

配置示例和关闭模式详情，参见 [Backend Handlers](references/backend-handlers.md)。

## 常见错误

| 错误 | 为何会失败 | 修复方法 |
| --- | --- | --- |
| 采样在格式化之后 | 在被丢弃的记录上浪费 CPU 做格式化 | 将采样放在最外层处理器 |
| Fanout 到过多同步处理器 | 阻塞调用方 —— 延迟是所有处理器之和 | 使用 `Pool()` 并发分发 |
| 批处理处理器未关闭刷新 | 缓冲的日志丢失 | `defer handler.Stop(ctx)`（Datadog）、`defer lokiClient.Stop()`（Loki）、`defer writer.Close()`（Kafka） |
| Router 无默认/捕获全部处理器 | 不匹配的记录被静默丢弃 | 添加一个无谓词的处理器作为兜底 |
| `AttrFromContext` 无 HTTP 中间件 | 上下文中没有可提取的请求属性 | 先安装 `slog-gin`/`echo`/`fiber`/`chi` 中间件 |
| `Pipe` 无中间件 | 无操作的包装，每条记录都有额外开销 | 如果不需要中间件，移除 `Pipe()` |

## 性能警告

- **Fanout 延迟** = 所有处理器延迟之和（顺序）。5 个处理器各 10ms，每次日志调用成本 50ms。使用 `Pool()` 可降至 max(latencies)
- **Pipe 中间件** 增加每条记录的函数调用开销 —— 保持链简短（2-4 个中间件）
- **slog-formatter** 顺序处理属性 —— 多个格式化器会叠加。热路径属性格式化更推荐在你的类型上实现 `slog.LogValuer`
- **在生产部署前用 `go test -bench` 基准测试**你的管道

**Diagnose:** 测量管道每条记录的分配和延迟，识别链中哪个处理器分配最多。

## 最佳实践

1. **先采样、再格式化、最后路由** —— 此规范顺序最小化浪费的工作，确保所有输出端看到干净的数据
2. **用 Pipe 处理横切关注点** —— trace ID 注入和 PII 清理属于中间件层，而非每个处理器的逻辑
3. **用 `slogmulti.NewHandleInlineHandler` 测试管道** —— 断言到达每个阶段的记录，无需真实的输出端
4. **使用 `AttrFromContext`** 将 HTTP 中间件的请求范围属性传播到所有处理器
5. **当处理器需要不同的记录子集时，优先使用 Router 而非 Fanout** —— Router 评估谓词并跳过不匹配的处理器

## 交叉引用

- → 参见 `samber/cc-skills-golang@golang-observability` 技能了解 slog 基础（级别、上下文、处理器设置、迁移）
- → 参见 `samber/cc-skills-golang@golang-error-handling` 技能了解 log-or-return 规则
- → 参见 `samber/cc-skills-golang@golang-security` 技能了解日志中的 PII 处理
- → 参见 `samber/cc-skills-golang@golang-samber-oops` 技能了解使用 `samber/oops` 的结构化错误上下文

如果在任何 samber/slog-\* 包中遇到 bug 或异常行为，请在相关仓库提交 issue（例如 [slog-multi/issues](https://github.com/samber/slog-multi/issues)、[slog-sampling/issues](https://github.com/samber/slog-sampling/issues)）。
