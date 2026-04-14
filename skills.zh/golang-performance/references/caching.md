# 缓存模式

最快的代码是不运行的代码。缓存预计算结果、去重并发请求和避免不必要的工作通常是最高杠杆的性能改进。

## 预编译模式缓存

**诊断:** 1- `go tool pprof`（CPU 分析）——查找 `regexp.Compile`、`regexp.MustCompile` 或 `template.Parse` 出现在热路径中；它们的存在意味着模式每次调用都重新编译而非编译一次 2- `go test -bench -benchmem`——基准测试每次调用编译 vs 缓存版本；预期 10-12 倍改进且编译步骤的 allocs/op 降至零

### 包级别的正则表达式

`regexp.Compile` 将模式解析为状态机——每次编译约 5,700ns。已编译 regexp 上的匹配操作花费约 450ns。每次调用编译浪费 10-12 倍：

```go
// 错误——每次调用都编译
func isValid(email string) bool {
    re := regexp.MustCompile(`^[a-z0-9._%+-]+@[a-z0-9.-]+\.[a-z]{2,}$`)
    return re.MatchString(email)
}

// 正确——编译一次，并发安全
var emailRegex = regexp.MustCompile(`^[a-z0-9._%+-]+@[a-z0-9.-]+\.[a-z]{2,}$`)

func isValid(email string) bool { return emailRegex.MatchString(email) }
```

注意：`regexp.MustCompile` 在无效模式时 panic——对包级别常量没问题（在启动时捕获）。对用户提供的模式使用 `regexp.Compile`。Go 的正则表达式使用线性时间匹配（无回溯）。

### 模板缓存

`template.Parse` 同样昂贵。在启动时解析一次：

```go
var reportTmpl = template.Must(template.ParseFiles("templates/report.html"))
```

### 预计算查找表

当计算是纯函数（相同输入 → 相同输出）且输入空间较小时，用数组查找替换计算：

```go
var hexDigit = [16]byte{'0','1','2','3','4','5','6','7','8','9','a','b','c','d','e','f'}

func byteToHex(b byte) (byte, byte) {
    return hexDigit[b>>4], hexDigit[b&0x0f] // 两次数组查找 vs 分支逻辑
}
```

如果表能放入 L1/L2 缓存，查找比即使简单的计算也更快。

## 请求级缓存

**诊断:** 1- `go tool pprof`（goroutine 分析）——查找许多 goroutine 阻塞在同一外部调用（HTTP 获取、DB 查询）；这表示缓存击穿，N 个 goroutine 同时未命中缓存 2- `fgprof`——显示 CPU 外等待时间；查找同一获取函数在许多 goroutine 中主导墙上时钟时间，确认重复的并发工作 3- `go tool pprof -alloc_objects`——检查缓存未命中处理是否大量分配；获取函数上的高分配计数确认击穿也在产生 GC 压力

### singleflight 防止缓存击穿

