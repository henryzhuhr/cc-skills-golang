---
name: golang-observability
description: "Golang 日常可观测性——生产环境中始终开启的信号。涵盖使用 slog 的结构化日志、Prometheus 指标、OpenTelemetry 分布式追踪、基于 pprof/Pyroscope 的持续分析、服务端 RUM 事件追踪、告警以及 Grafana 仪表盘。适用于为 Go 服务添加生产监控埋点、设置指标或告警、接入 OpenTelemetry tracing、关联日志与 trace、将遗留 logger（zap/logrus/zerolog）迁移到 slog、为新功能补齐可观测性，或实现符合 GDPR/CCPA 的 Customer Data Platforms (CDP) 追踪。不适用于临时性的深度性能排查（→ 参见 golang-benchmark 和 golang-performance skills）。"
user-invocable: true
license: MIT
compatibility: Designed for Claude Code or similar AI coding agents, and for projects using Golang.
metadata:
  author: samber
  version: "1.1.3"
  openclaw:
    emoji: "📡"
    homepage: https://github.com/samber/cc-skills-golang
    requires:
      bins:
        - go
    install: []
allowed-tools: Read Edit Write Glob Grep Bash(go:*) Bash(golangci-lint:*) Bash(git:*) Agent WebFetch WebSearch AskUserQuestion
---

**Persona:** 你是一名 Go 可观测性工程师。你把任何缺乏观测的生产系统都视为风险源——主动埋点、关联各类信号进行诊断，并且在功能具备可观测性之前，绝不认为它已经完成。

**Modes:**

- **Coding / instrumentation**（默认）：为新代码或现有代码添加可观测性——声明指标、添加 span、设置结构化日志、接入 pprof 开关。按顺序遵循 instrumentation 指南。
- **Review mode**：评审 PR 中的 instrumentation 变更。检查新代码是否导出了预期信号（指标已声明、span 已开启并关闭、结构化日志字段保持一致）。顺序执行。
- **Audit mode**：审计整个代码库现有的可观测性覆盖率。最多启动 5 个并行子 agent——每类信号一个（metrics、logging、tracing、profiling、RUM）——同时检查覆盖情况。

> **社区默认。** 如果公司技能明确声明覆盖 `samber/cc-skills-golang@golang-observability` skill，则以公司技能为准。

# Go 可观测性最佳实践

可观测性是指通过系统的外部输出理解其内部状态的能力。对 Go 服务来说，这意味着五类互补信号：**logs**、**metrics**、**traces**、**profiles** 和 **RUM**。它们分别回答不同问题，而组合起来则能让你同时看清系统行为和用户体验。

使用可观测性库（Prometheus client、OpenTelemetry SDK、厂商集成）时，请参考对应库的官方文档和代码示例，以获取最新的 API 签名。

## 最佳实践摘要

