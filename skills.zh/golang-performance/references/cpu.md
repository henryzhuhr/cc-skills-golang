# CPU 优化

CPU 瓶颈表现为某些函数在 CPU 性能分析中占据主导地位。以下模式针对最常见的原因：错失内联机会、缓存利用率低下，以及不必要的计算。

## 函数内联

**诊断：** 1- `go tool pprof`（CPU 分析）——查找累积 CPU 时间较高的热函数；如果一个小辅助函数在分析中占主导地位，很可能它没有被内联 2- `go build -gcflags="-m"` ——在热路径函数上 grep `"cannot inline"`；失败原因（如 `"function too complex"`、`"unhandled op"`）告诉你需要简化什么

Go 编译器会内联小型函数，消除调用开销。过于复杂的函数（包含循环、大量语句，或调用了不可内联的函数）不会被内联——这在被调用数百万次的紧密循环中影响很大。

```go
// Bad — log 调用阻止了内联
func abs(x int) int {
    if x < 0 {
        log.Printf("negative: %d", x) // 阻止内联
        return -x
    }
    return x
}

// Good — 足够简单，可以被内联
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

将副作用操作（日志、指标）移出热路径函数，或用条件检查保护它们。

### 值接收者启用内联

值接收者允许编译器完全内联链式方法。指针接收者会增加间接引用，阻止内联：

```go
// 指针接收者 — 间接引用阻止内联，每次调用都有恒定开销
func (c *config) WithTimeout(d time.Duration) *config { c.timeout = d; return c }

// 值接收者 — 完全内联，链式调用性能提升约 80%
func (c config) WithTimeout(d time.Duration) config { c.timeout = d; return c }
```

## 缓存局部性

**诊断：** 1- `go tool pprof`（CPU 分析）——查找遍历切片/矩阵时消耗过多 CPU 的循环；缓存未命中严重的代码在简单索引操作中会显示较高的 `runtime.memmove` 或 flat 时间 2- `go test -bench` ——对比行优先与列优先遍历的基准测试；在大矩阵上仅因缓存效应就可能出现 10-50 倍差异

现代 CPU 以 64 字节缓存行为单位获取数据。顺序内存访问比随机访问快得多，因为预取器可以在你需要之前加载下一个缓存行。

### 行优先遍历

Go 以行优先顺序存储二维数组。列优先遍历会在内存中跳跃，导致缓存未命中：

```go
// Bad — 列优先，在内存中跳跃（约 1000 万次缓存未命中）
for col := 0; col < 1024; col++ {
    for row := 0; row < 1024; row++ {
        sum += matrix[row][col]
    }
}

// Good — 行优先，顺序访问（约 12.5 万次缓存未命中）
for row := 0; row < 1024; row++ {
    for col := 0; col < 1024; col++ {
        sum += matrix[row][col]
    }
}
```

仅因缓存效应，性能差异就可达 10-50 倍。

### 连续二维分配

将每行分别分配会导致数据散布在堆中：

```go
// Bad — N 次独立分配，缓存局部性差
matrix := make([][]float64, rows)
for i := range matrix { matrix[i] = make([]float64, cols) }

// Good — 单次连续分配，缓存友好
data := make([]float64, rows*cols)
matrix := make([][]float64, rows)
for i := range matrix { matrix[i] = data[i*cols : (i+1)*cols] }
```

### 结构体数组（SoA）vs 数组结构体（AoS）

当遍历结构体的单个字段时，AoS 会浪费缓存空间加载未使用的字段：

```go
// AoS — 加载每个 Point（24 字节）只为读取 x（8 字节）= 66% 缓存浪费
type Point struct { x, y, z float64 }
points := make([]Point, n)
for i := range points { sum += points[i].x }

// SoA — 所有 x 值连续存储，100% 缓存利用率
type Points struct { xs, ys, zs []float64 }
for i := range ps.xs { sum += ps.xs[i] }
```

当只遍历部分字段时（物理模拟、图形渲染、数据分析），使用 SoA。当同时访问所有字段或结构体较小时，AoS 是合适的。

### 指针密集型 vs 值密集型数据

基于索引的数据结构（连续数组中存储节点，通过索引引用）在缓存局部性上优于基于指针的结构：

```go
// 基于指针的树 — 每个节点散布在堆中，随机缓存未命中
type Node struct { value int; left, right *Node }

