# 执行 Trace 参考手册

`go tool trace` 展示 pprof 无法展示的内容：**调度延迟**、GC stop-the-world 阶段、goroutine 状态转换，以及为什么 goroutine **没有**运行。pprof 采样在 CPU 上的内容；trace 以纳秒精度记录每个状态转换。

以下情况使用执行追踪器：

- pprof 显示低 CPU% 但延迟高（goroutine 在等待，不在工作）
- 你怀疑 GC 暂停导致尾部延迟尖峰
- 你需要理解 goroutine 调度和争用
- 你想查看并发操作的墙上时钟时间线

## 生成 Trace

### 从基准测试

```bash
go test -bench=BenchmarkParse -trace=trace.out ./pkg/parser
go tool trace trace.out
```

### 从运行中的服务

需要 `import _ "net/http/pprof"`：

```bash
# 捕获 5 秒的 trace 数据（根据需要调整持续时间）
curl -o trace.out http://localhost:6060/debug/pprof/trace?seconds=5
go tool trace trace.out
```

**警告：** trace 以 MB/s 的速度生成数据。保持捕获简短——通常 5-10 秒。更长的 trace 难以处理、解析缓慢，打开时可能消耗大量内存。

### 从测试

```bash
go test -trace=trace.out ./pkg/parser
go tool trace trace.out
```

### 从代码（编程方式）

```go
import "runtime/trace"

f, _ := os.Create("trace.out")
trace.Start(f)
defer trace.Stop()
```

或捕获感兴趣的区域：

```go
import "runtime/trace"

// 仅在需要时启动追踪
f, _ := os.Create("trace.out")
trace.Start(f)

doExpensiveWork()

trace.Stop()
f.Close()
```

## 完整命令参考

### 打开 trace

```bash
# 在 Web 浏览器中打开 trace（默认——启动 HTTP 服务器，打开浏览器）
go tool trace trace.out

# 在特定端口上打开
go tool trace -http=:8080 trace.out

# 在特定 host:port 上打开（例如，用于远程访问）
go tool trace -http=0.0.0.0:8080 trace.out
```

### 从 trace 中提取 pprof 剖析

`go tool trace` 可以将 trace 数据转换为 pprof 兼容的剖析。这桥接了两个工具——你用追踪器捕获（纳秒级事件），用 pprof 分析（使用 `top`、`list`、`peek` 进行统计聚合）：

```bash
# 网络阻塞剖析——goroutine 在网络 I/O 上等待的位置
go tool trace -pprof=net trace.out > net.prof
go tool pprof -top net.prof

# 同步阻塞剖析——互斥锁、channel、wait group
go tool trace -pprof=sync trace.out > sync.prof
go tool pprof -top sync.prof

# 系统调用阻塞剖析——阻塞 goroutine 的系统调用
go tool trace -pprof=syscall trace.out > syscall.prof
go tool pprof -top syscall.prof

# 调度器延迟剖析——从变为可运行到实际运行之间的时间
go tool trace -pprof=sched trace.out > sched.prof
go tool pprof -top sched.prof
```

你可以链接任何 pprof 命令——例如，阻塞函数的带注释源码：

```bash
go tool trace -pprof=sync trace.out > sync.prof
go tool pprof -list=handleRequest sync.prof
go tool pprof -svg sync.prof > sync-blocking.svg
```

### 完整的捕获到分析工作流

