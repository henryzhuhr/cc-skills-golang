# 运行时调优

运行时设置控制垃圾回收频率、内存限制、CPU 调度和编译器优化。在分析之后再进行调优——默认值对大多数工作负载已经经过了精心选择。

## 垃圾回收调优

**诊断：** 1- `GODEBUG=gctrace=1` — 打印每个 GC 周期的一行日志；关注高 GC 频率（每秒周期数）、高 CPU 占用（>5% 意味着 GC 正在争夺 CPU）或堆增长超出预期 2- `runtime.ReadMemStats` — 检查 `Alloc`、`TotalAlloc`、`NumGC`、`PauseNs`；比较 `Alloc` 与 `Sys` 以查看 GC 回收了多少内存 vs OS 分配了多少内存 3- `go tool trace` — 可视化 GC 的 STW（stop-the-world）暂停以及 GC assist 从应用 goroutine 抢占 CPU 的情况；关注长 STW 条或频繁的 assist 标记 4- `debug.ReadGCStats` — 获取暂停时间分位数（p50、p95、p99）；高 p99 暂停表明堆扫描过大或指针过多 5- `runtime/metrics` — 以编程方式访问 GC 统计信息用于仪表盘；监控 `/gc/cycles/total`、`/gc/heap/allocs`、`/gc/pauses` 6- `GODEBUG=gcpacertrace=1` — 追踪 GC pacer 的决策过程；有助于理解为什么 GC 比预期更早或更晚触发 7- Prometheus `rate(go_gc_duration_seconds_count[5m])` — 监控生产环境中的 GC 频率；持续 >2 次/秒表明分配率过高

### GOGC（默认值：100）

控制触发下一次 GC 周期的堆增长比例。`GOGC=100` 意味着当堆自上次回收后翻倍时运行 GC。更高的值减少 GC 频率但占用更多内存：

```bash
GOGC=50  ./myapp  # 延迟敏感型：更频繁、更短的 GC 暂停
GOGC=200 ./myapp  # 吞吐量导向型：GC 频率更低，占用更多内存
GOGC=off ./myapp  # 完全禁用 GC（仅用于测试！）
```

### GOMEMLIMIT（Go 1.19+）

软内存限制——运行时会自动提高 GC 频率以保持在此限制之下。对于容器化应用至关重要，因为超出容器限制会触发 OOM kill：

```bash
# 512MB 限制的容器：为非堆内存（goroutine 栈、OS 缓冲区）留出余量
GOMEMLIMIT=450MiB ./myapp

# 1GB 限制的容器
GOMEMLIMIT=900MiB ./myapp
```

GC pacer 根据 GOGC 和 GOMEMLIMIT 共同调整回收时机。当堆接近限制时，无论 GOGC 设置如何，GC 都会更积极地运行。

### 编程方式控制

```go
import "runtime/debug"

debug.SetGCPercent(200)                    // 等价于 GOGC=200
debug.SetMemoryLimit(450 * 1024 * 1024)   // 450 MiB 软限制
```

当需要根据观测到的工作负载进行动态调优，或无法设置环境变量时，使用编程方式控制。

### Ballast 模式（Go 1.19 之前）

在 GOMEMLIMIT 出现之前，团队会在启动时分配一个大型字节数组来 inflate 活跃堆大小，从而降低 GC 频率：

```go
var ballast [1 << 30]byte // 1 GB — 已过时的模式
```

**GOMEMLIMIT 严格更优**——它提供相同的好处（更少的 GC 周期），但不会浪费物理内存。请使用 GOMEMLIMIT。

## GC 分析与诊断

### GODEBUG=gctrace=1

将每个 GC 周期的一行日志打印到 stderr：

```bash
GODEBUG=gctrace=1 ./myapp 2>&1 | head -20
```

示例输出：

```
gc 5 @1.234s 2%: 0.012+12+0.9 ms clock, 0.25+8.9/20+18 ms cpu, 45->92->50 MB, 200 MB goal, 8 P
```

关键字段：

- `gc 5` — 第 5 次 GC 周期
- `@1.234s` — 自程序启动以来的时间
- `2%` — GC 消耗的总 CPU 时间比例
- `45->92->50 MB` — 回收前堆大小 → 回收期间峰值 → 回收后堆大小
- `200 MB goal` — 目标堆大小（基于 GOGC 和 GOMEMLIMIT）
- `8 P` — 处理器数量

