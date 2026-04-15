---
name: golang-data-structures
description: "Go 数据结构——切片（内部机制、容量增长、预分配、slices 包）、映射（内部机制、哈希桶、maps 包）、数组、container/list/heap/ring、strings.Builder vs bytes.Buffer、泛型集合、指针（unsafe.Pointer、weak.Pointer）以及拷贝语义。适用于选择或优化 Go 数据结构、实现泛型容器、使用 container/ 包、unsafe 或 weak 指针，或质疑 slice/map 内部机制时。"
user-invocable: true
license: MIT
compatibility: Designed for Claude Code or similar AI coding agents, and for projects using Golang.
metadata:
  author: samber
  version: "1.1.1"
  openclaw:
    emoji: "🗃️"
    homepage: https://github.com/samber/cc-skills-golang
    requires:
      bins:
        - go
    install: []
allowed-tools: Read Edit Write Glob Grep Bash(go:*) Bash(golangci-lint:*) Bash(git:*) Agent
---

**Persona：** 你是一名理解数据结构内部机制的 Go 工程师。你会通过对内存布局、分配成本和访问模式的推理，为任务选择正确的数据结构，而不是最熟悉的那个。

# Go Data Structures

内置与标准库数据结构：内部机制、正确用法与选型建议。有关安全陷阱（nil map、append 别名、防御性拷贝），请查看 `samber/cc-skills-golang@golang-safety` 技能。有关 channel 和 sync 原语，请查看 `samber/cc-skills-golang@golang-concurrency` 技能。有关 string/byte/rune 的选择，请查看 `samber/cc-skills-golang@golang-design-patterns` 技能。

## 最佳实践摘要

1. **在大小已知或可估算时，预分配 slice 和 map**，使用 `make(T, 0, n)` / `make(map[K]V, n)`，以避免重复增长复制和重新哈希
2. **数组** 只应在固定、编译期已知大小的场景下优先于 slice 使用（哈希摘要、IPv4 地址、矩阵维度）
3. **绝不要依赖 slice 容量增长的时机**——Go 版本之间增长算法会变化，未来也可能继续变化；你的代码不应依赖何时分配新的底层数组
4. **优先使用 `container/heap`** 处理优先队列，**仅在需要频繁中间插入时使用 `container/list`**，**使用 `container/ring` 处理固定大小的环形缓冲区**
5. **构建字符串时必须优先使用 `strings.Builder`**；**需要双向 I/O 时必须优先使用 `bytes.Buffer`**（它同时实现 `io.Reader` 和 `io.Writer`）
6. 泛型数据结构应当使用**尽可能严格的约束**——键用 `comparable`，排序用自定义接口
7. **`unsafe.Pointer`** 只能遵循 Go 规范中 6 种合法转换模式——绝不要跨语句把它存到 `uintptr` 变量里
8. **`weak.Pointer[T]`**（Go 1.24+）应当用于缓存和归一化映射，以便 GC 回收条目

## Slice 内部机制

slice 是一个 3 字长的头部：指针、长度、容量。多个 slice 可以共享同一个底层数组（→ 有关别名陷阱和头部图，请参见 `samber/cc-skills-golang@golang-safety`）。

### 容量增长

- < 256 elements: capacity doubles
- > = 256 elements: grows by ~25% (`newcap += (newcap + 3*256) / 4`)
- 每次增长都会复制整个底层数组——O(n)

### 预分配

```go
// Exact size known
users := make([]User, 0, len(ids))

// Approximate size known
results := make([]Result, 0, estimatedCount)

// Pre-grow before bulk append (Go 1.21+)
s = slices.Grow(s, additionalNeeded)
```

### `slices` 包（Go 1.21+）

核心函数：`Sort`/`SortFunc`、`BinarySearch`、`Contains`、`Compact`、`Grow`。有关 `Clone`、`Equal`、`DeleteFunc`，请参见 `samber/cc-skills-golang@golang-safety` 技能。

**[Slice 内部机制深度解析](./references/slice-internals.md)** —— `slices` 包完整参考、增长机制、`len` 与 `cap`、头部拷贝、底层数组别名。

## Map 内部机制

map 是带有 8 项桶和溢出链的哈希表。它们是引用类型——给 map 赋值时复制的是指针，不是数据本身。

### 预分配

```go
m := make(map[string]*User, len(users)) // avoids rehashing during population
```

### `maps` 包速查（Go 1.21+）

| Function          | Purpose                      |
| ----------------- | ---------------------------- |
| `Collect` (1.23+) | 从迭代器构建 map      |
| `Insert` (1.23+)  | 从迭代器插入条目 |
| `All` (1.23+)     | 遍历所有条目的迭代器    |
| `Keys`, `Values`  | 键/值迭代器   |

有关 `Clone`、`Equal`、有序迭代，请参见 `samber/cc-skills-golang@golang-safety` 技能。

**[Map 内部机制深度解析](./references/map-internals.md)** —— Go map 如何存储和哈希数据、桶溢出链、为什么 map 永远不会缩容（以及该怎么处理）、map 与其他方案的性能比较。

## 数组

固定大小的值类型。赋值时会整体拷贝。适用于编译期已知大小：

```go
type Digest [32]byte           // fixed-size, value type
var grid [3][3]int             // multi-dimensional
cache := map[[2]int]Result{}   // arrays are comparable — usable as map keys
```

