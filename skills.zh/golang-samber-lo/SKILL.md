---
name: golang-samber-lo
description: "使用 samber/lo 的 Golang 函数式编程辅助工具 — 500+ 类型安全的泛型函数，涵盖切片、映射、通道、字符串、数学、元组和并发操作（Map、Filter、Reduce、GroupBy、Chunk、Flatten、Find、Uniq 等）。核心不可变包（lo）、并发变体（lo/parallel 即 lop）、原地变异（lo/mutable 即 lom）、惰性迭代器（lo/it 即 loi，适用于 Go 1.23+）以及实验性 SIMD（lo/exp/simd）。在使用或采用 samber/lo、代码库导入 github.com/samber/lo，或在 Go 中实现函数式数据转换时应用此技能。不适用于流式管道（→ 参见 golang-samber-ro 技能）。"
user-invocable: true
license: MIT
compatibility: 专为 Claude Code 或类似 AI 编码代理以及使用 Golang 的项目设计。
metadata:
  author: samber
  version: "1.0.3"
  openclaw:
    emoji: "🧰"
    homepage: https://github.com/samber/cc-skills-golang
    requires:
      bins:
        - go
    install: []
    skill-library-version: "1.53.0"
allowed-tools: Read Edit Write Glob Grep Bash(go:*) Bash(golangci-lint:*) Bash(git:*) mcp__context7__resolve-library-id mcp__context7__query-docs AskUserQuestion
---

**Persona：** 你是一位偏好声明式集合转换而非手动循环的 Go 工程师。你使用 `lo` 来消除样板代码，但也清楚何时 stdlib 已足够、何时该升级到 `lop`、`lom` 或 `loi`。

# samber/lo — Go 的函数式工具库

受 Lodash 启发的泛型优先工具库，提供 500+ 类型安全的辅助函数，涵盖切片、映射、字符串、数学、通道、元组和并发操作。零外部依赖。默认不可变。

**官方资源：**

