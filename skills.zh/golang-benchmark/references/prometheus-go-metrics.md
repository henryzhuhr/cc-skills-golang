# Prometheus Go 运行时指标参考

`prometheus/client_golang` 库**实际暴露为 Prometheus 指标**的 Go 运行时指标完整列表。

---

## 重要说明

**`runtime/metrics` 不是 Prometheus 指标。** 它们是 Go 运行时数据结构。

Prometheus Go 客户端库（`prometheus/client_golang`）**选择性地转换部分** `runtime/metrics` 为 Prometheus 格式。默认情况下，它仅暴露传统的 `go_memstats_*` 和 `go_gc_*` 指标以保持低基数。

**本文档仅列出 Prometheus 指标**（你实际从 `/metrics` 端点抓取的指标）。

---

## 快速参考

### 带标签的指标

| 指标                   | 标签      | 值                |
| ------------------------ | ---------- | --------------------- |
| `go_gc_duration_seconds` | `quantile` | 0, 0.25, 0.5, 0.75, 1 |
| `go_info`                | `version`  | 例如 "go1.21.3"      |

### 所有其他指标

所有其他指标**没有标签**。

---

## 默认 Go 指标（始终暴露）

这些由 `prometheus/client_golang` 默认暴露。

### 内存分配

| 指标 | 类型 | 描述 |
| --- | --- | --- |
| `go_memstats_alloc_bytes` | gauge | 当前在堆上分配的字节数 |
| `go_memstats_alloc_bytes_total` | counter | 累计分配的字节数 |
| `go_memstats_alloc_objects` | gauge | 当前分配的对象计数 |
| `go_memstats_sys_bytes` | gauge | 从操作系统请求的总字节数 |

### 堆状态

| 指标                            | 类型  | 描述                 |
| --------------------------------- | ----- | --------------------------- |
| `go_memstats_heap_alloc_bytes`    | gauge | 已分配的堆字节数        |
| `go_memstats_heap_idle_bytes`     | gauge | 空闲堆字节数             |
| `go_memstats_heap_inuse_bytes`    | gauge | 使用中的堆字节数           |
| `go_memstats_heap_objects`        | gauge | 堆对象计数       |
| `go_memstats_heap_released_bytes` | gauge | 释放回操作系统的堆字节数   |
| `go_memstats_heap_sys_bytes`      | gauge | 从操作系统保留的堆字节数 |

### 栈和元数据

| 指标                           | 类型  | 描述           |
| -------------------------------- | ----- | --------------------- |
| `go_memstats_stack_inuse_bytes`  | gauge | 使用中的栈字节数    |
| `go_memstats_stack_sys_bytes`    | gauge | 保留的栈字节数  |
| `go_memstats_mspan_inuse_bytes`  | gauge | 使用中的 Mspan 字节数    |
| `go_memstats_mspan_sys_bytes`    | gauge | 保留的 Mspan 字节数  |
| `go_memstats_mcache_inuse_bytes` | gauge | 使用中的 Mcache 字节数   |
| `go_memstats_mcache_sys_bytes`   | gauge | 保留的 Mcache 字节数 |
| `go_memstats_other_sys_bytes`    | gauge | 其他运行时字节数   |
| `go_memstats_gc_sys_bytes`       | gauge | GC 内部字节数     |

### 分配和释放计数器

| 指标                      | 类型    | 描述        |
| --------------------------- | ------- | ------------------ |
| `go_memstats_mallocs_total` | counter | malloc 调用总数 |
| `go_memstats_frees_total`   | counter | free 调用总数   |
| `go_memstats_lookups_total` | counter | 堆查找总数 |

### GC 暂停持续时间（带标签）

| 指标 | 类型 | 标签 | 描述 |
| --- | --- | --- | --- |
| `go_gc_duration_seconds` | summary | `quantile`（0, 0.25, 0.5, 0.75, 1） | 带分位数的 GC 暂停持续时间 |
| `go_gc_duration_seconds_count` | counter | — | GC 暂停计数 |
| `go_gc_duration_seconds_sum` | counter | — | GC 暂停总时间 |

### GC 周期

| 指标 | 类型 | 描述 |
| --- | --- | --- |
| `go_gc_cycles_automatic_gc_cycles_total` | counter | 自动 GC 周期（堆增长） |
| `go_gc_cycles_forced_gc_cycles_total` | counter | 强制 GC 周期（runtime.GC()） |

