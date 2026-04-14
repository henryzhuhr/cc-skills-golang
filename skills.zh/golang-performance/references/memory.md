# 内存优化

在大多数 Go 程序中，减少分配是投资回报率最高的优化。每次分配最终都需要垃圾回收——减少分配次数和大小直接减少 GC 停顿和 CPU 开销。

## 分配模式

**诊断:** 1- `go tool pprof -alloc_objects`——按堆分配次数排序函数；预期热路径函数（请求处理器、序列化器）位于顶部，每次操作有数千次分配 2- `go build -gcflags="-m -m"`——详细的逃逸分析，显示变量逃逸的原因；查找你期望留在栈上的变量对应的 `"leaking param"`、`"too large for stack"` 或 `"captured by closure"` 3- `go test -bench -benchmem`——测量每次基准测试的 allocs/op 和 B/op；预期目标函数显示 >0 allocs/op 可被消除

### 通过 append(s[:0], ...) 复用切片

将长度重置为零但保留底层数组，将原本的新分配变为无操作：

```go
// 错误——分配新切片，旧的成为垃圾
mode = []T{item}

// 正确——复用现有底层数组（0 次分配）
mode = append(mode[:0], item)
```

### 直接索引 vs append

当输出大小等于输入大小时，使用 `make([]T, len(input))` 加直接赋值，而不是 `make([]T, 0, len(input))` 加 `append`。直接赋值避免每个元素的边界检查和长度递增：

```go
// 较慢——每个元素有 append 开销
result := make([]T, 0, len(input))
for i := range input { result = append(result, transform(input[i])) }

// 较快——直接赋值
result := make([]T, len(input))
for i := range input { result[i] = transform(input[i]) }
```

当结果可能更小（过滤）或提前错误返回可能丢弃部分结果时使用 append。

### 消除冗余的 map 查找

`for k := range m { use(m[k]) }` 每次迭代做两次查找。从 range 中捕获值：

```go
// 错误——每次迭代两次查找
for k := range in { result[k] = fn(in[k]) }

// 正确——单次查找
for k, v := range in { result[k] = fn(v) }
```

### Map 大小提示

`make(map[K]V)` 从小量桶开始，增长时重新哈希。提供大小提示避免重新哈希：

```go
m := make(map[string]int, len(items)) // 单次分配，无重新哈希
```

### 哨兵错误 vs fmt.Errorf

`fmt.Errorf` 每次调用都分配。对于热路径中的可预测错误，使用预分配的哨兵：

```go
var ErrNegative = errors.New("value is negative") // 只分配一次

func validate(x int) error {
    if x < 0 { return ErrNegative } // 零分配
    return nil
}
```

仅在需要动态上下文（字段名、值）时使用 `fmt.Errorf`。

### 接口装箱

通过 `any`/`interface{}` 传递具体类型会强制堆分配来装箱。在热路径中，使用类型化参数或泛型：

```go
// 错误——每个 int 都装箱，分配内存
func sum(values []any) int { ... }

// 正确——不装箱，不分配
func sum(values []int) int { ... }

// 正确——泛型，仍然不装箱
func sum[T ~int | ~int64](values []T) T { ... }
```

## 底层数组泄漏

**诊断:** 1- `go tool pprof -inuse_space`——显示当前存活的堆内存按分配位置；查找意外的大型存活对象（MB 级别）本应被 GC 回收——这是底层数组保留的信号 2- `go tool pprof -alloc_space`——显示随时间累积分配的字节数；查找产生远多于最终数据所持有字节的分配位置（例如 100MB 分配仅得到 16 字节结果）

### 切片重切片保留整个底层数组

大切片的小重切片会将整个原始数组保留在内存中：

```go
// 错误——保留整个 MB 级别的底层数组
func getHeader(data []byte) []byte { return data[:16] }

// 正确——独立副本，原始数据可被 GC
func getHeader(data []byte) []byte {
    header := make([]byte, 16)
    copy(header, data[:16])
    return header
}
```

### 子字符串内存泄漏

子字符串共享原始字符串的底层数组：

```go
// 错误——整个 longMsg 保留在内存中
func extractID(msg string) string { return msg[:8] }

// 正确——独立副本（Go 1.20+）
func extractID(msg string) string { return strings.Clone(msg[:8]) }
```

### Map 永不收缩

Go map 只增长不释放桶内存。曾经容纳数百万条目的 map 会永远保留其分配：

```go
// 定期重建以回收内存
func compact(old map[string]Data) map[string]Data {
    m := make(map[string]Data, len(old))
    for k, v := range old { m[k] = v }
    return m // 旧 map 符合 GC 条件
}
```

## 字符串和字节优化

