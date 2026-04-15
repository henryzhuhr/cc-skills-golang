# 缓存模式

最快的代码是不执行的代码。缓存预先计算的结果、去重并发请求以及避免不必要的工作，通常是最高杠杆的性能优化手段。

## 编译模式缓存

**Diagnose:** 1- `go tool pprof` (CPU profile) — 查看热路径中是否出现 `regexp.Compile`、`regexp.MustCompile` 或 `template.Parse`；它们的出现意味着模式在每次调用时都被重新编译，而非仅编译一次 2- `go test -bench -benchmem` — 对逐次编译与缓存版本进行基准测试；预期有 10-12 倍的性能提升，且编译步骤的 allocs/op 降至零

### 包级别的正则表达式

`regexp.Compile` 将模式解析为状态机 — 每次编译约需 ~5,700ns。在已编译的正则表达式上执行匹配操作仅需 ~450ns。逐次编译会浪费 10-12 倍的性能：

```go
// Bad — compiled on every call
func isValid(email string) bool {
    re := regexp.MustCompile(`^[a-z0-9._%+-]+@[a-z0-9.-]+\.[a-z]{2,}$`)
    return re.MatchString(email)
}

// Good — compiled once, safe for concurrent use
var emailRegex = regexp.MustCompile(`^[a-z0-9._%+-]+@[a-z0-9.-]+\.[a-z]{2,}$`)

func isValid(email string) bool { return emailRegex.MatchString(email) }
```

注意：`regexp.MustCompile` 在模式无效时会 panic — 这对于包级别常量来说是可接受的（会在启动时被发现）。对于用户提供的模式，使用 `regexp.Compile`。Go 的正则表达式使用线性时间匹配（无回溯）。

### 模板缓存

`template.Parse` 同样开销很大。在启动时解析一次：

```go
var reportTmpl = template.Must(template.ParseFiles("templates/report.html"))
```

### 预计算查找表

当计算是纯函数（相同输入 → 相同输出）且输入空间较小时，用数组查找替代计算：

```go
var hexDigit = [16]byte{'0','1','2','3','4','5','6','7','8','9','a','b','c','d','e','f'}

func byteToHex(b byte) (byte, byte) {
    return hexDigit[b>>4], hexDigit[b&0x0f] // 两次数组查找，替代分支逻辑
}
```

如果表能放入 L1/L2 缓存，查找甚至比简单计算更快。

## 请求级缓存

**Diagnose:** 1- `go tool pprof` (goroutine profile) — 查看是否有大量 goroutine 阻塞在同一个外部调用上（HTTP 请求、数据库查询）；这表明发生了缓存击穿（cache stampede），即 N 个 goroutine 同时 miss 缓存 2- `fgprof` — 显示离 CPU 等待时间；查看同一个 fetch 函数是否在多个 goroutine 的挂钟时间中占据主导，确认存在重复的并发工作 3- `go tool pprof -alloc_objects` — 检查缓存 miss 处理是否大量分配内存；fetch 函数的高分配次数表明缓存击穿同时也产生了 GC 压力

### 使用 singleflight 防止缓存击穿

当缓存条目过期时，许多 goroutine 可能同时发现 miss 并都请求同一个开销很大的计算。`singleflight` 确保只有一个 goroutine 执行 fetch，其他 goroutine 等待：

```go
import "golang.org/x/sync/singleflight"

var (
    cache sync.Map
    sf    singleflight.Group
)

func GetWeather(city string) (string, error) {
    if val, ok := cache.Load(city); ok {
        return val.(string), nil
    }

    // 只有一个 goroutine 执行 fetch；其他 goroutine 在同一个 key 上阻塞
    result, err, _ := sf.Do(city, func() (any, error) {
        data, err := fetchFromAPI(city)
        if err == nil { cache.Store(city, data) }
        return data, err
    })
    return result.(string), err
}
```

→ 参见 `samber/cc-skills-golang@golang-concurrency` skill，了解 `singleflight` API 详情以及 `sync.Map` 与 `RWMutex` 的选择指导。 → **泛型替代方案：** 使用 `github.com/samber/go-singleflightx` 避免 `interface{}` 装箱开销；与标准库的 `singleflight.Group` 相比，结果检索速度预期提升 2-4 倍。

### LRU 缓存

对于带淘汰机制的有界缓存，标准库的 `container/list` 可以使用，但缓存局部性较差（每个节点都是独立的堆分配）。对于高性能 LRU：