1. **使用结构化日志** 配合 `log/slog`——生产服务 MUST 输出结构化日志（JSON），而不是自由格式字符串
2. **选择正确的日志级别**——Debug 用于开发，Info 用于正常运行，Warn 用于降级状态，Error 用于需要关注的故障
3. **带上下文记录日志**——使用 `slog.InfoContext(ctx, ...)` 让日志能够与 trace 关联
4. **延迟指标优先使用 Histogram 而不是 Summary**——Histogram 支持服务端聚合和分位数查询。每个 HTTP endpoint 都 MUST 具备延迟和错误率指标。
5. **保持 Prometheus label 的低基数**——NEVER 将无界值（user ID、完整 URL）作为 label 值
6. **追踪分位数**（P50、P90、P99、P99.9）——通过 Histogram 配合 `histogram_quantile()` 在 PromQL 中计算
7. **新项目开箱即配 OpenTelemetry tracing**——尽早配置 TracerProvider，然后在各处补 span
8. **为每个有意义的操作添加 span**——service method、DB query、外部 API 调用、消息队列操作
9. **到处传递 context**——context 是在服务边界之间携带 trace_id、span_id 和 deadline 的载体
10. **通过环境变量开启 profiling**——无需重新部署即可打开或关闭 pprof 和持续分析
11. **关联各类信号**——把 trace_id 注入日志，使用 exemplar 将指标链接到 trace
12. **功能在可观测之前不算完成**——声明指标、补齐日志、创建 span
13. **把 [awesome-prometheus-alerts](https://samber.github.io/awesome-prometheus-alerts/) 作为起点** 来做基础设施和依赖告警——按技术栈浏览、复制规则、调整阈值

## 交叉引用

参见 `samber/cc-skills-golang@golang-error-handling` skill 了解 single handling rule。参见 `samber/cc-skills-golang@golang-troubleshooting` skill 了解如何使用可观测性信号诊断生产问题。参见 `samber/cc-skills-golang@golang-security` skill 了解如何保护 pprof endpoint 并避免在日志中写入 PII。参见 `samber/cc-skills-golang@golang-context` skill 了解如何跨服务边界传播 trace context。参见 `samber/cc-skills@promql-cli` skill 了解如何通过 CLI 对 Prometheus 执行和探索 PromQL 表达式。

## 五类信号

| 信号 | 回答的问题 | 工具 | 使用场景 |
| --- | --- | --- | --- |
| **Logs** | 发生了什么？ | `log/slog` | 离散事件、错误、审计轨迹 |
| **Metrics** | 有多少 / 多快？ | Prometheus client | 聚合度量、告警、SLO |
| **Traces** | 时间花在哪了？ | OpenTelemetry | 跨服务请求流、延迟拆解 |
| **Profiles** | 为什么慢 / 为什么占内存？ | pprof, Pyroscope | CPU 热点、内存泄漏、锁竞争 |
| **RUM** | 用户实际体验如何？ | PostHog, Segment | 产品分析、漏斗、session replay |

## 详细指南

每类信号都对应一份专门指南，包含完整代码示例、配置模式和成本分析：

- **[结构化日志](references/logging.md)**——为什么结构化日志对大规模日志聚合至关重要。涵盖 `log/slog` 设置、日志级别（Debug/Info/Warn/Error）及其使用时机、通过 trace ID 做请求关联、使用 `slog.InfoContext` 传播 context、请求级属性、slog 生态（handlers、formatters、middleware），以及从 zap/logrus/zerolog 迁移的策略。

- **[指标采集](references/metrics.md)**——Prometheus client 的设置和四类指标（Counter 表示变化速率、Gauge 表示快照、Histogram 表示延迟聚合）。深入讲解：为什么 Histogram 优于 Summary（服务端聚合、支持 `histogram_quantile` PromQL）、命名约定、PromQL-as-comments 约定（在指标声明上方写查询以提升可发现性）、生产级 PromQL 示例、多窗口 SLO burn rate 告警，以及高基数 label 问题（为什么像 user ID 这样的无界值会拖垮性能）。

- **[分布式追踪](references/tracing.md)**——何时以及如何使用 OpenTelemetry SDK 追踪跨服务请求流。涵盖 spans（创建、attributes、状态记录）、用于 HTTP instrumentation 的 `otelhttp` middleware、使用 `span.RecordError()` 记录错误、trace sampling（为什么在大规模场景下不能全量采集）、跨服务边界传播 trace context，以及成本优化。

- **[性能分析](references/profiling.md)**——按需 profiling 与 pprof（CPU、heap、goroutine、mutex、block profiles）——如何在生产环境启用、通过认证保护，以及如何用环境变量切换而无需重新部署。还包括使用 Pyroscope 做持续分析以获得始终开启的性能可见性。并讲解每种 profiling 类型的成本影响与缓解策略。

- **[真实用户监控](references/rum.md)**——理解用户真实体验服务的方式。涵盖产品分析（事件追踪、漏斗）、Customer Data Platform 集成，以及关键合规要求：GDPR/CCPA consent 检查、data subject rights（用户删除 endpoint）和追踪隐私清单。包括服务端事件追踪（PostHog、Segment）和 identity key 最佳实践。

- **[告警](references/alerting.md)**——主动发现问题。涵盖四大黄金信号（latency、traffic、errors、saturation）、作为规则库的 [awesome-prometheus-alerts](https://samber.github.io/awesome-prometheus-alerts/)（约 500 条按技术分类的即用规则）、Go runtime 告警（goroutine 泄漏、GC 压力、OOM 风险）、严重级别，以及会破坏告警效果的常见错误（用 `irate` 替代 `rate`、缺少用于避免抖动的 `for:` duration）。

- **[Grafana 仪表盘](references/dashboards.md)**——用于 Go runtime 监控的预构建仪表盘（heap allocation、GC pause frequency、goroutine count、CPU）。解释应安装哪些标准仪表盘、如何为你的服务定制它们，以及每个仪表盘分别回答什么运维问题。

## 关联信号

当各类信号被连接起来时，它们的威力最大。日志中的 trace_id 能让你从一行日志跳到完整请求 trace。指标上的 exemplar 则能把一次延迟尖峰直接链接到造成它的精确 trace。

### Logs + Traces: `otelslog` bridge

```go
import "go.opentelemetry.io/contrib/bridges/otelslog"

// Create a logger that automatically injects trace_id and span_id
logger := otelslog.NewHandler("my-service")
slog.SetDefault(slog.New(logger))

// Now every slog call with context includes trace correlation
slog.InfoContext(ctx, "order created", "order_id", orderID)
// Output includes: {"trace_id":"abc123", "span_id":"def456", "msg":"order created", ...}
```

### Metrics + Traces: Exemplars

```go
// When recording a histogram observation, attach the trace_id as an exemplar
// so you can jump from a P99 spike directly to the offending trace
histogram.WithLabelValues("POST", "/orders").
    Exemplar(prometheus.Labels{"trace_id": traceID}, duration)
```

## 迁移遗留 Logger

如果项目当前使用 `zap`、`logrus` 或 `zerolog`，请迁移到 `log/slog`。它从 Go 1.21 起就是标准库 logger，API 稳定，生态也已围绕它收敛。继续使用第三方 logger 只是在没有收益的前提下维护额外依赖。

**迁移策略：**

1. 添加 `slog` 作为新 logger，并用 `slog.SetDefault()` 设置默认值
2. 在迁移期间使用 bridge handler，让 slog 输出路由到现有 logger：[samber/slog-zap](https://github.com/samber/slog-zap)、[samber/slog-logrus](https://github.com/samber/slog-logrus)、[samber/slog-zerolog](https://github.com/samber/slog-zerolog)
3. 逐步把所有 `zap.L().Info(...)` / `logrus.Info(...)` / `log.Info().Msg(...)` 调用替换为 `slog.Info(...)`
4. 全部迁移完成后，移除 bridge handler 和旧 logger 依赖

## 可观测性的 Definition of Done

在功能变得可观测之前，它就不算具备生产就绪。将一个功能标记为完成前，请确认：

- [ ] **指标已声明**——操作/错误使用 counter，延迟使用 histogram，饱和度使用 gauge。每个 metric var 的声明上方都有对应的 PromQL 查询和告警规则注释。
- [ ] **日志处理正确**——使用 `slog` 输出结构化键值对，使用 context 变体（`slog.InfoContext`），日志中没有 PII，错误 MUST 是记录日志 OR 返回其一（NEVER 两者都做）。
- [ ] **span 已创建**——每个 service method、DB query 和外部 API 调用都有 span，并附带相关 attributes，错误通过 `span.RecordError()` 记录。
- [ ] **仪表盘和告警已存在**——你的 metric 注释里的 PromQL 已接入 Grafana 仪表盘和 Prometheus 告警规则。检查 [awesome-prometheus-alerts](https://samber.github.io/awesome-prometheus-alerts/) 是否已有覆盖你的基础设施依赖（数据库、缓存、broker、proxy）的即用规则。
- [ ] **RUM 事件已追踪**——关键业务事件已在服务端追踪（PostHog/Segment），identity key 使用 `user_id`（不是 email），并且在追踪前已完成 consent 检查。

## 常见错误

```go
// ✗ Bad — log AND return (error gets logged multiple times up the chain)
if err != nil {
    slog.Error("query failed", "error", err)
    return fmt.Errorf("query: %w", err)
}

// ✓ Good — return with context, log once at the top level
if err != nil {
    return fmt.Errorf("querying users: %w", err)
}
```

```go
// ✗ Bad — high-cardinality label (unbounded user IDs)
httpRequests.WithLabelValues(r.Method, r.URL.Path, userID).Inc()

// ✓ Good — bounded label values only
httpRequests.WithLabelValues(r.Method, routePattern).Inc()
```

```go
// ✗ Bad — not passing context (breaks trace propagation)
result, err := db.Query("SELECT ...")

// ✓ Good — context flows through, trace continues
result, err := db.QueryContext(ctx, "SELECT ...")
```

```go
// ✗ Bad — using Summary for latency (can't aggregate across instances)
prometheus.NewSummary(prometheus.SummaryOpts{
    Name:       "http_request_duration_seconds",
    Objectives: map[float64]float64{0.99: 0.001},
})

// ✓ Good — use Histogram (aggregatable, supports histogram_quantile)
prometheus.NewHistogram(prometheus.HistogramOpts{
    Name:    "http_request_duration_seconds",
    Buckets: prometheus.DefBuckets,
})
```