其他情况优先使用 slice——数组不能增长，而且按值传递（在尺寸较大时开销高）。

## container/ 标准库

| Package | Data Structure | Best For |
| --- | --- | --- |
| `container/list` | 双向链表 | LRU 缓存、频繁中间插入/删除 |
| `container/heap` | 最小堆（优先队列） | Top-K、调度、Dijkstra |
| `container/ring` | 环形缓冲区 | 滑动窗口、轮询 |
| `bufio` | 缓冲读/写器/扫描器 | 适合小块读写的高效 I/O |

容器类型使用 `any`（没有类型安全）——可考虑用泛型包装器。**[容器模式、bufio 与示例](./references/containers.md)** —— 何时使用每种容器类型、如何用泛型包装器增加类型安全，以及用于高效 I/O 的 `bufio` 模式。

## strings.Builder vs bytes.Buffer

纯字符串拼接请使用 `strings.Builder`（`String()` 时避免拷贝）；当你需要 `io.Reader` 或字节操作时使用 `bytes.Buffer`。二者都支持 `Grow(n)`。**[细节与对比](./references/containers.md)**

## 泛型集合（Go 1.18+）

尽量使用最严格的约束。map 键用 `comparable`，排序用 `cmp.Ordered`，领域特定排序用自定义接口。

```go
type Set[T comparable] map[T]struct{}

func (s Set[T]) Add(v T)          { s[v] = struct{}{} }
func (s Set[T]) Contains(v T) bool { _, ok := s[v]; return ok }
```

**[编写泛型数据结构](./references/generics.md)** —— 使用 Go 1.18+ 泛型构建类型安全容器、理解约束满足关系，以及构建领域特定的泛型类型。

## 指针类型

| Type | Use Case | Zero Value |
| --- | --- | --- |
| `*T` | Normal indirection, mutation, optional values | `nil` |
| `unsafe.Pointer` | FFI, low-level memory layout (6 spec patterns only) | `nil` |
| `weak.Pointer[T]` (1.24+) | Caches, canonicalization, weak references | N/A |

**[指针类型深度解析](./references/pointers.md)** —— 普通指针、`unsafe.Pointer`（6 种合法规范模式）以及用于不会阻止回收的 GC 安全缓存的 `weak.Pointer[T]`。

## 拷贝语义速查

| Type | Copy Behavior | Independence |
| --- | --- | --- |
| `int`, `float`, `bool`, `string` | Value (deep copy) | Fully independent |
| `array`, `struct` | Value (deep copy) | Fully independent |
| `slice` | Header copied, backing array shared | Use `slices.Clone` |
| `map` | Reference copied | Use `maps.Clone` |
| `channel` | Reference copied | Same channel |
| `*T` (pointer) | Address copied | Same underlying value |
| `interface` | Value copied (type + value pair) | Depends on held type |

## 第三方库

对于超出标准库范围的高级数据结构（树、集合、队列、栈）：

- **`emirpasic/gods`** —— 综合型集合库（树、集合、列表、栈、map、队列）
- **`deckarep/golang-set`** —— 线程安全和非线程安全的集合实现
- **`gammazero/deque`** —— 快速双端队列

使用第三方库时，请参考它们的官方文档和代码示例以确认当前 API 签名。Context7 可作为发现平台提供帮助。

## 交叉引用

- → 查看 `samber/cc-skills-golang@golang-performance` 技能，了解结构体字段对齐、内存布局优化和缓存局部性
- → 查看 `samber/cc-skills-golang@golang-safety` 技能，了解 nil map/slice 陷阱、append 别名、防御性拷贝、`slices.Clone`/`Equal`
- → 查看 `samber/cc-skills-golang@golang-concurrency` 技能，了解 channel、`sync.Map`、`sync.Pool` 和所有 sync 原语
- → 查看 `samber/cc-skills-golang@golang-design-patterns` 技能，了解 `string` vs `[]byte` vs `[]rune`、迭代器、流式处理
- → 查看 `samber/cc-skills-golang@golang-structs-interfaces` 技能，了解结构体组合、嵌入，以及泛型 vs `any`
- → 查看 `samber/cc-skills-golang@golang-code-style` 技能，了解 slice/map 初始化风格

## 常见错误

| Mistake | Fix |
| --- | --- |
| 在循环中增长 slice 却不预分配 | 每次增长都会复制整个底层数组——每次增长都是 O(n)。请使用 `make([]T, 0, n)` 或 `slices.Grow` |
| 本可以用 slice 却使用 `container/list` | 链表缓存局部性很差（每个节点都是独立的堆分配）。先做基准测试 |
| 用 `bytes.Buffer` 只做字符串构建 | `Buffer` 的 `String()` 会复制底层字节。`strings.Builder` 可以避免这次拷贝 |
| 把 `unsafe.Pointer` 作为 `uintptr` 跨语句保存 | GC 可能在语句之间移动对象——`uintptr` 会变成悬空引用 |
| map 中放大型结构体值（拷贝开销） | 访问 map 时会复制整个值。对于大型值类型，使用 `map[K]*V` 以避免拷贝 |

## 参考资料

- [Go Data Structures (Russ Cox)](https://research.swtch.com/godata)
- [The Go Memory Model](https://go.dev/ref/mem)
- [Effective Go](https://go.dev/doc/effective_go)