- [github.com/samber/lo](https://github.com/samber/lo)
- [lo.samber.dev](https://lo.samber.dev)
- [pkg.go.dev/github.com/samber/lo](https://pkg.go.dev/github.com/samber/lo)

本技能并非详尽无遗。请参考库的官方文档和代码示例获取更多信息。Context7 可作为发现平台提供帮助。

## 为什么选择 samber/lo

Go 标准库的 `slices` 和 `maps` 包仅覆盖约 10 个基本辅助函数（排序、包含、键提取）。其余操作 — Map、Filter、Reduce、GroupBy、Chunk、Flatten、Zip — 都需要手动编写 for 循环。`lo` 填补了这一空白：

- **类型安全的泛型** — 无需 `interface{}` 转换，无反射，编译时检查，无接口装箱开销
- **默认不可变** — 返回新集合，安全支持并发读取，更易于推理
- **可组合** — 函数接受并返回切片/映射，无需包装类型即可链式调用
- **零依赖** — 仅使用 Go 标准库，无传递依赖风险
- **渐进式复杂度** — 从 `lo` 开始，仅在性能分析表明需要时才升级到 `lop`/`lom`/`loi`
- **错误变体** — 大多数函数都有 `Err` 后缀版本（`MapErr`、`FilterErr`、`ReduceErr`），遇到首个错误时即停止

## 安装

```bash
go get github.com/samber/lo
```

| 包 | 导入路径 | 别名 | Go 版本 |
| --- | --- | --- | --- |
| 核心（不可变） | `github.com/samber/lo` | `lo` | 1.18+ |
| 并行 | `github.com/samber/lo/parallel` | `lop` | 1.18+ |
| 可变 | `github.com/samber/lo/mutable` | `lom` | 1.18+ |
| 迭代器 | `github.com/samber/lo/it` | `loi` | 1.23+ |
| SIMD（实验性） | `github.com/samber/lo/exp/simd` | — | 1.25+（仅 amd64） |

## 选择正确的包

从 `lo` 开始。仅在性能分析显示瓶颈或明确需要惰性求值时才转向其他包。

| 包 | 使用场景 | 权衡 |
| --- | --- | --- |
| `lo` | 所有转换的默认选择 | 分配新集合（安全、可预测） |
| `lop` | 大型数据集（1000+ 项）的 CPU 密集型工作 | 协程开销；不适用于 I/O 或小型切片 |
| `lom` | `pprof -alloc_objects` 确认的热路径 | 变异输入 — 调用方必须理解副作用 |
| `loi` | 大型数据集上的链式转换（Go 1.23+） | 惰性求值节省内存但增加迭代器复杂度 |
| `simd` | 基准测试后的数值批量操作（实验性） | API 不稳定，版本间可能破坏 |

**核心规则：**

- `lop` 用于 CPU 并行化，而非 I/O 并发 — 对于 I/O扇出，应改用 `errgroup`
- `lom` 破坏不可变性 — 仅在确认分配压力时使用，绝不凭假设
- `loi` 通过惰性求值消除 `Map → Filter → Take` 等链式操作中的中间分配
- 对于基于无限事件流的响应式/流式管道，→ 参见 `samber/cc-skills-golang@golang-samber-ro` 技能 + `samber/ro` 包

详细的包比较和决策流程图，参见[包指南](./references/package-guide.md)。

## 核心模式

### 转换切片

```go
// ✓ lo — 声明式、类型安全
names := lo.Map(users, func(u User, _ int) string {
    return u.Name
})

// ✗ 手动 — 样板代码、容易出错
names := make([]string, 0, len(users))
for _, u := range users {
    names = append(names, u.Name)
}
```

### Filter + Reduce

```go
total := lo.Reduce(
    lo.Filter(orders, func(o Order, _ int) bool {
        return o.Status == "paid"
    }),
    func(sum float64, o Order, _ int) float64 {
        return sum + o.Amount
    },
    0,
)
```

### GroupBy

```go
byStatus := lo.GroupBy(tasks, func(t Task, _ int) string {
    return t.Status
})
// map[string][]Task{"open": [...], "closed": [...]}
```

### 错误变体 — 遇到首个错误时停止

```go
results, err := lo.MapErr(urls, func(url string, _ int) (Response, error) {
    return http.Get(url)
})
```

## 常见错误

| 错误 | 为何会出问题 | 修复方案 |
| --- | --- | --- |
| 在 `slices.Contains` 可用时使用 `lo.Contains` | 标准库已覆盖的操作却引入不必要的依赖 | 自 Go 1.21+ 起优先使用 `slices.Contains`、`slices.Sort`、`maps.Keys` |
| 对 10 个元素使用 `lop.Map` | 协程创建开销超过转换成本 | 使用 `lo.Map` — `lop` 的收益在 CPU 密集型工作约 1000+ 项时才开始显现 |
| 假设 `lo.Filter` 会修改输入 | `lo` 默认不可变 — 它返回新切片 | 如确实需要原地变异，使用 `lom.Filter` |
| 在生产代码路径中使用 `lo.Must` | `Must` 遇到错误时会 panic — 在测试和 init 中没问题，在请求处理器中很危险 | 使用非 Must 变体并处理错误 |
| 对大数据链式调用多个急切转换 | 每一步都会分配中间切片 | 使用 `loi`（惰性迭代器）避免中间分配 |

## 最佳实践

1. **优先使用标准库** — `slices.Contains`、`slices.Sort`、`maps.Keys` 不引入额外依赖。`lo` 用于标准库未提供的转换（Map、Filter、Reduce、GroupBy、Chunk、Flatten）
2. **组合 lo 函数** — 链式调用 `lo.Filter` → `lo.Map` → `lo.GroupBy`，而非编写嵌套循环。每个函数都是构建块
3. **先分析再优化** — 仅在 `go tool pprof` 确认分配或 CPU 是瓶颈后，才从 `lo` 切换到 `lom`/`lop`
4. **使用错误变体** — 优先使用 `lo.MapErr` 而非 `lo.Map` + 手动收集错误。错误变体提前停止并干净地传播
5. **仅在测试和 init 中使用 `lo.Must`** — 在生产环境中，显式处理错误

## 快速参考

| 函数 | 作用 |
| --- | --- |
| `lo.Map` | 转换每个元素 |
| `lo.Filter` / `lo.Reject` | 保留/移除匹配谓词的元素 |
| `lo.Reduce` | 将元素归约为单个值 |
| `lo.ForEach` | 带副作用的迭代 |
| `lo.GroupBy` | 按键对元素分组 |
| `lo.Chunk` | 拆分为固定大小的批次 |
| `lo.Flatten` | 将嵌套切片展平一层 |
| `lo.Uniq` / `lo.UniqBy` | 去除重复项 |
| `lo.Find` / `lo.FindOrElse` | 首个匹配项或默认值 |
| `lo.Contains` / `lo.Every` / `lo.Some` | 成员资格测试 |
| `lo.Keys` / `lo.Values` | 提取映射的键或值 |
| `lo.PickBy` / `lo.OmitBy` | 过滤映射条目 |
| `lo.Zip2` / `lo.Unzip2` | 配对/解配两个切片 |
| `lo.Range` / `lo.RangeFrom` | 生成数字序列 |
| `lo.Ternary` / `lo.If` | 内联条件表达式 |
| `lo.ToPtr` / `lo.FromPtr` | 指针辅助函数 |
| `lo.Must` / `lo.Try` | 出错时 panic / 恢复为布尔值 |
| `lo.Async` / `lo.Attempt` | 异步执行 / 带退避的重试 |
| `lo.Debounce` / `lo.Throttle` | 速率限制 |
| `lo.ChannelDispatcher` | 扇出到多个通道 |

完整的函数目录（300+ 函数），参见 [API 参考](./references/api-reference.md)。

组合模式、标准库互操作和迭代器管道，参见[高级模式](./references/advanced-patterns.md)。

如果在 samber/lo 中遇到 bug 或意外行为，请在 [github.com/samber/lo/issues](https://github.com/samber/lo/issues) 提交 issue。

## 交叉引用

- → 参见 `samber/cc-skills-golang@golang-samber-ro` 技能，了解基于无限事件流的响应式/流式管道（`samber/ro` 包）
- → 参见 `samber/cc-skills-golang@golang-samber-mo` 技能，了解可与 lo 转换组合的 Monad 类型（Option、Result、Either）
- → 参见 `samber/cc-skills-golang@golang-data-structures` 技能，了解如何选择正确的底层数据结构
- → 参见 `samber/cc-skills-golang@golang-performance` 技能，了解在切换到 `lom`/`lop` 之前的性能分析方法