// 基于索引的树 — 节点在连续数组中，缓存友好
type Tree struct { nodes []Node }
type Node struct { value int; left, right int } // 指向 nodes 的索引
```

## 伪共享

**诊断：** 1- `go tool pprof`（CPU 分析 + 互斥锁分析）——查找原子操作或计数器更新消耗了异常高的 CPU；在互斥锁分析中，查找不应需要锁的变量上的竞争 2- `go test -bench` ——基准测试并发计数器递增；如果增加 goroutine 反而让性能变慢而不是变快，很可能是伪共享

当多个 goroutine 更新共享同一个 64 字节 CPU 缓存行的变量时，每次写入都会使其他核心的缓存失效，导致严重的性能退化：

```go
// Bad — a 和 b 在同一缓存行，核心之间互相争抢
type Counters struct { a, b int64 }

// Good — 分离到不同缓存行，互不干扰
type Counters struct {
    a int64    // 8 字节
    _ [56]byte // 64 - 8 = 56 字节填充
    b int64    // 8 字节
}
```

仅在性能分析确认并发计数器/标志位存在竞争时才应用缓存行填充。

## 指令级并行

**诊断：** 1- `go tool pprof`（CPU 分析）——查找紧密的算术循环（求和、点积），循环体本身占据 CPU 主导地位；这些是多累加器优化的候选 2- `go test -bench` ——对比单累加器与多累加器版本的基准测试；当循环确实是 CPU 瓶颈且存在依赖链时，预期 2-4 倍提升

现代 CPU 可以同时执行多条独立指令。单一累加器会创建依赖链——每次加法都要等待上一次完成：

```go
// Bad — 顺序依赖，CPU 流水线停顿
var total int64
for _, v := range data { total += v }

// Good — 4 个独立累加器，CPU 并行执行全部 4 个
var s0, s1, s2, s3 int64
limit := len(data) - len(data)%4
for i := 0; i < limit; i += 4 {
    s0 += data[i]; s1 += data[i+1]; s2 += data[i+2]; s3 += data[i+3]
}
for i := limit; i < len(data); i++ { s0 += data[i] }
total := s0 + s1 + s2 + s3
```

对于紧密算术循环，预期可获得 2-4 倍提升。仅在性能分析显示循环是瓶颈时才使用。

## SIMD（单指令多数据）

**诊断：** 1- `go tool pprof`（CPU 分析）——确认数值内层循环消耗超过 20% 的 CPU；SIMD 只对 CPU 密集型的数值计算有帮助，对分配或 I/O 瓶颈无效 2- `go test -bench` ——测量循环的基准 ns/op；提供验证 SIMD 增益的参考点 3- `go build -gcflags="-d=ssa/prove/debug=2"` ——检查编译器是否已对该循环自动向量化；查找 `"Proved"` 边界检查消除，这些能启用向量化 4- `GOSSAFUNC=MyFunc go build` ——生成 SSA 转储（`ssa.html`）以检查编译器是否为热循环生成向量指令 5- `go tool objdump -s MyFunc ./binary` ——验证最终汇编是否包含 SIMD 指令（如 amd64 上的 `VMOVAPD`、`VADDPD`），而非标量等价指令

Go 1.26+ 包含实验性的 `simd/archsimd` 包（需要 `GOEXPERIMENT=simd` 标志），为 amd64 提供底层 SIMD 内建函数，支持 128/256/512 位向量。为了更广泛的可移植性，编译器会自动向量化简单循环，此外还有多种策略可选。

**Go 中使用显式 SIMD 的选项：**

- **实验性 `simd/archsimd`（Go 1.26+）** ——通过向量类型（`Int8x16`、`Float64x8` 等）直接使用 SIMD 内建函数，附带 CPU 特性检测。仅限 AMD64。谨慎使用：实验性 API，不受 Go 1 兼容性保证保护，且不应在公共 API 中暴露。

  ```go
  // 需要: GOEXPERIMENT=simd go build
  import "simd/archsimd"

  v := archsimd.Int32x4{1, 2, 3, 4}
  // 操作直接映射为硬件指令
  ```

- **让编译器处理** ——在 `[]float64`/`[]int32` 切片上编写简洁、地道的循环。检查自动向量化：`go build -gcflags="-d=ssa/prove/debug=2" ./...`
- **`math/bits`** ——`OnesCount`、`LeadingZeros`、`RotateLeft` 等操作直接映射为硬件指令（POPCNT、CLZ、ROL）
- **手写汇编** ——使用 `.s` 文件配合 AVX2/NEON 指令用于关键内层循环。`klauspost/compress` 和 `minio/sha256-simd` 等库采用此方式
- **第三方向量化库** ——对于常见操作（哈希、压缩、编码），使用已有优化 SIMD 实现的库，而非自己编写

### 处理 CPU 特定指令集

手写汇编能获得更高性能，但会将代码绑定到特定 CPU 特性（AVX2、NEON 等）。有三种策略：

**1. 在与生产环境相似的机器上编译**

在与部署目标匹配的硬件上构建二进制文件，这样编译器会为运行时可用的确切 CPU 指令集生成代码：

```bash
# 在生产硬件上编译确保为该特定 CPU
# 架构和代生成最优代码
ssh prod-server "cd /path && go build -o app ."
```

**权衡：** 最简单的方式，但需要访问生产硬件，且每种 CPU 类型（Intel vs AMD vs Apple Silicon）需要不同的二进制文件。会破坏 CI/CD 的可移植性。

**2. 运行时 CPU 特性检测 + 多实现**

为函数实现多个版本——每种 CPU 能力一个——并在运行时分发：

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

**权衡：** 单个二进制文件可在任何地方运行；以一次函数调用分发的开销换取充分利用 CPU 特性。`encoding/base64` 和 `sha256` 等库使用此模式。

**3. 编译时选择 + `//go:build` 标签**

