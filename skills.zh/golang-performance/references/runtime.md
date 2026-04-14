# 运行时调优

运行时设置控制垃圾回收频率、内存限制、CPU 调度和编译器优化。在性能分析后进行调优——默认值对大多数工作负载已经选好。

## 垃圾回收调优

**诊断:** 1- `GODEBUG=gctrace=1`——每个 GC 周期打印一行；查找高 GC 频率（每秒周期数）、高 CPU%（>5% 意味着 GC 在竞争 CPU），或堆增长快于预期 2- `runtime.ReadMemStats`——检查 `Alloc`、`TotalAlloc`、`NumGC`、`PauseNs`；比较 `Alloc` vs `Sys` 查看 GC 回收了多少内存 vs OS 分配了多少 3- `go tool trace`——可视化 GC 停世界停顿和 GC 辅助从应用 goroutine 窃取 CPU；查找长 STW 条或频繁的辅助标记 4- `debug.ReadGCStats`——获取停顿时间百分位（p50、p95、p99）；高 p99 停顿表示大堆扫描或太多指针 5- `runtime/metrics`——仪表板的 GC 统计编程访问；监控 `/gc/cycles/total`、`/gc/heap/allocs`、`/gc/pauses` 6- `GODEBUG=gcpacertrace=1`——追踪 GC 调节器的决策；有助于理解为什么 GC 比预期更早或更晚触发 7- Prometheus `rate(go_gc_duration_seconds_count[5m])`——监控生产环境 GC 频率；持续 >2 次/秒表明分配率过高

### GOGC（默认值：100）

控制触发下一个 GC 周期的堆增长比例。`GOGC=100` 意味着当堆自上次回收以来翻倍时 GC 运行。更高的值减少 GC 频率但使用更多内存：

```bash
GOGC=50  ./myapp  # 延迟敏感：更频繁、更短的 GC 停顿
GOGC=200 ./myapp  # 吞吐量导向：更少 GC，使用更多内存
GOGC=off ./myapp  # 完全禁用 GC（仅用于测试！）
```

### GOMEMLIMIT（Go 1.19+）

软内存限制——运行时增加 GC 频率以保持在此限制之下。对于容器化应用至关重要，超过容器限制会触发 OOM 杀死：

```bash
# 512MB 限制的容器：为非堆内存（goroutine 栈、OS 缓冲区）留出余量
GOMEMLIMIT=450MiB ./myapp

# 1GB 限制的容器
GOMEMLIMIT=900MiB ./myapp
```

GC 调节器根据 GOGC 和 GOMEMLIMIT 两者调整收集时机。当堆接近限制时，GC 会更积极地运行，无论 GOGC 如何。

### 编程控制

```go
import "runtime/debug"

debug.SetGCPercent(200)                    // 等价于 GOGC=200
debug.SetMemoryLimit(450 * 1024 * 1024)   // 450 MiB 软限制
```

当需要根据观察到的工作负载动态调优，或无法设置环境变量时，使用编程控制。

### 压舱石模式（Go 1.19 之前）

在 GOMEMLIMIT 之前，团队在启动时分配一个大型字节数组来膨胀存活堆大小，减少 GC 频率：

```go
var ballast [1 << 30]byte // 1 GB——已过时的模式
```

**GOMEMLIMIT 严格更好**——它提供相同的好处（更少的 GC 周期）而不浪费物理内存。使用 GOMEMLIMIT 替代。

## GC 分析和诊断

### GODEBUG=gctrace=1

每 GC 周期向 stderr 打印一行：

```bash
GODEBUG=gctrace=1 ./myapp 2>&1 | head -20
```

示例输出：

```
gc 5 @1.234s 2%: 0.012+12+0.9 ms clock, 0.25+8.9/20+18 ms cpu, 45->92->50 MB, 200 MB goal, 8 P
```

关键字段：

- `gc 5`——第 5 次 GC 周期
- `@1.234s`——自程序启动以来的时间
- `2%`——GC 消耗的总 CPU 时间
- `45->92->50 MB`——收集前 → 收集期间峰值 → 收集后堆
- `200 MB goal`——目标堆大小（基于 GOGC 和 GOMEMLIMIT）
- `8 P`——处理器数量