- **`github.com/hashicorp/golang-lru`** — 线程安全，API 简单
- **`github.com/elastic/go-freelru`** — 将哈希表和环形缓冲区合并为连续内存，比分片实现快约 37 倍

使用第三方缓存库时，请参考该库的官方文档获取最新的 API 签名。

## 算法复杂度

**Diagnose:** 1- `go tool pprof` (CPU profile) — 查看包含嵌套循环或重复线性扫描且累计时间较高的函数；这些是算法复杂度的瓶颈 2- `go test -bench` — 用不同输入规模（100、1K、10K、100K）进行基准测试；如果时间呈二次方增长（10 倍输入 → 100 倍时间），则算法为 O(n²)，需要替换

在进行微观优化之前，先确认算法本身不是瓶颈。对 O(n²) 算法做常数因子优化，在规模下仍会败给朴素的 O(n log n) 实现。

**Go 中常见的复杂度陷阱：**

| 模式 | 复杂度 | 修复方案 | 修复后复杂度 |
| --- | --- | --- | --- |
| 循环中使用 `slices.Contains` | O(n·m) | 先构建 `map[T]struct{}`，再查找 | O(n+m) |
| 嵌套循环做匹配 | O(n²) | 用 map 建索引、排序+二分查找，或 `slices.BinarySearch` | O(n log n) 或 O(n) |
| 重复 `append` 未预分配 | O(n²) 摊销复制 | `make([]T, 0, n)` | O(n) |
| 使用 `+=` 拼接字符串 | O(n²) 总复制 | `strings.Builder` | O(n) |
| 线性扫描查找最小值/最大值/去重 | 每次查询 O(n) | 排序一次，多次查询 | O(n log n) + 每次查询 O(log n) |

**先考虑大 O，再优化常数。** 10 倍的常数因子改进有意义，但从 O(n²) 切换到 O(n) 的意义更大。

## 避免无效工作

**Diagnose:** 1- `go tool pprof` (CPU profile) — 查看热路径中是否有线性扫描函数（`slices.Contains`、`slices.Index`）或迭代器链（`Filter`、`Map`）消耗 CPU 2- `go test -bench` — 将当前方法与基于 map 或提前返回的版本进行基准对比；成员测试预期从 O(n) → O(1)，短路循环有显著改进

### 用 map 查找替代切片扫描

`Contains(slice, element)` 是 O(n)。map 查找是 O(1)。当对同一个集合进行多次成员测试时，先构建一次 map：

```go
// Bad — O(n*m)，每次检查 Contains
for _, item := range subset {
    if !Contains(collection, item) { return false } // 每次检查 O(n)
}

// Good — O(n+m)，构建一次 map，O(1) 查找
seen := make(map[T]struct{}, len(collection))
for _, item := range collection { seen[item] = struct{}{} }
for _, item := range subset {
    if _, ok := seen[item]; !ok { return false }
}
```

对于集合 map，使用 `struct{}`（0 字节）而非 `bool`（1 字节）。

### 提前返回与短路循环

当答案已知时立即返回。在 1000 次迭代的第 3 次就找到目标，可以节省 997 次迭代：

```go
// Bad — 总是遍历整个集合
found := false
for _, item := range collection {
    if item == target { found = true }
}
return found

// Good — 首次匹配即返回
for i := range collection {
    if collection[i] == target { return true }
}
return false
```

### 避免迭代器链

链式迭代器操作（`Filter → Map → First`）会创建闭包和中间组件。直接循环更简单也更快：

```go
// Bad — 创建 2 个带闭包的迭代器
result, ok := First(Filter(collection, predicate))

// Good — 单次遍历，提前返回，无闭包
for i := range collection {
    if predicate(collection[i]) { return collection[i], true }
}
```

### 用直接循环替代间接函数调用

当一个函数包装另一个函数时（例如 `FromSlicePtr` 用闭包调用 `Map`），闭包间接性会阻止内联优化。用直接循环替代：

```go
// Bad — Map() 带闭包，每个元素有函数调用开销
func FromSlicePtr(items []*T) []T {
    return Map(items, func(p *T) T { return *p })
}

// Good — 直接循环，可内联，耗时降低 13% 到 17%
func FromSlicePtr(items []*T) []T {
    result := make([]T, len(items))
    for i := range items { result[i] = *items[i] }
    return result
}