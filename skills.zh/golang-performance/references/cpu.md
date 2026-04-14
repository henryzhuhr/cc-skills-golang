# CPU 优化

CPU 密集型瓶颈表现为函数主导 CPU 分析。以下模式针对最常见的原因：错过内联机会、缓存利用不佳和不必要的计算。

## 函数内联

**诊断:** 1- `go tool pprof`（CPU 分析）——查找累积 CPU 时间高的热函数；如果小助手函数主导分析，可能未被内联 2- `go build -gcflags="-m"`——在热路径函数上 grep `"cannot inline"`；原因（如 `"function too complex"`、`"unhandled op"`）告诉你要简化什么

Go 编译器内联小函数，消除调用开销。过于复杂的函数（循环、多条语句或调用不可内联的函数）不会被内联——这在被调用数百万次的紧循环中很重要。

```go
// 错误——log 调用阻止内联
func abs(x int) int {
    if x < 0 {
        log.Printf("negative: %d", x) // 阻止内联
        return -x
    }
    return x
}

// 正确——足够简单可内联
func abs(x int) int {
    if x < 0 { return -x }
    return x
}
```

**检查内联决策：**

```bash
go build -gcflags="-m" ./... 2>&1 | grep "can inline"
go build -gcflags="-m" ./... 2>&1 | grep "inlining call"
```

将副作用（日志、指标）移到热路径函数外部或用条件检查保护。

### 值接收器支持内联

值接收器允许编译器完全内联链式方法。指针接收器增加阻止内联的间接性：

```go
// 指针接收器——间接性阻止内联，每次调用都有恒定开销
func (c *config) WithTimeout(d time.Duration) *config { c.timeout = d; return c }

// 值接收器——完全内联，链式调用时间减少 80%
func (c config) WithTimeout(d time.Duration) config { c.timeout = d; return c }
```

## 缓存局部性

**诊断:** 1- `go tool pprof`（CPU 分析）——查找消耗不成比例 CPU 的切片/矩阵循环；缓存未命中严重的代码显示高 `runtime.memmove` 或简单索引操作中的 flat 时间 2- `go test -bench`——基准测试行优先 vs 列优先遍历；在大矩阵上纯粹由于缓存效应预期有 10-50 倍差异

现代 CPU 以 64 字节缓存行获取数据。顺序内存访问比随机访问快得多，因为预取器可以在你需要之前加载下一个缓存行。

### 行优先遍历

Go 以行优先顺序存储 2D 数组。列优先遍历在内存中跳跃，导致缓存未命中：

```go
// 错误——列优先，在内存中跳跃（~1000 万次缓存未命中）
for col := 0; col < 1024; col++ {
    for row := 0; row < 1024; row++ {
        sum += matrix[row][col]
    }
}

// 正确——行优先，顺序访问（~12.5 万次缓存未命中）
for row := 0; row < 1024; row++ {
    for col := 0; col < 1024; col++ {
        sum += matrix[row][col]
    }
}
```

纯粹由于缓存效应，性能差异：10-50 倍。

### 连续 2D 分配

每行分别分配会导致数据分散在堆上：

```go
// 错误——N 次独立分配，缓存局部性差
matrix := make([][]float64, rows)
for i := range matrix { matrix[i] = make([]float64, cols) }

// 正确——单次连续分配，对缓存友好
data := make([]float64, rows*cols)
matrix := make([][]float64, rows)
for i := range matrix { matrix[i] = data[i*cols : (i+1)*cols] }
```

### 结构体数组（SoA）vs 数组结构体（AoS）

当遍历结构体的单个字段时，AoS 浪费缓存空间加载未使用的字段：

```go
// AoS——加载每个 Point（24 字节）只读取 x（8 字节）= 66% 缓存浪费
type Point struct { x, y, z float64 }
points := make([]Point, n)
for i := range points { sum += points[i].x }

// SoA——所有 x 值连续，100% 缓存利用
type Points struct { xs, ys, zs []float64 }
for i := range ps.xs { sum += ps.xs[i] }
```

当遍历字段子集时（物理、图形、分析）使用 SoA。当一起访问所有字段或结构体较小时，AoS 即可。

### 指针密集型 vs 值密集型数据

基于索引的数据结构（存储在连续数组中的节点，通过索引引用）在缓存局部性方面优于基于指针的结构：