```bash
# 工作流 1：基准测试 trace——捕获、查看、提取阻塞剖析
go test -bench=BenchmarkParse -trace=trace.out ./pkg/parser
go tool trace trace.out                                         # 可视化时间线
go tool trace -pprof=sync trace.out > sync.prof                 # 提取同步阻塞
go tool pprof -top -cum sync.prof                               # 查找最差的同步阻塞者
go tool pprof -list=processOrder sync.prof                      # 带注释的源码

# 工作流 2：生产 trace——从运行中的服务捕获，分析调度
curl -o trace.out http://localhost:6060/debug/pprof/trace?seconds=5
go tool trace trace.out                                         # 可视化时间线
go tool trace -pprof=sched trace.out > sched.prof               # 提取调度延迟
go tool pprof -top sched.prof                                   # 调度延迟最差的 goroutine
go tool pprof -svg sched.prof > sched.svg                       # 调度瓶颈图

# 工作流 3：测试 trace——在测试运行期间捕获
go test -trace=trace.out -run=TestSlowIntegration ./pkg/api
go tool trace trace.out                                         # 可视化时间线
go tool trace -pprof=net trace.out > net.prof                   # 提取网络阻塞
go tool pprof -top net.prof                                     # 查找网络等待位置
```

### `go tool trace` 标志摘要

| 标志 | 示例 | 用途 |
| --- | --- | --- |
| （无） | `go tool trace trace.out` | 在 Web 浏览器中打开 trace（默认） |
| `-http=:PORT` | `go tool trace -http=:9090 trace.out` | 为 Web UI 设置 HTTP 服务器地址 |
| `-pprof=TYPE` | `go tool trace -pprof=net trace.out > net.prof` | 从 trace 提取 pprof 剖析。类型：`net`、`sync`、`syscall`、`sched` |

### Web UI 提供的 HTTP 端点

当 `go tool trace trace.out` 启动 HTTP 服务器时，它暴露这些页面：

| 端点 | 显示内容 |
| --- | --- |
| `/` | 索引页面，包含所有视图的链接 |
| `/trace` | 交互式时间线查看器（Chrome trace 查看器）——主要可视化 |
| `/goroutines` | Goroutine 分析——所有 goroutine 类型、计数和执行统计的汇总表 |
| `/goroutine/<id>` | 特定 goroutine 的详细视图——其完整生命周期时间线 |

从 `/goroutines` 中，点击 goroutine 类型查看所有实例及其执行统计（总时间、调度时间、阻塞时间）。点击单个 goroutine 查看其时间线。

## Web UI

### 主要视图

Web UI（由 `go tool trace trace.out` 打开）显示一个时间线，其中每个水平泳道代表一个处理器（P）、goroutine 或系统事件：

- **Trace 查看器**（`/trace`）——交互式时间线，包含：
  - **P 泳道**——每个逻辑处理器一个（GOMAXPROCS），显示每个 P 在每个时刻运行哪个 goroutine
  - **Goroutine 泳道**——每个 goroutine 的生命周期：创建 → 可运行 → 运行 → 等待 → 运行 → …
  - **GC 事件**——标记阶段、清扫、STW 暂停显示为跨所有 P 泳道的彩色带
  - **系统事件**——系统调用、网络 I/O、定时器事件
  - **用户注释**——来自 `runtime/trace` API 的任务、区域和日志消息

- **Goroutine 分析**（`/goroutines`）——汇总表：
  - 按创建栈跟踪（类型）对 goroutine 分组
  - 显示计数、总执行时间、总调度等待、总阻塞时间
  - 点击类型查看单个 goroutine 统计
  - 点击单个 goroutine 查看其时间线

### 导航 trace 查看器

trace 查看器使用 Chrome 追踪 UI（与 Chrome DevTools 相同）：

| 按键/操作 | 效果 |
| --- | --- |
| `W` / 向上滚动 | 放大（时间轴） |
| `S` / 向下滚动 | 缩小（时间轴） |
| `A` | 向左平移 |
| `D` | 向右平移 |
| 点击事件 | 在底部显示详情面板——goroutine ID、持续时间、栈跟踪 |
| `Shift+点击` | 选择时间范围——高亮该窗口中的所有事件 |
| `M` | 标记当前选择 |
| `/` | 按名称搜索事件 |
| `?` | 显示键盘快捷键 |

### 解读时间线

**颜色编码：**

