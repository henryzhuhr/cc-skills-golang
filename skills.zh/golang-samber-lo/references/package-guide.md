# 包指南

samber/lo 提供五个包。每个包服务于不同的性能/人体工程学权衡。

## 导入路径和别名

```go
import (
    "github.com/samber/lo"            // lo  — 核心，不可变
    "github.com/samber/lo/parallel"    // lop — 并发转换
    "github.com/samber/lo/mutable"     // lom — 原地变异
    "github.com/samber/lo/it"          // loi — 惰性迭代器（Go 1.23+）
    "github.com/samber/lo/exp/simd"    // 实验性 SIMD
)
```

## `lo` — 核心（不可变）

默认包。300+ 函数，返回新集合而不修改输入。

**心智模型：** 类似 JavaScript 的 `Array.prototype.map/filter/reduce` 的函数式转换，但通过泛型实现类型安全。

**特性：**

- 每个函数都分配新的结果切片/映射 — 输入永远不会被修改
- 在转换运行时，输入可安全地供并发读取
- 可组合：一个函数的输出直接作为下一个函数的输入

**使用场景：** 始终从这里开始。仅在性能分析揭示可测量的瓶颈时才转向其他包。

```go
// 不可变 — users 切片保持不变
active := lo.Filter(users, func(u User, _ int) bool {
    return u.Active
})
```

## `lo/parallel`（lop）— 并发转换

核心函数的并行变体。每个元素在独立的协程中处理，自带自动工作池。

**可用函数：** `Map`、`ForEach`、`Times`、`GroupBy`、`PartitionBy`

**特性：**

- 尽管并发执行，结果仍保持原始顺序
- 内部协程池管理并发（不通过 API 配置 — 每个元素一个协程）
- 通过 `sync.WaitGroup` 同步

**使用场景：**

- 大型数据集（~1000+ 项）的 CPU 密集型转换
- 转换函数开销较大（解析、哈希、计算）
- 必须保持顺序

**不要使用的场景：**

- 小型数据集（<100 项） — 协程创建开销超过收益
- I/O 密集型工作（HTTP 调用、数据库查询） — 改用带上下文取消的 `errgroup`
- 转换函数是简单的字段访问或类型转换 — `lo.Map` 更快

```go
// CPU 密集型：并行解析 10k 个 JSON 文档
parsed := lop.Map(rawDocs, func(doc []byte, _ int) *Document {
    return parseDocument(doc) // 开销较大的操作
})
```

**诊断：** `go tool pprof -cpu` — 如果转换函数在 CPU 分析中占主导地位且数据集较大，`lop` 会有帮助。

## `lo/mutable`（lom）— 原地变异

直接修改原始切片。零分配开销。

**可用函数：** `Filter`、`Map`、`Shuffle`、`Reverse`、`Replace`

**特性：**

- 修改输入切片 — 调用方必须预期副作用
- `lom.Filter` 缩短切片（原地移除不匹配的元素）
- `lom.Map` 原地转换元素（保持长度不变）
- `Shuffle` 使用 Fisher-Yates 算法
- 对源切片的并发访问不安全

**使用场景：**

- `go tool pprof -alloc_objects` 确认 `lo.Filter`/`lo.Map` 存在分配压力
- 处理非常大的切片，GC 压力可测量
- 你明确想修改源数据且不再需要原始数据

**不要使用的场景：**

- 多个协程读取同一切片
- 转换后需要原始数据
- 代码可读性比微优化更重要

```go
// 原地过滤 — 直接修改 'items'
items = lom.Filter(items, func(item Item, _ int) bool {
    return item.Price > 0
})
```

**诊断：** 1- `go tool pprof -alloc_objects` — 找出哪些 `lo.*` 调用分配最多 2- `go build -gcflags="-m"` — 检查结果切片是否逃逸到堆

## `lo/it`（loi）— 惰性迭代器

Go 1.23+ 迭代器支持，惰性求值。转换延迟到消费时执行 — 不分配中间切片。

**特性：**

- 使用 `range`-over-func（Go 1.23+）
- 可组合管道：`loi.Map` → `loi.Filter` → `loi.Take` 作为单次遍历运行
- 管道阶段之间无中间切片分配
- 模块：`channel`、`find`、`intersect`、`map`、`math`、`seq`、`string`、`tuples`、`type_manipulation`

**使用场景：**

- 对大数据集链式调用 3+ 个转换 — 消除中间分配
- 处理只需要子集的序列（惰性 `Take`/`TakeWhile`）
- 使用 range-over-func 构建可组合管道

**不要使用的场景：**

- Go 版本 < 1.23
- 简单的单步转换 — `lo.Map` 更清晰且开销可忽略
- 需要对中间结果进行随机访问

```go
// 惰性管道 — 不分配中间切片
for name := range loi.Map(
    loi.Filter(users, func(u User) bool { return u.Active }),
    func(u User) string { return u.Name },
) {
    fmt.Println(name)
}
```

## `lo/exp/simd` — 实验性 SIMD

SIMD（单指令多数据）优化的数值类型操作，适用于 amd64。

**使用场景：** 基准测试确认瓶颈后的批量数值操作。非常专业化。

**警告：** 此包是实验性的。API 可能在次要版本间破坏。不受 semver 稳定性保证保护。未固定版本前不要在生产中使用。

## 决策流程图

```
从 lo.Map/Filter/Reduce 开始（不可变、安全）
  │
  ├─ 性能分析器显示分配压力？
  │    └─ 是 → 将特定调用切换到 lom（可变）
  │
  ├─ 性能分析器显示 CPU 密集型转换较慢？
  │    └─ 是 + 大数据集 → 切换到 lop（并行）
  │
  ├─ 链式调用 3+ 个转换且有中间分配？
  │    └─ 是 + Go 1.23+ → 切换到 loi（惰性迭代器）
  │
  └─ 需要对无限事件进行响应式/流式处理？
       └─ 是 → 改用 samber/ro（不同的库）
```

## 对比表

| 方面 | `lo` | `lop` | `lom` | `loi` | `simd` |
| --- | --- | --- | --- | --- | --- |
| 分配 | 新切片/映射 | 新切片/映射 | 零（原地） | 零（惰性） | 视情况而定 |
| 协程 | 无 | 每个元素 1 个 | 无 | 无 | 无 |
| 保持顺序 | 是 | 是 | 是 | 是 | 是 |
| 修改输入 | 否 | 否 | 是 | 否 | 视情况而定 |
| 并发安全 | 读安全 | 读安全 | 不安全 | 读安全 | 视情况而定 |
| API 稳定性 | 稳定 | 稳定 | 稳定 | 稳定 | 实验性 |
| Go 版本 | 1.18+ | 1.18+ | 1.18+ | 1.23+ | 1.25+ |