### 运行时状态

| 指标                  | 类型    | 描述                |
| ----------------------- | ------- | -------------------------- |
| `go_goroutines`         | gauge   | 当前 goroutine 计数    |
| `go_threads`            | gauge   | 当前 OS 线程计数    |
| `go_threadcreate_total` | counter | 曾经创建的线程总数 |

### 版本信息（带标签）

| 指标    | 类型  | 标签    | 描述       |
| --------- | ----- | --------- | ----------------- |
| `go_info` | gauge | `version` | Go 版本字符串 |

---

## 可选 Go 指标（主动选择，Go 1.17+）

启用方式：

```go
prometheus.NewRegistry().MustRegister(
    collectors.NewGoCollector(
        collectors.WithGoCollectorRuntimeMetrics(
            collectors.GoRuntimeMetricsAll,
        ),
    ),
)
```

### 额外内存指标

| 指标 | 类型 | 描述 |
| --- | --- | --- |
| `go_gc_gogc_percent` | gauge | GOGC 环境变量值 |
| `go_gc_gomemlimit_bytes` | gauge | GOMEMLIMIT 环境变量值 |
| `go_gc_heap_allocs_bytes_total` | counter | 累计堆分配（字节） |
| `go_gc_heap_allocs_objects_total` | counter | 累计堆分配（计数） |
| `go_gc_heap_frees_bytes_total` | counter | 累计堆释放（字节） |
| `go_gc_heap_frees_objects_total` | counter | 累计堆释放（计数） |
| `go_gc_heap_goal_bytes` | gauge | 下次 GC 的堆大小目标 |
| `go_gc_heap_live_bytes` | gauge | 存活堆字节数 |
| `go_gc_heap_live_objects` | gauge | 存活堆对象计数 |
| `go_gc_heap_objects_total` | gauge | 堆对象总数 |
| `go_gc_heap_trimmed_bytes` | gauge | 被修剪和释放的字节数 |

### GC 暂停分布

| 指标                       | 类型         | 描述        |
| ---------------------------- | ------------ | ------------------ |
| `go_gc_pauses_seconds_total` | distribution | GC 暂停持续时间 |

### CPU 类别

| 指标 | 类型 | 描述 |
| --- | --- | --- |
| `go_cpu_classes_gc_mark_assist_seconds` | counter | GC 标记辅助 CPU 时间 |
| `go_cpu_classes_gc_mark_dedicated_seconds` | counter | GC 专用工作线程 CPU 时间 |
| `go_cpu_classes_gc_mark_fractional_seconds` | counter | GC 分数工作线程 CPU 时间 |
| `go_cpu_classes_gc_mark_idle_seconds` | counter | GC 空闲工作线程 CPU 时间 |
| `go_cpu_classes_gc_pause_seconds` | counter | GC 暂停 CPU 时间 |
| `go_cpu_classes_gc_total_seconds` | counter | GC 总 CPU 时间 |
| `go_cpu_classes_idle_seconds` | counter | 空闲 CPU 时间 |
| `go_cpu_classes_other_seconds` | counter | 其他 CPU 时间 |
| `go_cpu_classes_user_seconds` | counter | 用户态 CPU 时间 |

### 内存类别

| 指标 | 类型 | 描述 |
| --- | --- | --- |
| `go_memory_classes_heap_free_bytes` | gauge | 空闲堆内存 |
| `go_memory_classes_heap_objects_bytes` | gauge | 已分配的堆对象 |
| `go_memory_classes_heap_released_bytes` | gauge | 堆已释放内存 |
| `go_memory_classes_heap_stacks_bytes` | gauge | 栈内存 |
| `go_memory_classes_heap_unused_bytes` | gauge | 未使用的堆 |
| `go_memory_classes_metadata_mcache_free_bytes` | gauge | 空闲 mcache 内存 |
| `go_memory_classes_metadata_mcache_inuse_bytes` | gauge | 使用中的 mcache 内存 |
| `go_memory_classes_metadata_mspan_free_bytes` | gauge | 空闲 mspan 内存 |
| `go_memory_classes_metadata_mspan_inuse_bytes` | gauge | 使用中的 mspan 内存 |
| `go_memory_classes_other_bytes` | gauge | 其他内存 |
| `go_memory_classes_total_bytes` | gauge | 总内存 |

### 调度器指标