当缓存条目过期时，许多 goroutine 可能同时发现未命中并都请求相同的昂贵计算。`singleflight` 确保只有一个 goroutine 获取，其他等待：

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

    // 只有一个 goroutine 获取；其他阻塞在同一键上
    result, err, _ := sf.Do(city, func() (any, error) {
        data, err := fetchFromAPI(city)
        if err == nil { cache.Store(city, data) }
        return data, err
    })
    return result.(string), err
}
```

→ 参见 `samber/cc-skills-golang@golang-concurrency` 技能了解 `singleflight` API 细节和 `sync.Map` vs `RWMutex` 决策指导。→ **泛型替代：** 使用 `github.com/samber/go-singleflightx` 避免 interface{} 装箱开销；预期比标准库的 `singleflight.Group` 快 2-4 倍的结果检索。

### LRU 缓存

对于有淘汰的有界缓存，标准库的 `container/list` 可以工作但缓存局部性差（每个节点是独立的堆分配）。对于高性能 LRU：

- **`github.com/hashicorp/golang-lru`**——线程安全，简单的 API
- **`github.com/elastic/go-freelru`**——将哈希映射和环形缓冲区合并到连续内存中，比分片实现快约 37 倍

使用第三方缓存库时，请参考库的官方文档获取最新的 API 签名。

## 算法复杂度

**诊断:** 1- `go tool pprof`（CPU 分析）——查找包含嵌套循环或重复线性扫描的高累积时间函数；这些是算法复杂度瓶颈 2- `go test -bench`——用不同输入大小基准测试（100、1K、10K、100K）；如果时间按二次方增长（10 倍输入 → 100 倍时间），算法是 O(n²) 需要替换

在微优化之前，检查算法本身是不是瓶颈。O(n²) 算法的常数因子改进在规模上输给朴素的 O(n log n) 实现。

**Go 中常见的复杂度陷阱：**

| 模式 | 复杂度 | 修复 | 修复后复杂度 |
| --- | --- | --- | --- |
| 循环中的 `slices.Contains` | O(n·m) | 先构建 `map[T]struct{}`，然后查找 | O(n+m) |
| 嵌套循环匹配 | O(n²) | 用 map 索引，排序+二分搜索，或 `slices.BinarySearch` | O(n log n) 或 O(n) |
| 无预分配的重复 `append` | O(n²) 摊销复制 | `make([]T, 0, n)` | O(n) |
| 用 `+=` 连接字符串 | O(n²) 总复制 | `strings.Builder` | O(n) |
| 线性扫描查找最小/最大/去重 | O(n) 每次查询 | 排序一次，多次查询 | O(n log n) + 每次查询 O(log n) |

**先考虑 Big-O，再优化常数。** 10 倍常数因子改进有意义；但从 O(n²) 切换到 O(n) 意义更大。

## 工作避免

**诊断:** 1- `go tool pprof`（CPU 分析）——查找热路径中消耗 CPU 的线性扫描函数（`slices.Contains`、`slices.Index`）或迭代器链（`Filter`、`Map`） 2- `go test -bench`——基准测试当前方法 vs 基于 map 或提前返回的版本；预期成员测试 O(n) → O(1)，短路循环显著改进

### Map 查找 vs 切片扫描

`Contains(slice, element)` 是 O(n)。Map 查找是 O(1)。当对同一集合做多次成员测试时，构建一次 map：

```go
// 错误——O(n*m)，每次元素检查 Contains
for _, item := range subset {
    if !Contains(collection, item) { return false } // 每次检查 O(n)
}

// 正确——O(n+m)，构建一次 map，O(1) 查找
seen := make(map[T]struct{}, len(collection))
for _, item := range collection { seen[item] = struct{}{} }
for _, item := range subset {
    if _, ok := seen[item]; !ok { return false }
}
```

对集合 map 使用 `struct{}`（0 字节）而非 `bool`（1 字节）。

### 提前返回和短路循环

在知道答案时立即返回。在 1000 次迭代的第 3 次找到目标可节省 997 次迭代：

```go
// 错误——始终迭代完整集合
found := false
for _, item := range collection {
    if item == target { found = true }
}
return found

// 正确——首次匹配即返回
for i := range collection {
    if collection[i] == target { return true }
}
return false
```

### 避免迭代器链

链式迭代器操作（`Filter → Map → First`）创建闭包和中间机制。直接循环更简单更快：

```go
// 错误——创建 2 个带闭包的迭代器
result, ok := First(Filter(collection, predicate))

// 正确——单次遍历，提前返回，无闭包
for i := range collection {
    if predicate(collection[i]) { return collection[i], true }
}
```

### 用直接循环替换间接函数调用

当函数包装另一个函数时（例如 `FromSlicePtr` 调用带闭包的 `Map`），闭包间接性阻止内联。用直接循环替换：

```go
// 错误——Map() 带闭包，每个元素函数调用开销
func FromSlicePtr(items []*T) []T {
    return Map(items, func(p *T) T { return *p })
}

// 正确——直接循环，可内联，时间减少 13% 到 17%
func FromSlicePtr(items []*T) []T {
    result := make([]T, len(items))
    for i := range items { result[i] = *items[i] }
    return result
}
```