```go
// 基于指针的树——每个节点分散在堆中，随机缓存未命中
type Node struct { value int; left, right *Node }

// 基于索引的树——节点在连续数组中，对缓存友好
type Tree struct { nodes []Node }
type Node struct { value int; left, right int } // 指向 nodes 的索引
```

## 伪共享

**诊断:** 1- `go tool pprof`（CPU 分析 + mutex 分析）——查找消耗异常高 CPU 的原子操作或计数器更新；在 mutex 分析中，查找不应需要锁定的变量的竞争 2- `go test -bench`——基准测试并发计数器递增；如果增加 goroutine 使其变慢而非变快，可能存在伪共享

当 goroutine 更新共享同一 64 字节 CPU 缓存行的变量时，每次写入会使另一核心的缓存失效，导致严重降级：

```go
// 错误——a 和 b 在同一缓存行，核心互相争夺
type Counters struct { a, b int64 }

// 正确——分离的缓存行，无干扰
type Counters struct {
    a int64    // 8 字节
    _ [56]byte // 64 - 8 = 56 字节填充
    b int64    // 8 字节
}
```

仅在性能分析确认并发计数器/标志上的竞争时才应用缓存行填充。

## 指令级并行

**诊断:** 1- `go tool pprof`（CPU 分析）——查找紧密算术循环（求和、点积）中循环体本身主导 CPU 的情况；这些是多累加器优化的候选 2- `go test -bench`——基准测试单累加器 vs 多累加器版本；当循环确实是 CPU 密集型且有依赖链时，预期 2-4 倍改进

现代 CPU 同时执行多条独立指令。单个累加器创建依赖链——每次加法等待前一次完成：

```go
// 错误——顺序依赖，CPU 流水线停滞
var total int64
for _, v := range data { total += v }

// 正确——4 个独立累加器，CPU 同时并行处理全部 4 个
var s0, s1, s2, s3 int64
limit := len(data) - len(data)%4
for i := 0; i < limit; i += 4 {
    s0 += data[i]; s1 += data[i+1]; s2 += data[i+2]; s3 += data[i+3]
}
for i := limit; i < len(data); i++ { s0 += data[i] }
total := s0 + s1 + s2 + s3
```

紧算术循环预期 2-4 倍改进。仅在性能分析显示循环是瓶颈时使用。

## SIMD（单指令多数据）

**诊断:** 1- `go tool pprof`（CPU 分析）——确认数值内循环消耗 >20% CPU；SIMD 仅对 CPU 密集型数值工作有帮助，不适用于分配或 I/O 瓶颈 2- `go test -bench`——测量循环的基线 ns/op；提供验证 SIMD 增益的参考点 3- `go build -gcflags="-d=ssa/prove/debug=2"`——检查编译器是否已自动向量化循环；查找启用向量化的 `"Proved"` 边界检查消除 4- `GOSSAFUNC=MyFunc go build`——生成 SSA 转储（`ssa.html`）检查编译器是否为热循环生成向量指令 5- `go tool objdump -s MyFunc ./binary`——验证最终汇编包含 SIMD 指令（如 amd64 上的 `VMOVAPD`、`VADDPD`）而非标量等价物

Go 1.26+ 包含实验性 `simd/archsimd` 包（需要 `GOEXPERIMENT=simd` 标志），为 amd64 提供 128/256/512 位向量的底层 SIMD 内联函数。为获得更广泛的可移植性，编译器会自动向量化简单循环，还有多种策略可用。

**显式 SIMD 的选项：**

- **实验性 `simd/archsimd`（Go 1.26+）**——通过向量类型（`Int8x16`、`Float64x8` 等）直接使用 SIMD 内联函数，带 CPU 特性检测。仅限 AMD64。谨慎使用：实验性 API，不受 Go 1 兼容性保证，不应在公共 API 中暴露。

  ```go
  // 需要: GOEXPERIMENT=simd go build
  import "simd/archsimd"

  v := archsimd.Int32x4{1, 2, 3, 4}
  // 操作直接映射到硬件指令
  ```

- **让编译器来做**——在 `[]float64`/`[]int32` 切片上编写简单的惯用循环。检查自动向量化：`go build -gcflags="-d=ssa/prove/debug=2" ./...`
- **`math/bits`**——`OnesCount`、`LeadingZeros`、`RotateLeft` 等操作直接映射到硬件指令（POPCNT、CLZ、ROL）
- **手写汇编**——`.s` 文件包含 AVX2/NEON 指令用于关键内循环。`klauspost/compress` 和 `minio/sha256-simd` 等库使用这种方法
- **第三方向量化库**——对于常见操作（哈希、压缩、编码），使用已有优化 SIMD 实现的库而非自己编写

