# 调查会话设置

用于**临时深入性能调查**的工具和技术——不是日常监控。这些是你在调试特定问题时启用数小时或数天的东西，然后禁用。

## 设置会话

在深入剖析之前，设置环境以收集高分辨率数据：

1. **减少 Prometheus 抓取间隔** 在目标实例上设置为 <=10s（通常为 15-30s）。在短调查窗口内更多的数据点揭示 30s 间隔错过的模式。调查后恢复。

2. **通过环境变量启用 pprof**——无需重新编译：

   ```bash
   kubectl set env deployment/my-service PPROF_ENABLED=true
   kubectl rollout restart deployment/my-service
   ```

3. **仅在目标实例上启用持续剖析**——不是整个集群。在单个实例上使用 Pyroscope/Parca 是可管理的；在 50 个副本上会压垮后端。

   ```bash
   kubectl set env deployment/my-service PYROSCOPE_ENABLED=true
   kubectl rollout restart deployment/my-service
   ```

4. **如有需要，通过环境变量启用调试日志**——但仅在目标实例上。调试日志对吞吐量有显著影响：

   ```bash
   kubectl set env deployment/my-service LOG_LEVEL=debug
   kubectl rollout restart deployment/my-service
   ```

**关键原则：** 所有高成本的调试功能（pprof HTTP、持续剖析、调试日志级别、trace 收集）都应该通过环境变量配置。这允许即时切换，无需重新编译。从第一天起就设计你的应用程序以支持这一点。

## Prometheus Go 运行时收集器

`prometheus/client_golang` 库自动注册暴露 Go 运行时指标收集器。这些在调查会话中非常宝贵——它们提供内存、GC、goroutine 和 CPU 的时间序列视图，补充单点剖析。

使用 `prometheus/client_golang` 时，请参阅该库的官方文档以验证收集器设置和可用选项。

### 关键序列

→ 参阅 [prometheus-go-metrics.md](./prometheus-go-metrics.md) 获取所有 Go 运行时指标的**详尽参考**（已从官方来源验证）。**注意：** runtime/metrics 列表随 Go 版本变化——在运行时使用 `metrics.All()` 获取你的特定 Go 版本。

**性能说明：** `go_memstats_*` 指标在内部调用 `runtime.ReadMemStats()`，这会触发短暂的 stop-the-world 暂停。在 Go 1.17+ 中，runtime/metrics 收集器（`collectors.NewGoCollector()`）改用 `runtime/metrics`，开销更低。在高吞吐服务中优先使用现代收集器：

```go
import "github.com/prometheus/client_golang/prometheus/collectors"

// 使用基于 runtime/metrics 的收集器（更低开销）
reg := prometheus.NewRegistry()
reg.MustRegister(collectors.NewGoCollector(
    collectors.WithGoCollections(collectors.GoRuntimeMetricsCollection),
))
reg.MustRegister(collectors.NewProcessCollector(collectors.ProcessCollectorOpts{}))
```

## PromQL 深入查询

在调查会话中使用减少的抓取间隔。每个查询包括要查找的内容以及结果的含义。

### GC 压力

| PromQL | 关注点 |
| --- | --- |
| `rate(go_gc_duration_seconds_count[5m])` | GC 周期/秒。持续 >2/s = 过量分配率。减少每次请求的分配。 |
| `rate(go_gc_duration_seconds_sum[5m]) / rate(go_gc_duration_seconds_count[5m])` | 平均 GC 暂停。趋势上升 = 堆增长或太多指针需要扫描。 |
| `go_gc_duration_seconds{quantile="1"}` | 最坏情况 GC 暂停。此处尖峰导致尾部延迟（P99）。 |

### 内存泄漏检测

| PromQL | 关注点 |
| --- | --- |
| `go_memstats_alloc_bytes` | 在恒定负载下应大致稳定。持续增长 = 内存泄漏。 |
| `rate(go_memstats_alloc_bytes_total[5m])` | 分配率（字节/秒）。比较部署前后——显著增加 = 新的分配模式。 |
| `process_resident_memory_bytes - go_memstats_sys_bytes` | 差值 = 非 Go 内存（cgo、mmap）。差值增长 = 非 Go 泄漏。 |

### Goroutine 泄漏检测

| PromQL | 关注点 |
| --- | --- |
| `go_goroutines` | 应与负载相关。独立于流量增长 = 泄漏。 |
| `delta(go_goroutines[1h])` | 1 小时内 goroutine 净变化。负载未增加但为正 = 泄漏。 |

### CPU 饱和

| PromQL | 关注点 |
| --- | --- |
| `rate(process_cpu_seconds_total[5m])` | 消耗的 CPU 核心数。与 GOMAXPROCS 比较。 |
| `rate(process_cpu_seconds_total[5m]) / <GOMAXPROCS>` | CPU 利用率比率。持续 >0.8 = CPU 饱和。 |

### 部署后回归检测

| PromQL | 关注点 |
| --- | --- |
| `rate(go_memstats_alloc_bytes_total[5m])` | 比较部署窗口前后。显著增加 = 引入了新的分配模式。 |
| `histogram_quantile(0.99, rate(http_request_duration_seconds_bucket[5m]))` | 部署后 P99 延迟增加 = 性能回归。需要应用级直方图。 |

### 示例告警规则

```yaml
# GC 占用过多时间
- alert: HighGCPauseTime
  expr: rate(go_gc_duration_seconds_sum[5m]) / rate(go_gc_duration_seconds_count[5m]) > 0.01
  for: 10m
  annotations:
    summary: "Average GC pause >10ms — reduce allocations or tune GOGC"

# Goroutine 泄漏
- alert: GoroutineLeak
  expr: go_goroutines > 10000
  for: 5m
  annotations:
    summary: "Goroutine count >10K — check for leaked goroutines"

# 内存接近容器限制
- alert: MemoryNearLimit
  expr: predict_linear(process_resident_memory_bytes[1h], 3600) > <container_limit_bytes>
  for: 15m
  annotations:
    summary: "RSS projected to exceed container limit within 1h"
```

根据应用程序调整阈值——数据管道的基线与 API 服务器不同。

## 主机级关联

仅 Go 运行时指标无法展示完整画面。主机级指标揭示问题是在你的应用程序中还是在基础设施中。

- **`node_exporter`**——主机 CPU、内存、磁盘 I/O、网络。与 Go 应用指标关联：高 `node_cpu_seconds_total` 但低 `process_cpu_seconds_total` = 嘈杂邻居，不是你的应用问题。
- **`process-exporter`**——Linux 上的每进程指标。当多个 Go 服务共享主机时有用。

## 成本警告

**剖析和 trace 收集成本很高。** 保持短期和本地化：

- **pprof CPU 剖析**——在捕获窗口期间 CPU 密集。不要在生产环境中连续运行 30s 剖析。间隔开。
- **Pyroscope 持续剖析**——每个实例约 2-5% CPU 开销，**始终开启**。在大规模（数百个实例）时，这会增加计算成本和后端存储。在实例子集上启用或通过环境变量按需启用。→ 参阅 `samber/cc-skills-golang@golang-observability` 技能了解 Pyroscope 设置。
- **执行 trace**——快速生成大文件（MB/s）。最多捕获 5-10 秒。更长的 trace 难以处理且分析缓慢。
- **调试日志级别**——由于分配和 I/O 开销，对吞吐量有显著影响。切勿永久开启。
- **所有高成本功能**都应该通过环境变量可切换，实现即时开/关，无需重新编译。从第一天起就为此设计。