关注：GC 频率（太频繁 = 太多分配）、停顿时间（高 = 大堆或太多指针）、CPU%（高 = 调优 GOGC 或减少分配）。

### runtime.ReadMemStats

仪表板和告警的编程监控：

```go
var m runtime.MemStats
runtime.ReadMemStats(&m)

fmt.Printf("Alloc: %d MB\n", m.Alloc/1024/1024)       // 当前分配的
fmt.Printf("TotalAlloc: %d MB\n", m.TotalAlloc/1024/1024) // 累积的
fmt.Printf("Sys: %d MB\n", m.Sys/1024/1024)            // 从 OS 请求的
fmt.Printf("NumGC: %d\n", m.NumGC)                      // 已完成的收集
fmt.Printf("LastPause: %d ms\n", m.PauseNs[(m.NumGC+255)%256]/1_000_000)
```

### GC 调节

GC 调节器基于以下因素预测何时开始下一次收集：

1. 上次收集后的**存活堆大小**
2. **GOGC 百分比**——允许增长多少
3. **GOMEMLIMIT**——软上限（如果设置）
4. **当前分配率**——堆增长多快

调节器足够早开始收集以便在达到目标前完成。快速分配率导致更早开始。

## 分配率降低

**诊断:** 1- `go tool pprof -alloc_objects`——按分配次数排序函数；分配率降低对 GC 影响最大的地方是顶级分配器 2- `GODEBUG=gctrace=1`——在减少分配前后监控 GC 频率；预期随着分配率下降每秒 GC 周期减少 3- Prometheus `rate(go_memstats_alloc_bytes_total[5m])`——跟踪生产环境分配率趋势；部署前后比较以检测回归

减少分配比调优 GOGC 更有帮助——它解决了根本原因而非管理症状：

- **尽可能使用值类型而非指针类型**——值留在栈上（无 GC），指针逃逸到堆
- **用 `sync.Pool` 池化频繁分配的对象**（见 [memory.md](./memory.md)）
- **预分配切片和映射**——→ 参见 `samber/cc-skills-golang@golang-data-structures` 技能
- **在热路径中避免接口装箱**——使用类型化参数或泛型

## 容器中的 GOMAXPROCS

**诊断:** 1- `go tool pprof`（CPU 分析）——查找高 `runtime.schedule` 或 `runtime.findRunnable` 开销；这表明太多 P 竞争工作或太少 P 使 goroutine 饥饿 2- `go tool trace`——检查 goroutine 是否在 P 之间均匀分布；不均匀分布表明 GOMAXPROCS 对容器配置不当 3- `GODEBUG=schedtrace=1000`——每秒打印调度器状态；查找不平衡的 `runqueue` 计数或存在工作时的空闲 P 4- `runtime.GOMAXPROCS(0)`——查询当前值；如果返回主机 CPU 计数（例如 64）而非容器限制（例如 2），运行时调度过度 5- Prometheus `rate(process_cpu_seconds_total[5m])`——监控生产环境消耗的 CPU 核心数；如果持续接近 GOMAXPROCS 值，应用已 CPU 饱和

**Go 1.25+** 自动检测并遵守容器 CPU 限制（cgroup v1 和 v2）。运行时基于以下设置 `GOMAXPROCS`：

- 机器上的逻辑 CPU
- 进程 CPU 亲和性掩码
- cgroup CPU 配额限制（Linux 上）

在 64 核主机上运行 Go 1.25+、具有 2 个 CPU 核心的容器中，`GOMAXPROCS` 默认正确设置为 2——无需额外设置。

**对于 Go 1.24 及更早版本**，使用 `go.uber.org/automaxprocs` 库处理容器 CPU 检测：

```go
// Go 1.25 之前：显式的容器感知检测
import _ "go.uber.org/automaxprocs"

func main() {
    // GOMAXPROCS 现在正确设置为容器 CPU 限制
    startServer()
}
```

**手动覆盖**（如果需要）：