**诊断:** 1- `go tool pprof -alloc_objects`——查找字符串/字节转换函数（`runtime.stringtoslicebyte`、`runtime.slicebytetostring`）作为顶级分配器 2- `go test -bench -benchmem`——测量 allocs/op；预期重复转换显示每次转换 1+ alloc/op，可通过缓存减少到零

**缓存字符串到字节的转换**——`string` 和 `[]byte` 之间转换每次都会分配副本。转换一次并复用结果。

**直接使用 `bytes` 包**——`bytes.Contains`、`bytes.HasPrefix`、`bytes.Split`、`bytes.ToUpper` 等在 `[]byte` 上操作，无需字符串转换。`bytes` 包镜像了 `strings` 的大部分功能。

## sync.Pool 热路径模式

**诊断:** 1- `go tool pprof -alloc_objects`——识别重复创建同一类型对象的热门分配位置（例如 `[]byte` 缓冲区、临时结构体）；预期一个位置每秒有数千次分配可被池化

`sync.Pool` 在 GC 周期之间回收对象，减少分配压力。用于热路径中频繁分配的短生命周期对象（HTTP 处理器、序列化、日志）：

```go
var bufPool = sync.Pool{
    New: func() any {
        buf := make([]byte, 0, 4096)
        return &buf
    },
}

func handleRequest(data []byte) []byte {
    bp := bufPool.Get().(*[]byte)
    buf := (*bp)[:0] // 重置长度，保留容量
    defer func() { *bp = buf; bufPool.Put(bp) }()

    // ... 将数据处理到 buf 中 ...

    result := make([]byte, len(buf))
    copy(result, buf) // 返回副本——buf 回到池中
    return result
}
```

**规则：**

- `Put()` 前重置状态——清除引用以避免在 GC 周期之间保留大型对象图
- 返回副本而非池化缓冲区——调用者不得持有对池化内存的引用
- 不要池化 >32KB 的对象——大分配绕过池的大小类别，GC 已能有效处理它们
- 不要池化不常使用的对象——当分配很少时，池的开销超过收益

→ 参见 `samber/cc-skills-golang@golang-concurrency` 技能了解 `sync.Pool` API 参考和基本使用模式。

## 内存布局

**诊断:** 1- `fieldalignment ./...`——检测有浪费填充字节的结构体；预期警告如 `"struct of size 40 could be 24"` 列出哪些结构体受益于重排序 2- `unsafe.Sizeof`/`Alignof`/`Offsetof`——测量精确字节大小和字段偏移量；用于在代码注释中确认和记录前后节省

### 结构体字段对齐

Go 在字段之间添加填充字节以满足对齐要求。按从大到小重排序字段：

```go
// 错误——24 字节（7 + 3 字节填充）
type Bad struct {
    a bool    // 1 字节 + 7 填充
    b int64   // 8 字节
    c bool    // 1 字节 + 3 填充
    d int32   // 4 字节
}

// 正确——16 字节（2 字节填充）
type Good struct {
    b int64   // 8 字节
    d int32   // 4 字节
    a bool    // 1 字节
    c bool    // 1 字节 + 2 填充
}
```

**对齐要求：** `bool`/`byte` = 1，`int16` = 2，`int32`/`float32` = 4，`int64`/`float64`/`string`/`[]T`/`*T` = 8。

**检查布局：** `unsafe.Sizeof(T{})`、`unsafe.Alignof(T{})`、`unsafe.Offsetof(T{}.field)`

### 结构体末尾的零大小字段

如果最后一个字段大小为零（`struct{}`），编译器会添加字大小的填充以防止指向该字段的指针与下一个内存块重叠：

```go
// 错误——16 字节（Value 占 8 + Flag 的 8 填充）
type Entry struct { Value int64; Flag struct{} }

// 正确——8 字节（Flag 占 0 + Value 占 8）
type Entry struct { Flag struct{}; Value int64 }
```

在结构体中使用 `struct{}` 字段很罕见，几乎无用。

### 大结构体使用指针接收器

值接收器在每次方法调用时复制整个结构体。对大于约 128 字节的结构体使用指针接收器。如果任何方法使用指针接收器，所有方法都应保持一致。

### 对大型频繁更新的结构体使用指针 map

map 的值不可寻址——你无法原地修改字段。对于需要频繁更新的大型结构体，`map[K]*V` 避免复制-修改-重新赋值模式：

```go
players := map[string]*Player{"alice": {Score: 100}}
players["alice"].Score += 10 // 直接修改，无需复制
```

权衡：每个指针是独立的堆分配，增加 GC 压力。对于小型、主要只读的结构体，`map[K]V`（值）更好。
