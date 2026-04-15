# 内存优化

在大多数 Go 程序中，减少分配是投资回报率最高的单项优化。每次分配最终都需要垃圾回收——减少分配次数和大小可以直接降低 GC 停顿和 CPU 开销。

## 分配模式

**Diagnose:** 1- `go tool pprof -alloc_objects` — 按堆分配次数对函数排名；热路径函数（请求处理程序、序列化器）通常位于顶部，每次操作有数千次分配 2- `go build -gcflags="-m -m"` — 详细的逃逸分析，展示变量 _为何_ 逃逸；查找你预期应留在栈上的变量出现 `"leaking param"`、`"too large for stack"` 或 `"captured by closure"` 3- `go test -bench -benchmem` — 测量每次基准测试的 allocs/op 和 B/op；目标函数应显示可消除的 >0 allocs/op

### 通过 append(s[:0], ...) 复用切片

将长度重置为零会保留底层数组，将原本的新分配变为无操作：

```go
// ✗ Bad — 分配新切片，旧切片成为垃圾
mode = []T{item}

// ✓ Good — 复用现有底层数组（0 次分配）
mode = append(mode[:0], item)
```

### 直接索引 vs append

当输出大小等于输入大小时，使用 `make([]T, len(input))` 配合直接赋值，而非 `make([]T, 0, len(input))` 配合 `append`。直接赋值避免了逐元素的边界检查和长度递增：

```go
// 较慢 — 每个元素都有 append 开销
result := make([]T, 0, len(input))
for i := range input { result = append(result, transform(input[i])) }

// 较快 — 直接赋值
result := make([]T, len(input))
for i := range input { result[i] = transform(input[i]) }
```

当结果可能更小（过滤场景）或早期错误返回可能丢弃部分结果时，使用 append。

### 消除冗余的 map 查找

`for k := range m { use(m[k]) }` 每次迭代做了两次查找。直接从 range 中捕获值：

```go
// ✗ Bad — 每次迭代两次查找
for k := range in { result[k] = fn(in[k]) }

// ✓ Good — 单次查找
for k, v := range in { result[k] = fn(v) }
```

### Map 大小提示

`make(map[K]V)` 初始只有少量桶，随着增长会重新哈希。提供大小提示可避免重新哈希：

```go
m := make(map[string]int, len(items)) // 一次分配，无需重新哈希
```

### 哨兵错误 vs fmt.Errorf

`fmt.Errorf` 每次调用都会分配。对于热路径中可预期的错误，使用预分配的哨兵：

```go
var ErrNegative = errors.New("value is negative") // 仅分配一次

func validate(x int) error {
    if x < 0 { return ErrNegative } // 零分配
    return nil
}
```

仅在需要动态上下文（字段名、值）时使用 `fmt.Errorf`。

### 接口装箱

通过 `any`/`interface{}` 传递具体类型会强制堆分配以进行装箱。在热路径中，使用类型化参数或泛型：

```go
// ✗ Bad — 对每个 int 装箱，产生分配
func sum(values []any) int { ... }

// ✓ Good — 无装箱，无分配
func sum(values []int) int { ... }

// ✓ Good — 泛型，仍无装箱
func sum[T ~int | ~int64](values []T) T { ... }
```

## 底层数组泄漏

**Diagnose:** 1- `go tool pprof -inuse_space` — 显示按分配站点分类的当前存活堆内存；查找不应存在却未被 GC 的异常大存活对象（MB 级别）——这是底层数组被保留的迹象 2- `go tool pprof -alloc_space` — 显示随时间累积的分配字节数；查找产生远多于最终持有数据的分配站点（例如为 16 字节结果分配了 100MB）

### 切片重切片会保留整个底层数组

对大切片做小范围重切片会使整个原始数组保留在内存中：

```go
// ✗ Bad — 保留整个 MB 级别的底层数组
func getHeader(data []byte) []byte { return data[:16] }

// ✓ Good — 独立副本，原始数据可被 GC
func getHeader(data []byte) []byte {
    header := make([]byte, 16)
    copy(header, data[:16])
    return header
}
```

### 子字符串内存泄漏

子字符串与原始字符串共享底层数组：

```go
// ✗ Bad — 整个 longMsg 都保留在内存中
func extractID(msg string) string { return msg[:8] }

// ✓ Good — 独立副本（Go 1.20+）
func extractID(msg string) string { return strings.Clone(msg[:8]) }
```

### Map 永远不会收缩

Go 的 map 只增不减，删除条目时不会释放桶内存。一个曾持有数百万条目的 map 会永久保留其分配：