```bash
GOMAXPROCS=2 ./myapp
GODEBUG=updatemaxprocs=0 ./myapp  # 禁用动态更新（Go 1.25+）
```

**已知限制（Go 1.25）**：某些系统（Oracle OCPU）上的 cgroup v1 可能无法正确检测 Kubernetes CPU 限制。在这些情况下手动设置 `GOMAXPROCS` 作为变通方法。

## 性能引导优化（PGO）

**诊断:** 1- `go tool pprof`（CPU 分析）——收集代表性生产环境分析（30 秒以上）；查找 PGO 可通过去虚拟化和内联优化的热接口方法调用和深调用链 2- `go test -bench`——在放置 `default.pgo` 前后基准测试；预期接口密集型代码改进 2-7%，已优化路径改进较少

Go 1.21+ 支持 PGO——编译器使用生产环境 CPU 分析做出更好的内联和去虚拟化决策。预期改进：最小努力获得 2-7%。

**工作流：**

1. 收集生产环境 CPU 分析（30 秒以上的代表性负载）：

   ```bash
   curl http://localhost:6060/debug/pprof/profile?seconds=60 > cpu.pprof
   ```

2. 放置为 `default.pgo` 到主包目录：

   ```bash
   cp cpu.pprof ./cmd/myapp/default.pgo
   ```

3. 构建——`go build` 自动检测 `default.pgo`：

   ```bash
   go build ./cmd/myapp
   ```

**编译器优化的内容：**

- **内联**——热函数调用更积极地被内联
- **去虚拟化**——高概率指向特定类型的接口方法调用变为直接调用

**最有帮助时：** 代码有大量接口调用、热内联机会、深调用栈。**最没帮助时：** 已优化的代码、内存密集型工作负载。

在重大代码变更后重建分析——过时的分析可能误导编译器。

## 热路径中的日志开销

**诊断:** 1- `go tool pprof`（CPU 分析）——查找 `fmt.Sprintf`、`log.Printf` 或 `slog.(*Logger).log` 出现在热路径中；这些表明日志格式化在消耗 CPU，即使日志级别过滤了消息 2- `go build -gcflags="-m"`——检查日志参数是否逃逸到堆；预期被日志函数装箱到 `any` 接口的参数 `"moved to heap"` 3- `go test -bench -benchmem`——在启用 vs 禁用日志的情况下基准测试；如果 allocs/op 不变，日志记录器即使在级别关闭时也在分配

日志格式化分配内存并消耗 CPU，即使消息因低于配置的级别而被丢弃：

```go
// 错误——fmt.Sprintf 在日志检查级别之前运行
logger.Debug(fmt.Sprintf("processing item %d with data %v", item.ID, item.Data))

// 正确——slog 在级别检查通过后才延迟格式化（Go 1.21+）
slog.Debug("processing item", slog.Int("id", item.ID), slog.Any("data", item.Data))

// 最佳——LogAttrs：级别禁用时零分配
slog.LogAttrs(ctx, slog.LevelDebug, "processing item",
    slog.Int("id", item.ID))
```

在热路径中，甚至 `slog.Any` 也可能分配。优先使用类型化属性：`slog.Int`、`slog.String`、`slog.Bool`。

## Panic/Recover 成本

**诊断:** 1- `go tool pprof`（CPU 分析）——查找分析中的 `runtime.gopanic` 或 `runtime.gorecover`；它们在热路径中的出现意味着 panic/recover 被用于控制流 2- `go test -bench`——基准测试 panic/recover vs 错误返回版本；预期栈展开和 defer 执行带来 10-100 倍开销

`panic` 触发栈展开，运行调用栈上所有 deferred 函数。`recover` 捕获 panic 但展开本身很昂贵。永远不要用 panic/recover 做控制流：

```go
// 错误——正常情况的 panic 开销
defer func() { recover() }()
v, _ := strconv.Atoi(s) // 依赖 panic 处理无效输入

// 正确——显式错误检查，无 panic 开销
v, err := strconv.Atoi(s)
if err != nil { continue }
```

Panic 仅适用于真正无法恢复的情况（程序员错误、损坏的状态）。始终在包边界将 panic 转换为错误。