| 指标                         | 类型         | 描述                  |
| ------------------------------ | ------------ | ---------------------------- |
| `go_sched_goroutines_running`  | gauge        | 运行中的 goroutine           |
| `go_sched_goroutines_runnable` | gauge        | 等待中的可运行 goroutine  |
| `go_sched_latencies_seconds`   | distribution | goroutine 调度延迟 |

### 运行时堆指标

| 指标                             | 类型  | 描述          |
| ---------------------------------- | ----- | -------------------- |
| `go_runtime_max_stack_inuse_bytes` | gauge | 最大使用中的栈 |
| `go_runtime_mheap_alloc_bytes`     | gauge | 堆分配字节数     |
| `go_runtime_mheap_idle_bytes`      | gauge | 堆空闲字节数      |
| `go_runtime_mheap_inuse_bytes`     | gauge | 使用中的堆字节数    |
| `go_runtime_mheap_released_bytes`  | gauge | 堆已释放字节数  |
| `go_runtime_mheap_sys_bytes`       | gauge | 堆系统字节数    |
| `go_runtime_stack_inuse_bytes`     | gauge | 使用中的栈字节数   |

### CGO 指标

| 指标                       | 类型    | 描述              |
| ---------------------------- | ------- | ------------------------ |
| `go_cgo_go_to_c_calls_total` | counter | 从 Go 到 C 的调用总数 |

---

## 进程指标

由 Prometheus `process` 收集器暴露（非 Go 特定）：

### CPU 和内存

| 指标 | 类型 | 描述 |
| --- | --- | --- |
| `process_cpu_seconds_total` | counter | 总 CPU 时间（用户态 + 内核态） |
| `process_resident_memory_bytes` | gauge | RSS（使用的物理内存） |
| `process_virtual_memory_bytes` | gauge | 分配的虚拟内存 |
| `process_virtual_memory_max_bytes` | gauge | 最大允许的虚拟内存 |

### 文件描述符

| 指标             | 类型  | 描述                      |
| ------------------ | ----- | -------------------------------- |
| `process_open_fds` | gauge | 打开的文件描述符            |
| `process_max_fds`  | gauge | 允许的最大文件描述符 |

### 进程信息

| 指标                       | 类型  | 描述                         |
| ---------------------------- | ----- | ----------------------------------- |
| `process_start_time_seconds` | gauge | 进程启动时间（Unix 时间戳） |

### 页面错误

| 指标                            | 类型    | 描述       |
| --------------------------------- | ------- | ----------------- |
| `process_page_faults_total`       | counter | 页面错误总数 |
| `process_page_faults_minor_total` | counter | 次要页面错误 |
| `process_page_faults_major_total` | counter | 主要页面错误 |

---

## 常见 PromQL 查询

### 内存泄漏检测

```promql
# 当前堆分配（在恒定负载下应稳定）
go_memstats_alloc_bytes

# 存活堆字节数（可选指标）
go_gc_heap_live_bytes

# 堆增长率
rate(go_memstats_alloc_bytes_total[5m])
```

### GC 压力

```promql
# 最坏情况 GC 暂停（分位数 1 = 最大）
go_gc_duration_seconds{quantile="1"}

# 平均 GC 暂停
rate(go_gc_duration_seconds_sum[5m]) / rate(go_gc_duration_seconds_count[5m])

# GC 频率（周期/秒）
rate(go_gc_duration_seconds_count[5m])
```

### Goroutine 泄漏

```promql
# 当前 goroutine 计数
go_goroutines

# Goroutine 增长（泄漏指标）
delta(go_goroutines[1h])
```

### CPU 使用

```promql
# 消耗的总 CPU 时间
rate(process_cpu_seconds_total[5m])

# CPU 利用率比率（0-1）
rate(process_cpu_seconds_total[5m]) / <GOMAXPROCS>
```

### 文件描述符泄漏

```promql
# FD 增长
delta(process_open_fds[1h])

# FD 饱和比率
process_open_fds / process_max_fds
```

→ 参阅 `samber/cc-skills@promql-cli` 技能了解如何直接从 CLI 针对你的 Prometheus 实例执行这些查询。

## 参考

- [prometheus/client_golang collectors](https://github.com/prometheus/client_golang/tree/main/prometheus/collectors)
- [Go runtime/metrics package](https://pkg.go.dev/runtime/metrics)