- **P 泳道上的绿色条** = goroutine 正在积极执行
- **蓝色条** = 系统调用（goroutine 绑定到 OS 线程）
- **橙色/黄色标记** = 调度事件（goroutine 变为可运行）
- **所有 P 泳道上的红色带** = GC stop-the-world 暂停
- **浅蓝色带** = GC 并发标记阶段
- **紫色** = 用户定义的区域（来自 `trace.WithRegion`）

**P 泳道中的间隙** = 处理器空闲（没有可运行的 goroutine，或 goroutine 被阻塞）。许多空闲间隙但有待运行的 goroutine 表明调度争用。

## 关注点

### Goroutine 状态

trace 时间线按颜色编码 goroutine 状态：

| 颜色 | 状态 | 含义 | 表明什么 |
| --- | --- | --- | --- |
| **绿色** | 运行中 | 在 P 上积极执行 | 正常——在做有用的工作 |
| **黄色/橙色** | 可运行 | 准备运行但等待 P | CPU 饱和——太多可运行 goroutine 竞争太少的处理器 |
| **红色/粉色** | 等待中 | 阻塞在 I/O、channel、互斥锁、sleep、select 上 | I/O 密集型或争用——调查它在等什么 |
| **蓝色** | GC 辅助 | 被 GC 征用帮助标记/清扫 | GC 压力——太多分配迫使 goroutine 帮助收集器 |

### GC 阶段

GC 事件显示为跨所有 P 泳道的彩色带：

- **标记辅助**——goroutine 被征用帮助 GC 扫描堆。显示为应用程序 goroutine 执行中的间隙。运行时强制 goroutine 按分配率比例协助 GC 工作——重分配者被征收更多。
- **STW（stop-the-world）**——所有 goroutine 停止的短暂阶段（标记设置、标记终止）。这些导致延迟尖峰，显示为跨越所有泳道的垂直带。
- **清扫**——不可达对象的并发清扫。通常开销低，但如果堆很大可能会累积。

**从 trace 诊断 GC 问题：**

- 频繁的 GC 周期伴随长时间标记辅助 = 过多分配（减少分配率）
- 长 STW 阶段 = 太多指针供 GC 扫描（减少指针密度）
- 特定操作后聚集的 GC 周期 = 这些操作分配量大

### 调度延迟

goroutine 变为**可运行**和实际**运行**之间的时间。高调度延迟意味着：

- 太多 goroutine 竞争 GOMAXPROCS 处理器
- OS 调度干扰（嘈杂邻居、CPU 节流）
- goroutine 因 cgo 或长系统调用被绑定到繁忙线程

**关注点：**

- 绿色（运行中）段之前的黄色（可运行）间隙——黄色间隙越长，调度延迟越高
- 许多 goroutine 同时处于可运行状态——表明 CPU 饱和
- 跨 P 的分布不均匀——一个 P 过载而其他空闲表明工作不平衡

### 网络/同步阻塞

- **goroutine 上的长红色/粉色时段** = 它在阻塞等待。点击阻塞事件查看它在等什么（channel 接收、互斥锁锁定、网络读取等）
- **许多 goroutine 阻塞在同一 channel 或互斥锁上** = 序列化瓶颈。所有工作都通过一个点。
- **goroutine 阻塞在网络 I/O 上** = 外部依赖延迟。Go 代码无法做得更快——瓶颈在上游。使用 `-pprof=net` 生成网络等待位置的 pprof 剖析。

### Goroutine 创建和销毁

trace 显示 goroutine 生命周期事件。关注：

- **循环中无限制创建的 goroutine** = 潜在的 goroutine 泄漏
- **被创建但从不完成的 goroutine** = 泄漏——它们随时间累积
- **反复创建的短生命周期 goroutine** = goroutine 创建/调度的高开销（考虑批处理或工作者池）

## 自定义注释

向 trace 添加应用程序级上下文，以便你可以将运行时事件与业务操作关联。

