# Map 内部机制深度解析

## 哈希表结构

Go map 使用基于桶的哈希表来解决冲突。map 头部保存：

- `count`——条目数量
- `B`——桶数量的 log₂（总共有 2^B 个桶）
- `buckets`——指向桶数组的指针
- `oldbuckets`——增长期间指向旧桶的指针

每个桶保存 8 组键值对。键和值分别存储在桶内的独立数组中，以尽量减少填充浪费。

## 内存增长与容量

- **负载因子阈值**：每个桶 6.5 个条目会触发增长（在内存效率与冲突性能之间的平衡点）
- **溢出桶链过长** 也会触发增长（防止从 O(1) 退化到 O(n)）
- **桶数量翻倍**：2^B → 2^(B+1)（利用 2 的幂进行高效重哈希）
- **增量迁移**：增长期间旧桶和新桶并存；条目在操作过程中惰性迁移，以避免 GC 暂停
- **没有 `cap()` 函数**：容量取决于哈希分布和负载因子，而不是固定上限。对于大 map，预分配（`make(map[string]int, expectedSize)`）很值得做，以避免重复增长周期

## 预分配

```go
// Without preallocation — multiple growths as entries are added
m := map[string]int{}

// With preallocation — allocates enough buckets upfront
m := make(map[string]int, expectedSize)
```

预分配可以避免重复增长。这个提示值只是近似值——Go 会分配 2^B 个桶，使得 2^B \* 6.5 >= hint。

## 指针 vs 值

对于较大的值类型，存储指针可以减少拷贝开销：

```go
// Large struct — copied on every read/write
m := map[string]BigStruct{}  // copies large struct

// Pointer — only pointer is copied
m := map[string]*BigStruct{} // copies 8-byte pointer
```

权衡：指针 map 会增加 GC 压力。对于较小的结构体（< 128 字节），值 map 通常更快。

## `maps` 包（Go 1.21+）

| 函数 | 说明 |
| --- | --- |
| `Clone`、`Equal`、`EqualFunc` | 浅拷贝和相等性比较 |
| `Keys`、`Values`、`All`（1.23+） | 键、值或键值对迭代器 |
| `Collect`、`Insert`（1.23+） | 从迭代器构建 map 或插入条目 |

有关 `Clone`、`Equal` 和有序迭代模式，请参见 `samber/cc-skills-golang@golang-safety` 技能。

## Map 键要求

map 键必须是可比较的（`==` 必须可用）。这包括：

- 所有数值类型、`string`、`bool`
- 指针、channel、接口（按标识比较）
- 由可比较类型组成的数组
- 所有字段都可比较的结构体

slice、map 和函数 **不能** 作为 map 键。