```go
// 定期重建以回收内存
func compact(old map[string]Data) map[string]Data {
    m := make(map[string]Data, len(old))
    for k, v := range old { m[k] = v }
    return m // 旧 map 变为可被 GC 回收
}
```

## 字符串和字节优化

**Diagnose:** 1- `go tool pprof -alloc_objects` — 查找字符串/字节转换函数（`runtime.stringtoslicebyte`、`runtime.slicebytetostring`）作为顶级分配器出现 2- `go test -bench -benchmem` — 测量 allocs/op；重复转换应显示每次转换 1+ alloc/op，可通过缓存降为零

**缓存 string 到 []byte 的转换** — `string` 和 `[]byte` 之间的转换每次都分配副本。转换一次并复用结果。

**直接使用 `bytes` 包** — `bytes.Contains`、`bytes.HasPrefix`、`bytes.Split`、`bytes.ToUpper` 等直接在 `[]byte` 上操作，无需字符串转换。`bytes` 包提供了与 `strings` 包大多数函数对应的功能。

## sync.Pool 热路径模式

**Diagnose:** 1- `go tool pprof -alloc_objects` — 识别反复创建同类型对象的热分配站点（例如 `[]byte` 缓冲区、临时结构体）；期望找到一个每秒数千次分配、可通过池化优化的站点

`sync.Pool` 在 GC 周期之间回收对象，降低分配压力。用于热路径中频繁分配的短生命周期对象（HTTP 处理程序、序列化、日志记录）：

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
    copy(result, buf) // 返回副本 — buf 回到池中
    return result
}
```

**规则：**

- 在 `Put()` 之前重置状态 — 清除引用以避免在 GC 周期之间保留大型对象图
- 返回副本，而非池化缓冲区 — 调用方不应持有池化内存的引用
- 不要池化 >32KB 的对象 — 大型分配绕过池的大小类别，且 GC 已能高效处理
- 不要池化不常使用的对象 — 当分配很少时，池的开销超过收益

→ 参见 `samber/cc-skills-golang@golang-concurrency` 技能获取 `sync.Pool` API 参考和基本用法模式。

## 内存布局

**Diagnose:** 1- `fieldalignment ./...` — 检测存在浪费的填充字节的结构体；期望出现类似 `"struct of size 40 could be 24"` 的警告，列出哪些结构体可通过重排序获益 2- `unsafe.Sizeof`/`Alignof`/`Offsetof` — 测量精确的字节大小和字段偏移；用于在重构前后确认节省量并将其记录在代码注释中

### 结构体字段对齐

Go 会在字段之间添加填充字节以满足对齐要求。将字段按从大到小重新排序：

```go
// ✗ Bad — 24 字节（7 + 3 字节填充）
type Bad struct {
    a bool    // 1 字节 + 7 填充
    b int64   // 8 字节
    c bool    // 1 字节 + 3 填充
    d int32   // 4 字节
}

// ✓ Good — 16 字节（2 字节填充）
type Good struct {
    b int64   // 8 字节
    d int32   // 4 字节
    a bool    // 1 字节
    c bool    // 1 字节 + 2 填充
}
```

**对齐要求：** `bool`/`byte` = 1，`int16` = 2，`int32`/`float32` = 4，`int64`/`float64`/`string`/`[]T`/`*T` = 8。

**检查布局：** `unsafe.Sizeof(T{})`、`unsafe.Alignof(T{})`、`unsafe.Offsetof(T{}.field)`

### 零大小字段放在结构体末尾

如果最后一个字段大小为零（`struct{}`），编译器会添加字长填充，以防止指向该字段的指针与下一个内存块重叠：

```go
// ✗ Bad — 16 字节（Value 占 8 + Flag 填充 8）
type Entry struct { Value int64; Flag struct{} }

// ✓ Good — 8 字节（Flag 占 0 + Value 占 8）
type Entry struct { Flag struct{}; Value int64 }
```

在结构体中使用 `struct{}` 字段的情况很罕见，且几乎没什么用处。

### 大型结构体使用指针接收者

值接收者会在每次方法调用时复制整个结构体。对于大于约 128 字节的结构体，使用指针接收者。如果有任何方法使用了指针接收者，为保持一致性，所有方法都应如此。

### 大型且频繁更新的结构体使用指针 Map

Map 的值不可寻址——你无法就地修改字段。对于需要频繁更新的大型结构体，`map[K]*V` 避免了复制-修改-重新赋值的模式：

```go
players := map[string]*Player{"alice": {Score: 100}}
players["alice"].Score += 10 // 直接修改，无需复制
```

权衡：每个指针都是独立的堆分配，会增加 GC 压力。对于较小且主要只读的结构体，`map[K]V`（值类型）更好。