### 任务

任务代表一个可能跨多个 goroutine 的逻辑操作：

```go
import "runtime/trace"

func processOrder(ctx context.Context, order Order) error {
    ctx, task := trace.NewTask(ctx, "processOrder")
    defer task.End()

    // 此上下文中的所有 trace 事件都分组在任务下
    validate(ctx, order)
    charge(ctx, order)
    fulfill(ctx, order)
    return nil
}
```

任务在 trace 时间线中显示为命名组。你可以过滤 trace 视图以仅显示属于特定任务的事件。

### 区域

区域表示任务或 goroutine 内的一个阶段：

```go
func validate(ctx context.Context, order Order) {
    trace.WithRegion(ctx, "validateAddress", func() {
        // 此块被注释为区域
        validateAddress(order.Address)
    })

    trace.WithRegion(ctx, "validatePayment", func() {
        validatePayment(order.Payment)
    })
}
```

区域在 goroutine 的时间线上显示为带标签的跨度，便于查看处理的哪个阶段花费最多的墙上时钟时间。

### 日志消息

向 trace 添加时间点日志消息：

```go
trace.Log(ctx, "orderID", order.ID)
trace.Log(ctx, "status", "payment_verified")
```

日志在时间线上显示为标记——用于将 trace 事件与特定数据关联。

### 何时使用注释

- **始终**在服务器请求处理器中——用任务包装每个请求
- **性能关键路径**——向你想测量墙上时钟时间的阶段添加区域
- **调试间歇性延迟**——在关键决策点添加日志以查看慢 trace 中发生了什么

当追踪禁用时，注释添加的开销可忽略不计（它们检查标志并立即返回）。

## 飞行记录器（Go 1.25+）

飞行记录器解决了长期运行服务中执行追踪器的一个根本问题：当问题发生时（超时、健康检查失败），调用 `trace.Start()` 已经太晚了。飞行记录器在内存中保留最近的 trace 数据的循环缓冲区，当出现问题时你可以将其快照到磁盘——就像飞机的黑匣子。

### 设置

```go
import "runtime/trace"

fr := trace.NewFlightRecorder(trace.FlightRecorderConfig{
    MinAge:   10 * time.Second, // 至少保留 10 秒数据
    MaxBytes: 5 << 20,          // 限制为 5 MiB 以限制内存使用
})
fr.Start()
```

**大小指导：**

- **MinAge**——设置为你问题窗口的约 2 倍。对于 5 秒超时调试，使用 10 秒。如果 MaxBytes 允许，运行时可能保留比 MinAge 更多的数据。
- **MaxBytes**——繁忙的服务生成约 1-10 MB/s 的 trace 数据。从 1-5 MiB 开始并调整。MaxBytes 优先于 MinAge——当缓冲区满时，无论年龄如何都会丢弃旧数据。

### 错误时快照

当发生意外情况时捕获 trace 缓冲区。使用 `sync.Once` 防止多次快照相互覆盖：

```go
var snapshotOnce sync.Once

func captureSnapshot(fr *trace.FlightRecorder) {
    snapshotOnce.Do(func() {
        f, err := os.Create("snapshot.trace")
        if err != nil {
            log.Printf("snapshot file: %v", err)
            return
        }
        defer f.Close()

        if _, err := fr.WriteTo(f); err != nil {
            log.Printf("snapshot write: %v", err)
            return
        }
        fr.Stop()
        log.Printf("captured snapshot to %s", f.Name())
    })
}
```

### 触发模式