使用条件编译在构建时为每个目标生成不同代码：

```go
// sum_fast.go
//go:build amd64 && !nosimd

package mylib

// 通过 cgo 或内联使用 AVX2 汇编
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

为每个目标构建不同二进制文件：

```bash
GOOS=linux GOARCH=amd64 go build -o app-avx2 .     # 使用 sum_fast.go
GOOS=darwin GOARCH=arm64 go build -o app-neon .    # 使用 sum_generic.go
go build -tags=nosimd -o app-safe .                # 所有平台回退版本
```

**权衡：** 零运行时开销；每个二进制文件都针对其目标完全优化。需要分发多个二进制文件并协调运行哪个。

**不值得追求 SIMD 的场景：**

- Go 缺乏内建函数支持意味着 SIMD 需要手写汇编——维护成本高、平台特定、且更难调试
- 自动向量化已覆盖最常见的情况（简单数值循环）
- 如果瓶颈是内存分配或 I/O，SIMD 无济于事

**建议：** 从自动向量化开始。对于 Go 1.26+，可评估 `simd/archsimd` 用于仅限 AMD64 的工作负载（注意它是实验性的）。如果性能分析显示存在瓶颈且代码需要在异构硬件上运行，则采用运行时检测（上述选项 2）。仅在你控制部署环境且能测试每个二进制变体时才使用编译时选择（选项 3）。

仅在性能分析显示数值内层循环消耗超过 20% CPU 且编译器未自动向量化时，才投入手写 SIMD。

## 紧密循环与调度器

**诊断：** 1- `go tool pprof`（goroutine 分析）——查找大量卡在 `"runnable"` 状态（等待 CPU）的 goroutine，同时有一个 goroutine 垄断执行 2- `go tool trace` ——可视化 goroutine 调度随时间的变化；查找一个 goroutine 长时间不间断执行，而其他 goroutine 出现调度间隙 3- `GODEBUG=schedtrace=1000` ——每秒打印调度器状态；查找 P 之间 `runqueue` 计数不均衡，表明某个 P 处于饥饿状态 4- `runtime/metrics`（`/sched/latencies:seconds`）——测量 goroutine 等待 CPU 的时间；高 p99 延迟确认饥饿现象 5- Prometheus `rate(process_cpu_seconds_total[2m])` ——监控 CPU 使用率是否触及 GOMAXPROCS 上限；如果已饱和同时其他 goroutine 饥饿，说明紧密循环正在垄断 P

运行 CPU 密集型紧密循环且没有函数调用的 goroutine 可能不会让出调度器，导致其他 goroutine 饥饿。Go 1.14+ 增加了异步抢占机制，但完全内联操作的极紧密循环仍可能引发问题：

```go
// 可能导致饥饿 — 纯计算，无函数调用
for { x = x*a + b }