关注点：GC 频率（过于频繁 = 分配过多）、暂停时间（偏高 = 堆过大或指针过多）、CPU 占比（偏高 = 调整 GOGC 或减少分配）。

### runtime.ReadMemStats

用于仪表盘和告警的编程式监控：

```go
var m runtime.MemStats
runtime.ReadMemStats(&m)

fmt.Printf("Alloc: %d MB\n", m.Alloc/1024/1024)       // 当前已分配
fmt.Printf("TotalAlloc: %d MB\n", m.TotalAlloc/1024/1024) // 累计分配
fmt.Printf("Sys: %d MB\n", m.Sys/1024/1024)            // 从 OS 申请
fmt.Printf("NumGC: %d\n", m.NumGC)                      // 已完成的回收次数
fmt.Printf("LastPause: %d ms\n", m.PauseNs[(m.NumGC+255)%256]/1_000_000)
```

### GC 调度节奏（pacing）

GC pacer 根据以下因素预测何时启动下一次回收：

1. **上次回收后的活跃堆大小**
2. **GOGC 百分比** — 允许堆增长多少
3. **GOMEMLIMIT** — 软上限（如果设置了）
4. **当前分配率** — 堆增长的速度

pacer 会提前启动回收，以确保在达到目标之前完成。高分配率会导致更早启动。

## 降低分配率

**诊断：** 1- `go tool pprof -alloc_objects` — 按分配次数对函数排序；排名靠前的分配器就是降低分配后对 GC 影响最大的地方 2- `GODEBUG=gctrace=1` — 在降低分配前后监控 GC 频率；随着分配率下降，期望每秒 GC 周期数减少 3- Prometheus `rate(go_memstats_alloc_bytes_total[5m])` — 追踪生产环境中的分配率趋势；部署前后对比以检测回归

减少分配比调整 GOGC 更有帮助——它解决的是根本原因，而不是管理症状：

- **优先使用值类型而非指针类型**——值保留在栈上（无 GC 开销），指针逃逸到堆上
- **使用 `sync.Pool` 池化频繁分配的对象**（参见 [memory.md](./memory.md)）
- **预分配切片和 map** — → 参见 `samber/cc-skills-golang@golang-data-structures` 技能
- **在热路径中避免 interface 装箱**——使用类型化参数或泛型

## 容器中的 GOMAXPROCS

**诊断：** 1- `go tool pprof`（CPU profile）— 关注高 `runtime.schedule` 或 `runtime.findRunnable` 开销；这表明 P 过多在争抢工作或 P 过少导致 goroutine 饥饿 2- `go tool trace` — 检查 goroutine 是否均匀分布在各个 P 上；分布不均表明 GOMAXPROCS 对容器配置不当 3- `GODEBUG=schedtrace=1000` — 每秒打印一次调度器状态；关注 `runqueue` 不平衡或有工作可用时 P 空闲的情况 4- `runtime.GOMAXPROCS(0)` — 查询当前值；如果返回的是宿主机 CPU 数量（如 64）而非容器限制（如 2），说明运行时调度过度 5- Prometheus `rate(process_cpu_seconds_total[5m])` — 监控生产环境消耗的 CPU 核心数；如果持续接近 GOMAXPROCS 值，说明应用 CPU 已饱和

**Go 1.25+** 自动检测并尊重容器 CPU 限制（cgroup v1 和 v2）。运行时根据以下因素设置 `GOMAXPROCS`：

- 机器上的逻辑 CPU 数量
- 进程 CPU 亲和性掩码
- cgroup CPU 配额限制（Linux 上）

在 64 核宿主机上运行、分配了 2 核 CPU 的容器中，Go 1.25+ 会将 `GOMAXPROCS` 正确地默认设置为 2——无需额外配置。

**对于 Go 1.24 及更早版本**，使用 `go.uber.org/automaxprocs` 库来处理容器 CPU 检测：

```go
// Go 1.25 之前：显式的容器感知检测
import _ "go.uber.org/automaxprocs"

func main() {
    // GOMAXPROCS 现在被正确设置为容器 CPU 限制
    startServer()
}
```

**手动覆盖**（如有需要）：

```bash
GOMAXPROCS=2 ./myapp
GODEBUG=updatemaxprocs=0 ./myapp  # 禁用动态更新（Go 1.25+）
```