```go
// 模式 1：慢请求检测
http.HandleFunc("/api/order", func(w http.ResponseWriter, r *http.Request) {
    start := time.Now()
    // ... 处理器逻辑 ...

    if fr.Enabled() && time.Since(start) > 100*time.Millisecond {
        go captureSnapshot(fr)
    }
})

// 模式 2：健康检查失败
if !healthCheck() && fr.Enabled() {
    go captureSnapshot(fr)
}

// 模式 3：按需捕获的 HTTP 端点
http.HandleFunc("/debug/flightrecorder", func(w http.ResponseWriter, r *http.Request) {
    if !fr.Enabled() {
        http.Error(w, "flight recorder not active", http.StatusServiceUnavailable)
        return
    }
    w.Header().Set("Content-Type", "application/octet-stream")
    w.Header().Set("Content-Disposition", "attachment; filename=trace.out")
    fr.WriteTo(w)
})
```

### 分析快照

```bash
go tool trace snapshot.trace
```

快照包含与常规 trace 相同的数据——使用所有相同的分析技术（时间线查看器、goroutine 分析、pprof 提取）。飞行记录器流事件对诊断导致异常的锁争用和 goroutine 停滞特别有用。

### 约束

- **最多一个飞行记录器**可以同时活动（此限制可能在未来的 Go 版本中放宽）
- 飞行记录器**可以与 `trace.Start` 并发运行**——两者可以同时活动
- 只有一个 goroutine 可以调用 `WriteTo`——`sync.Once` 模式自然处理这一点
- `Stop()` 阻塞直到任何并发的 `WriteTo` 完成

### 何时使用飞行记录器 vs 常规追踪

| 场景 | 工具 | 原因 |
| --- | --- | --- |
| 调查已知的慢操作 | `go test -trace` 或 `trace.Start`/`Stop` | 你知道何时启动和停止 |
| 生产中间歇性延迟尖峰 | 飞行记录器 | 你不知道尖峰何时发生——缓冲区回溯性捕获它 |
| 超时或崩溃后的事后分析 | 飞行记录器 | 问题已经发生；常规追踪会错过它 |
| 持续性能监控 | `samber/cc-skills-golang@golang-observability`（Pyroscope） | 飞行记录器用于一次性诊断，不是持续收集 |

## 开销和实际限制

| 关注点 | 指导 |
| --- | --- |
| **运行时开销** | 捕获期间约 1-2% CPU；未捕获时可忽略 |
| **数据量** | Trace 生成 MB/s 的数据。繁忙服务的 10 秒 trace 可达 50-100MB |
| **捕获持续时间** | 通常 5-10 秒。更长的 trace 打开缓慢且难以导航 |
| **查看内存** | `go tool trace` 将整个 trace 加载到内存。大 trace 可能需要 1GB+ RAM |
| **浏览器性能** | Web UI 在处理 >100MB 的 trace 时可能吃力。使用短捕获。 |
| **生产使用** | 在单个实例上短捕获是安全的。不要持续捕获。 |

## Trace vs pprof：何时使用哪个

| 问题 | 工具 | 原因 |
| --- | --- | --- |
| CPU 时间去哪了？ | pprof CPU 剖析 | 统计采样，低开销，适合聚合视图 |
| 为什么延迟高但 CPU 低？ | go tool trace | 显示 goroutine 等待状态——I/O、channel、互斥锁 |
| 分配发生在哪里？ | pprof 堆剖析 | 每函数分配计数和大小 |
| 为什么 GC 暂停长？ | go tool trace | 显示 STW 阶段、标记辅助、GC 时间线 |
| 有锁争用吗？ | pprof mutex/block + trace | pprof 量化它；trace 显示时间线 |
| Goroutine 在泄漏吗？ | pprof goroutine + trace | pprof 显示栈；trace 显示创建/生命周期 |
| 哪些 goroutine 竞争 CPU？ | go tool trace | 显示所有 P 上的可运行 vs 运行状态 |
| 请求的墙上时钟时间分解是什么？ | go tool trace（带注释） | 带任务和区域的时间线视图 |

如果不确定，从 pprof 开始（更低开销，更简单输出）。当 pprof 无法解释延迟或你需要墙上时钟时间线视图时使用 trace。
