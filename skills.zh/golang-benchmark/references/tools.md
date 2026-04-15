# 诊断工具快速参考

在应用任何优化之前，使用这些工具验证性能下降的根本原因。不要使用自动修复标志（例如 `--fix`）——让编码代理解释结果并手动应用更改，附带解释性注释。

有关每个工具的详细用法，请参阅专用参考文件：

- [pprof 参考](./pprof.md)——剖析（CPU、堆、goroutine、mutex、block）
- [benchstat 参考](./benchstat.md)——统计基准测试比较
- [Trace 参考](./trace.md)——执行追踪器
- [编译器分析](./compiler-analysis.md)——逃逸分析、内联、SSA、汇编

## GC 和运行时诊断

通过环境变量配置——无需重新编译。

| 命令 | 用途 |
| --- | --- |
| `GODEBUG=gctrace=1 ./app` | GC 频率、暂停时间、堆大小、CPU%——每个 GC 周期一行 |
| `GODEBUG=gcpacertrace=1 ./app` | GC 何时触发的原因——pacer 决策（触发比率、堆目标） |
| `GODEBUG=schedtrace=1000 ./app` | 负载均衡、goroutine 在 P 之间的分布——每 1000ms 打印一次 |
| `GODEBUG=schedtrace=1000,scheddetail=1 ./app` | 在 schedtrace 之上的每 goroutine 状态详情 |
| `GODEBUG=allocfreetrace=1 ./app` | 单个分配位置（非常详细——仅用于测试） |
| `GODEBUG=madvdontneed=1 ./app` | 强制内存返回给操作系统——用于容器 RSS 监控（Go 1.16+ 中的默认值） |
| `GODEBUG=gccheckmark=1 ./app` | GC 正确性调试（罕见——仅在怀疑 GC bug 时） |
| `GOTRACEBACK=all ./app` | panic 时完整的 goroutine 转储——所有 goroutine，不仅是崩溃的那个 |

→ 参阅 `samber/cc-skills-golang@golang-troubleshooting` 技能了解详细的 GODEBUG 用法和解读。

### 编程 API

- **`runtime.ReadMemStats`**——堆大小、NumGC、暂停持续时间（PauseNs 循环缓冲区）、TotalAlloc（累计）。用于仪表盘、堆增长告警。
- **`debug.ReadGCStats`**——GC 特定统计：暂停分位数、暂停时间线、总暂停持续时间。比 ReadMemStats 更聚焦。
- **`runtime/metrics`（Go 1.16+）**——稳定的 API，安全的并发读取，比 ReadMemStats 更低开销。键：`/gc/cycles/total:gc-cycles`、`/gc/heap/allocs:bytes`、`/gc/pauses:seconds`、`/sched/latencies:seconds`、`/memory/classes/heap/released:bytes`。
- **`debug.FreeOSMemory()`**——强制 GC + 将内存返回给操作系统。仅在大临时分配后一次性使用（不用于常规使用——让运行时管理）。
- **`expvar`**——`/debug/vars` 处的 stdlib 指标，格式为 JSON。`import _ "expvar"` 自动注册。轻量级，无依赖。与 Netdata、Telegraf 或自定义仪表盘集成。

## 静态分析

| 命令 | 用途 |
| --- | --- |
| `fieldalignment ./...` | 检测结构体字段排序不佳（填充浪费）。不要使用 `-fix` 标志——让编码代理手动应用更改并附带解释性注释。 |
| `unsafe.Sizeof` / `Alignof` / `Offsetof` | 在编译时检查结构体内存布局——比较重排序前后的差异以量化节省。 |
| `go vet ./...` | 可疑结构：printf 格式不匹配、不可达代码、未使用的结果、可疑的移位操作。 |
| `staticcheck ./...` | 高级 linter：性能陷阱（SA9003：空分支，SA4006：未使用的值，SA1019：已弃用的 API）。 |
| `go test -race ./...` | 运行时数据竞争检测——也用于确认伪共享。 |

## 第三方剖析

| 工具 | 添加什么 | 何时使用 |
| --- | --- | --- |
| **fgprof**（`github.com/felixge/fgprof`） | 完整 goroutine 分析器——在单个剖析中捕获 on-CPU 和 off-CPU（I/O 等待）时间。标准 pprof CPU 剖析仅显示 on-CPU 时间。 | pprof CPU 剖面显示低 CPU% 但延迟高时。 |
| **Pyroscope / Parca** | 持续剖析平台——跨时间聚合 pprof 剖析、跨部署比较、检测回归。 | 生产性能监控、历史趋势分析。→ 参阅 `samber/cc-skills-golang@golang-observability` 技能了解设置。 |
| **Linux perf**（`perf record -g ./app && perf report`） | 硬件性能计数器：缓存未命中、分支预测错误、TLB 未命中。需要 `perf_data_converter` 转为 pprof 格式。 | 当 pprof 不够细粒度时的 CPU 微架构级别分析。 |