**已知限制（Go 1.25）**：某些系统（如 Oracle OCPU）上的 cgroup v1 可能无法正确检测 Kubernetes CPU 限制。在这些情况下手动设置 `GOMAXPROCS` 作为变通方案。

## 分析引导优化（PGO）

**诊断：** 1- `go tool pprof`（CPU profile）— 收集一个有代表性的生产环境 profile（30 秒以上）；关注热点接口方法调用和深层调用链，PGO 可以通过去虚拟化和内联来优化这些路径 2- `go test -bench` — 在放置 `default.pgo` 前后进行基准测试；预期接口密集型代码提升 2-7%，已优化路径提升较小

Go 1.21+ 支持 PGO——编译器利用生产环境 CPU profile 做出更好的内联和去虚拟化决策。预期提升：2-7%，几乎无需额外 effort。

**工作流：**

1. 收集生产环境 CPU profile（30 秒以上的代表性负载）：

   ```bash
   curl http://localhost:6060/debug/pprof/profile?seconds=60 > cpu.pprof
   ```

2. 将其放置为主包目录下的 `default.pgo`：

   ```bash
   cp cpu.pprof ./cmd/myapp/default.pgo
   ```

3. 构建 — `go build` 会自动检测 `default.pgo`：

   ```bash
   go build ./cmd/myapp
   ```

**编译器优化的内容：**

- **内联** — 更积极地内联热点函数调用
- **去虚拟化** — 高概率指向特定类型的接口方法调用会变为直接调用

**何时最有帮助：** 代码中有大量接口调用、热点内联机会、深层调用栈。**何时帮助最小：** 已经优化过的代码、内存瓶颈型工作负载。

在重大代码变更后重新构建 profile——过时的 profile 会误导编译器。

## 热路径中的日志开销

**诊断：** 1- `go tool pprof`（CPU profile）— 关注 `fmt.Sprintf`、`log.Printf` 或 `slog.(*Logger).log` 出现在热路径中；这表明日志格式化正在消耗 CPU，即使日志级别会过滤掉该消息 2- `go build -gcflags="-m"` — 检查日志参数是否逃逸到堆上；期望看到被日志函数装箱为 `any` 接口的参数标记为 `"moved to heap"` 3- `go test -bench -benchmem` — 在启用和禁用日志的情况下进行基准测试；如果 allocs/op 没有变化，说明日志器在级别关闭时仍在分配

日志格式化会分配内存并消耗 CPU，即使消息因低于配置的级别而被丢弃：

```go
// ✗ Bad — fmt.Sprintf 在 logger 检查级别之前就执行了
logger.Debug(fmt.Sprintf("processing item %d with data %v", item.ID, item.Data))

// ✓ Good — slog 在级别检查通过后才进行格式化（Go 1.21+）
slog.Debug("processing item", slog.Int("id", item.ID), slog.Any("data", item.Data))

// Best — LogAttrs：级别禁用时零分配
slog.LogAttrs(ctx, slog.LevelDebug, "processing item",
    slog.Int("id", item.ID))
```

在热路径中，即使是 `slog.Any` 也可能产生分配。优先使用类型化属性：`slog.Int`、`slog.String`、`slog.Bool`。

## Panic/Recover 开销

**诊断：** 1- `go tool pprof`（CPU profile）— 在 profile 中关注 `runtime.gopanic` 或 `runtime.gorecover`；它们出现在热路径中意味着 panic/recover 被用于控制流 2- `go test -bench` — 对 panic/recover 和错误返回版本进行基准测试；由于栈展开和 defer 执行，预期有 10-100 倍的开销

`panic` 触发栈展开，沿调用栈向上运行所有 deferred 函数。`recover` 可以捕获 panic，但展开过程本身代价昂贵。永远不要将 panic/recover 用于控制流：

```go
// ✗ Bad — 对正常条件使用 panic 带来额外开销
defer func() { recover() }()
v, _ := strconv.Atoi(s) // 依赖 panic 处理无效输入

// ✓ Good — 显式错误检查，无 panic 开销
v, err := strconv.Atoi(s)
if err != nil { continue }
```

Panic 仅适用于真正不可恢复的情况（程序员错误、状态损坏）。始终在包边界处将 panic 转换为 error。