### 处理 CPU 特定指令集

手写汇编解锁更高性能，但将代码耦合到特定 CPU 特性（AVX2、NEON 等）。有三种策略：

**1. 在与生产环境相似的机器上编译**

在与部署目标匹配的硬件上构建二进制文件，使编译器为运行时可用的确切 CPU 指令集生成代码：

```bash
# 在生产硬件上编译确保为该特定 CPU 架构和代际生成最优代码
ssh prod-server "cd /path && go build -o app ."
```

**权衡：** 最简单的方法，但需要访问生产硬件，且每个 CPU 类型需要不同的二进制文件（Intel vs AMD vs Apple Silicon）。破坏 CI/CD 可移植性。

**2. 运行时 CPU 特性检测 + 多实现**

多次实现函数——每种 CPU 能力一个——在运行时分发：

```go
// dispatch.go
var sumImpl func([]int64) int64

func init() {
    if cpu.X86.HasAVX2 {
        sumImpl = sumAVX2
    } else {
        sumImpl = sumGeneric
    }
}

func Sum(data []int64) int64 {
    return sumImpl(data)
}

// sum_generic.go
func sumGeneric(data []int64) int64 {
    var total int64
    for _, v := range data { total += v }
    return total
}

// sum_amd64.s
TEXT ·sumAVX2(SB), NOSPLIT, $0-32
    // AVX2 实现
    VMOVAPD (SI), Y0
    // ...
```

**权衡：** 单个二进制文件到处可用；以一次函数调用分发开销换取完整的 CPU 特性利用。`encoding/base64` 和 `sha256` 等库使用此模式。

**3. 使用 `//go:build` 标签的编译时选择**

使用条件编译在构建时为每个目标生成不同的代码：

```go
// sum_fast.go
//go:build amd64 && !nosimd

package mylib

// 通过 cgo 或内联的 AVX2 汇编
func Sum(data []int64) int64 {
    return sumAVX2(data) // 或调用 .s 文件
}

// sum_generic.go
//go:build !amd64 || nosimd

package mylib

func Sum(data []int64) int64 {
    var total int64
    for _, v := range data { total += v }
    return total
}
```

为每个目标构建不同的二进制文件：

```bash
GOOS=linux GOARCH=amd64 go build -o app-avx2 .     # 使用 sum_fast.go
GOOS=darwin GOARCH=arm64 go build -o app-neon .    # 使用 sum_generic.go
go build -tags=nosimd -o app-safe .                # 所有平台的回退
```

**权衡：** 零运行时开销；每个二进制文件都针对其目标完全优化。需要分发多个二进制文件并协调每个二进制文件的运行位置。

**不值得追求 SIMD 的情况：**

- Go 缺乏内联函数意味着 SIMD 需要汇编——高维护成本、平台特定、更难调试
- 自动向量化覆盖最常见的情况（简单数值循环）
- 如果你的瓶颈是分配或 I/O，SIMD 帮不上忙

**建议：** 从自动向量化开始。对于 Go 1.26+，评估 `simd/archsimd` 用于仅限 AMD64 的工作负载（记住它是实验性的）。如果性能分析显示瓶颈且代码需要在异构硬件上运行，使用运行时检测（上述选项 2）。仅在控制部署环境且能测试每个二进制文件变体时才使用编译时选择（选项 3）。

仅在性能分析显示数值内循环消耗 >20% CPU 且编译器未自动向量化时才投资手写 SIMD。

## 紧循环与调度器

**诊断:** 1- `go tool pprof`（goroutine 分析）——查找许多 goroutine 卡在 `"runnable"` 状态（等待 CPU），而一个 goroutine 垄断执行 2- `go tool trace`——可视化 goroutine 调度随时间的情况；查找一个 goroutine 长时间不间断执行而其他 goroutine 显示调度间隔 3- `GODEBUG=schedtrace=1000`——每秒打印调度器状态；查找 P 之间不平衡的 `runqueue` 计数，表示一个 P 被饿死 4- `runtime/metrics`（`/sched/latencies:seconds`）——测量 goroutine 等待 CPU 的时间；高 p99 延迟确认饿死 5- Prometheus `rate(process_cpu_seconds_total[2m])`——监控 CPU 使用率是否达到 GOMAXPROCS 上限；如果饱和而其他 goroutine 被饿死，紧循环正在垄断 P

