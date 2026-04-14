# 性能的生产可观测性

第三方监控工具补充本地性能分析（pprof、基准测试），提供生产环境的持续监控、历史趋势和回归检测。

## Go 的 Prometheus 指标

**设置：** `github.com/prometheus/client_golang`——通过 `promhttp.Handler()` 暴露 `/metrics` 端点。默认收集器自动导出 Go 运行时指标（`go_goroutines`、`go_memstats_*`、`go_gc_duration_seconds`、`process_cpu_seconds_total` 等）。

→ 参见 `samber/cc-skills-golang@golang-benchmark` 技能（investigation-session.md）了解完整的运行时指标表、调查会话设置（抓取间隔调优、环境变量切换）和性能分析工具的成本警告。

### 性能诊断的 PromQL 查询

#### GC 压力

| PromQL | 关注什么 |
| --- | --- |
| `rate(go_gc_duration_seconds_count[5m])` | GC 周期/秒——持续 >2/s 表明分配率过高 |
| `rate(go_gc_duration_seconds_sum[5m]) / rate(go_gc_duration_seconds_count[5m])` | 平均 GC 停顿——增长趋势意味着堆在增长或有太多指针 |
| `go_gc_duration_seconds{quantile="1"}` | 最坏情况 GC 停顿——这里的尖峰导致尾部延迟 |

#### 内存泄漏

| PromQL | 关注什么 |
| --- | --- |
| `go_memstats_alloc_bytes` | 在恒定负载下应大致稳定；持续增长 = 内存泄漏 |
| `rate(go_memstats_alloc_bytes_total[5m])` | 分配率（字节/秒）——驱动 GC 频率；部署前后比较以检测回归 |
| `process_resident_memory_bytes - go_memstats_sys_bytes` | 差距 = 非 Go 内存（cgo、mmap）；差距增长 = 非 Go 泄漏 |

#### Goroutine 泄漏

| PromQL | 关注什么 |
| --- | --- |
| `go_goroutines` | 应与负载相关；独立于流量增长 = 泄漏 |
| `delta(go_goroutines[1h])` | 1 小时内 goroutine 净变化；负载未增加但为正 = 泄漏 |

#### CPU 饱和

| PromQL | 关注什么 |
| --- | --- |
| `rate(process_cpu_seconds_total[5m])` | 消耗的 CPU 核心数；与 GOMAXPROCS 比较以检测饱和 |
| `rate(process_cpu_seconds_total[5m]) / <GOMAXPROCS>` | CPU 利用率比率；持续 >0.8 = CPU 饱和 |

#### 回归检测（部署后）

| PromQL | 关注什么 |
| --- | --- |
| `rate(go_memstats_alloc_bytes_total[5m])` | 部署前后比较；显著增加 = 引入新的分配模式 |
| `histogram_quantile(0.99, rate(http_request_duration_seconds_bucket[5m]))` | 部署后 p99 延迟增加 = 回归（需要应用级直方图） |

### 告警规则（示例）

[示例告警规则](assets/prometheus-alerts.yml)——根据你的应用调整阈值；高吞吐数据管道与轻量 API 服务器有不同的基线。

→ 参见 `samber/cc-skills@promql-cli` 技能了解如何从 CLI 交互地针对你的 Prometheus 实例测试这些 PromQL 表达式。

### Grafana 仪表板

→ 参见 `samber/cc-skills-golang@golang-observability` 技能了解推荐的社区 Grafana 仪表板，开箱即用地可视化 Go 运行时指标。

## 持续性能分析

持续性能分析在生产中收集低开销样本并存储以供历史比较。用于检测跨部署的回归、随时间比较火焰图，以及为 PGO 提供数据（见 [运行时调优](./runtime.md#profile-guided-optimization-pgo)）。

| 工具 | 模型 | 开销 | 最适合 |
| --- | --- | --- | --- |
| **Grafana Pyroscope** | 推送 SDK 或拉取（通过 Alloy） | ~2-5% | Grafana 生态系统，历史火焰图比较 |
| **Parca**（Polar Signals） | 基于 eBPF 的拉取 | <1% | 基础设施级分析，无需代码更改 |
| **Datadog Continuous Profiler** | 推送（agent） | ~1-2% | 现有 Datadog 用户 |
| **Google Cloud Profiler** | 推送（agent） | ~1-2% | GCP 托管的 Go 服务 |

### Pyroscope 推送模式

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

### Pyroscope 拉取模式（通过 Grafana Alloy）

无需代码更改——Alloy 定期抓取 `/debug/pprof/*` 端点。配置 Alloy 以你的服务 pprof 端点为目标。

使用第三方性能分析库时，请参考库的官方文档获取最新的 API 签名。

## 实时可视化（开发）

| 工具 | 功能 |
| --- | --- |
| **statsviz**（`github.com/arl/statsviz`） | `/debug/statsviz` 处的实时浏览器仪表板——堆、GC 停顿、goroutine、调度器。通过 `statsviz.Register(mux)` 注册。非常适合本地开发 |
| **expvar**（标准库 `expvar`） | `/debug/vars` 处的 JSON 指标——轻量，无依赖。可与 Netdata、Telegraf 或自定义仪表板集成 |