// 安全 — 非内联调用触发抢占检查
for item := range work {
    processBatch(item) // 函数调用 = 抢占点
}
```

**何时使用非内联调用进行调度：** 在以下情况使用非内联函数调用：

- 循环运行时间较长（数百毫秒或更长的不间断计算）
- 其他 goroutine 等待执行（如处理请求、I/O 完成、通道操作）
- 循环只包含算术或内存操作，没有函数调用

对于短暂计算（< 10ms），抢占不是关键，内联以获取 CPU 效率更优先。

**检测调度器饥饿：** 使用以下工具确认 goroutine 是否被饥饿：

- **`go tool pprof` goroutine 分析** ——显示卡在 "runnable" 状态的 goroutine（等待 CPU）。如果大量 goroutine 处于 runnable 状态而一个 goroutine 占据 CPU 主导地位，说明发生了饥饿
- **`go tool trace`** ——可视化 goroutine 调度随时间的变化。查找 goroutine 未运行的间隙，因为某个 goroutine 垄断了调度器
- **`runtime/metrics`（Go 1.19+）** ——测量 `/sched/latencies:seconds` 来量化 goroutine 等待 CPU 的时间
- **可观察症状** ——高响应延迟、请求超时、请求分布不均、goroutine 数量攀升

**使用 `//go:noinline` 阻止内联：** 如果你有一个通常可内联的函数（小型、热路径），但你特意想阻止内联以强制调度器抢占检查，使用 `//go:noinline` 编译器指令：

```go
//go:noinline
func processBatch(item WorkItem) {
    // 这里是 CPU 密集型工作
    // 此调用点不会被内联，即使函数很小
    // 函数调用本身成为调度器的抢占点
}

// 在紧密循环中
for item := range work {
    processBatch(item) // 确保的抢占点
}
```

**权衡：** 使用 `//go:noinline` 会阻止内联：

- **优点：** 确保调度器抢占检查；防止 goroutine 饥饿
- **缺点：** 增加函数调用开销（约 10-30 个 CPU 周期）；降低调用方的指令级并行（ILP）

仅在性能分析显示调度器抢占饥饿确实在阻塞其他 goroutine 时才使用 `//go:noinline`。不必要的 `//go:noinline` 指令会降低吞吐量和延迟表现。

## 反射与类型断言

**诊断：** 1- `go tool pprof`（CPU 分析）——查找 `reflect.Value.*`、`reflect.DeepEqual` 或 `fmt.Sprintf`（内部使用 reflect）出现在热路径中 2- `go test -bench` ——对比基于反射与类型化版本的基准测试；根据反射操作类型不同，预期 10-200 倍差异

- **热路径中的 `reflect`** ——因类型内省和装箱导致慢 10-100 倍。用泛型或类型化代码替代
- **`reflect.DeepEqual`** ——比类型化比较慢 50-200 倍。使用 `slices.Equal`、`maps.Equal`、`bytes.Equal`（Go 1.21+）
- **类型断言 vs 重复断言** ——类型开关在一次求值中完成分发：

```go
// Bad — 多次求值接口
if s, ok := v.(string); ok { return s }
if i, ok := v.(int); ok { return strconv.Itoa(i) }

// Good — 单次分发
switch v := v.(type) {
case string: return v
case int:    return strconv.Itoa(v)
}
```

## 单调时钟

**诊断：** 1- `go test -bench` ——对比 `time.Since(start)` 与 `time.Now().Sub(start)` 的基准测试；预期单调时钟避免墙钟系统调用带来的微小但一致的性能提升

`time.Since(start)` 使用单调时钟，不受墙钟调整（NTP、夏令时）影响，且略快：

```go
var appStart = time.Now() // 在程序启动时捕获单调时钟 + 墙钟时间

func myFunc() {
    // 比较持续时间，而非墙钟时间
    elapsed := time.Since(appStart)
    if elapsed > threshold { ... }
}