运行 CPU 密集型紧循环且没有函数调用的 goroutine 可能不会让出给调度器，饿死其他 goroutine。Go 1.14+ 添加了异步抢占，但完全内联操作的非常紧的循环仍可能引起问题：

```go
// 可能饿死——纯计算，无函数调用
for { x = x*a + b }

// 安全——非内联调用触发抢占检查
for item := range work {
    processBatch(item) // 函数调用 = 抢占点
}
```

**何时使用非内联调用进行调度：** 在以下情况使用非内联函数调用：

- 循环运行很长时间（数百毫秒或更长时间的不间断计算）
- 其他 goroutine 等待运行（例如处理请求、I/O 完成、通道操作）
- 循环仅包含没有函数调用的算术或内存操作

对于短时间的计算爆发（< 10ms），抢占不关键，内联获取 CPU 效率优先。

**检测调度器饿死：** 使用这些工具确认 goroutine 被饿死：

- **`go tool pprof` goroutine 分析**——显示卡在 "runnable" 状态的 goroutine（等待 CPU）。如果许多 goroutine 可运行而一个主导 CPU，正在发生饿死
- **`go tool trace`**——可视化 goroutine 调度随时间的情况。查找 goroutine 未运行的间隔，因为一个 goroutine 垄断了调度器
- **`runtime/metrics`（Go 1.19+）**——测量 `/sched/latencies:seconds` 量化 goroutine 等待 CPU 的时间
- **可观察的症状**——高响应延迟、请求超时、请求分布不均、goroutine 计数攀升

**使用 `//go:noinline` 阻止内联：** 如果你有一个通常可内联的函数（小、热）但你特别想让它不内联以强制调度器抢占检查，使用 `//go:noinline` 编译器指令：

```go
//go:noinline
func processBatch(item WorkItem) {
    // 这里是 CPU 密集型工作
    // 此调用点将不会被内联，即使函数很小
    // 函数调用本身成为调度器的抢占点
}

// 在紧循环中
for item := range work {
    processBatch(item) // 保证的抢占点
}
```

**权衡：** 使用 `//go:noinline` 阻止内联：

- **优点：** 保证调度器抢占检查；防止 goroutine 饿死
- **缺点：** 增加函数调用开销（~10-30 CPU 周期）；减少调用者中的指令级并行（ILP）

仅在性能分析显示调度器抢占饿死确实在阻塞其他 goroutine 时才使用 `//go:noinline`。不必要的 `//go:noinline` 指令会降低吞吐量和延迟。

## 反射和类型断言

**诊断:** 1- `go tool pprof`（CPU 分析）——查找 `reflect.Value.*`、`reflect.DeepEqual` 或 `fmt.Sprintf`（内部使用 reflect）出现在热路径中 2- `go test -bench`——比较基于反射 vs 类型化版本；根据反射操作预期 10-200 倍差异

- **热路径中的 `reflect`**——由于类型内省和装箱慢 10-100 倍。用泛型或类型化代码替换
- **`reflect.DeepEqual`**——比类型化比较慢 50-200 倍。使用 `slices.Equal`、`maps.Equal`、`bytes.Equal`（Go 1.21+）
- **类型切换 vs 重复断言**——类型切换在一次评估中分发：

```go
// 错误——多次评估接口
if s, ok := v.(string); ok { return s }
if i, ok := v.(int); ok { return strconv.Itoa(i) }

// 正确——单次分发
switch v := v.(type) {
case string: return v
case int:    return strconv.Itoa(v)
}
```

## 单调时间

**诊断:** 1- `go test -bench`——基准测试 `time.Since(start)` vs `time.Now().Sub(start)`；预期单调时钟避免墙上时钟系统调用带来小而一致的改进

`time.Since(start)` 使用单调时钟，不受墙上时钟调整（NTP、夏令时）影响且略快：

```go
var appStart = time.Now() // 捕获程序启动时的单调时间 + 墙上时钟

func myFunc() {
    // 比较持续时间，而非墙上时钟时间
    elapsed := time.Since(appStart)
    if elapsed > threshold { ... }
}
```
