# 用于性能的生产可观测性

第三方监控工具是对本地 profiling（pprof、基准测试）的补充，能在生产环境中提供持续监控、历史趋势分析和回归检测。

## Go 的 Prometheus 指标

**设置：** `github.com/prometheus/client_golang` — 通过 `promhttp.Handler()` 暴露 `/metrics` 端点。默认收集器会自动导出 Go 运行时指标（`go_goroutines`、`go_memstats_*`、`go_gc_duration_seconds`、`process_cpu_seconds_total` 等）。

→ 参见 `samber/cc-skills-golang@golang-benchmark` 技能（investigation-session.md）获取完整的运行时指标表、调查会话设置（抓取间隔调优、环境变量开关）以及 profiling 工具的成本警告。

### 用于性能诊断的 PromQL 查询

#### GC 压力

| PromQL | 关注点 |
| --- | --- |
| `rate(go_gc_duration_seconds_count[5m])` | GC 周期/秒 — 持续 >2/s 表明分配率过高 |
| `rate(go_gc_duration_seconds_sum[5m]) / rate(go_gc_duration_seconds_count[5m])` | 平均 GC 暂停时间 — 趋势上升意味着堆在增长或指针过多 |
| `go_gc_duration_seconds{quantile="1"}` | 最坏情况 GC 暂停 — 此处尖峰会导致尾部延迟 |

#### 内存泄漏

| PromQL | 关注点 |
| --- | --- |
| `go_memstats_alloc_bytes` | 在恒定负载下应大致稳定；持续增加 = 内存泄漏 |
| `rate(go_memstats_alloc_bytes_total[5m])` | 分配率（字节/秒）— 驱动 GC 频率；部署前后对比以检测回归 |
| `process_resident_memory_bytes - go_memstats_sys_bytes` | 差值 = 非 Go 内存（cgo、mmap）；差值增长 = 非 Go 泄漏 |

#### Goroutine 泄漏

| PromQL | 关注点 |
| --- | --- |
| `go_goroutines` | 应与负载相关；与流量无关的独立增长 = 泄漏 |
| `delta(go_goroutines[1h])` | 1 小时内 goroutine 净变化；负载未增加但为正数 = 泄漏 |

#### CPU 饱和

| PromQL | 关注点 |
| --- | --- |
| `rate(process_cpu_seconds_total[5m])` | 消耗的 CPU 核心数；与 GOMAXPROCS 对比以检测饱和 |
| `rate(process_cpu_seconds_total[5m]) / <GOMAXPROCS>` | CPU 利用率；持续 >0.8 = CPU 饱和 |

#### 回归检测（部署后）

| PromQL | 关注点 |
| --- | --- |
| `rate(go_memstats_alloc_bytes_total[5m])` | 部署前后对比；显著增加 = 引入了新的分配模式 |
| `histogram_quantile(0.99, rate(http_request_duration_seconds_bucket[5m]))` | 部署后 p99 延迟增加 = 回归（需要应用级直方图） |

### 告警规则（示例）

[告警规则示例](assets/prometheus-alerts.yml) — 根据你的应用程序调整阈值；高吞吐数据管道的基准值与轻量级 API 服务器不同。

→ 参见 `samber/cc-skills@promql-cli` 技能，可通过 CLI 交互式地针对你的 Prometheus 实例测试这些 PromQL 表达式。

### Grafana 仪表盘

→ 参见 `samber/cc-skills-golang@golang-observability` 技能，获取推荐的社区 Grafana 仪表盘，可开箱即用地可视化 Go 运行时指标。

## 持续 Profiling

持续 profiling 在生产环境中收集低开销样本并存储以供历史对比。用它来检测部署间的回归、随时间对比火焰图，以及为 PGO 提供数据（参见 [运行时调优](./runtime.md#profile-guided-optimization-pgo)）。

| 工具 | 模式 | 开销 | 适用场景 |
| --- | --- | --- | --- |
| **Grafana Pyroscope** | push SDK 或 pull（通过 Alloy） | ~2-5% | Grafana 生态系统、历史火焰图对比 |
| **Parca**（Polar Signals） | 基于 eBPF 的 pull | <1% | 基础设施级 profiling、无需代码变更 |
| **Datadog Continuous Profiler** | push（agent） | ~1-2% | 已有 Datadog 用户 |
| **Google Cloud Profiler** | push（agent） | ~1-2% | 托管在 GCP 上的 Go 服务 |

### Pyroscope push 模式

```go
import "github.com/grafana/pyroscope-go"

pyroscope.Start(pyroscope.Config{
    ApplicationName: "myapp",
    ServerAddress:   "http://pyroscope:4040",
    ProfileTypes: []pyroscope.ProfileType{
        pyroscope.ProfileCPU,
        pyroscope.ProfileAllocObjects,
        pyroscope.ProfileAllocSpace,
        pyroscope.ProfileInuseObjects,
        pyroscope.ProfileInuseSpace,
        pyroscope.ProfileGoroutines,
    },
})
```

### Pyroscope pull 模式（通过 Grafana Alloy）

无需代码变更 — Alloy 定期抓取 `/debug/pprof/*` 端点。配置 Alloy 以你的服务 pprof 端点为目标。

使用第三方 profiling 库时，请参阅该库的官方文档以获取最新的 API 签名。

## 实时可视化（开发环境）

| 工具 | 功能 |
| --- | --- |
| **statsviz**（`github.com/arl/statsviz`） | `/debug/statsviz` 上的实时浏览器仪表盘 — 堆、GC 暂停、goroutine、调度器。通过 `statsviz.Register(mux)` 注册。非常适合本地开发 |
| **expvar**（标准库 `expvar`） | `/debug/vars` 上的 JSON 指标 — 轻量、无依赖。可与 Netdata、Telegraf 或自定义仪表盘集成 |
