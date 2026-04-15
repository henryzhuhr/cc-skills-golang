# Slice 内部机制

## 内存布局

slice 是一个 24 字节的头部（3 个机器字）：

- **指针**——指向底层数组（在堆上分配）
- **长度**——正在使用的元素数量
- **容量**——底层数组已分配的大小

给 slice 赋值或传参时，复制的是 24 字节的头部，而不是底层数组。原始 slice 和副本都指向同一份底层数据——其中一方的修改会对另一方可见。

## 容量增长

When `append` exceeds capacity:

- `oldCap < 256`：容量翻倍
- `oldCap ≥ 256`：按约 25% 增长（`oldCap + (oldCap + 3*256) / 4`）

### 增长成本

每次增长都是 O(n)——整个数组会被复制到新位置。对于一个从 0 逐个增长到 N 个元素的 slice，单次 append 的均摊成本是 O(1)，但总复制量大约是 2N。**预分配可以消除所有中间复制：**

```go
// Known size — direct indexing
out := make([]Result, len(input))
for i, v := range input {
    out[i] = transform(v)
}

// Approximate size
out := make([]Result, 0, len(input)*2)
for _, v := range input {
    out = append(out, transform(v))
}
```

## `slices` 包（Go 1.21+）

| 类别 | 关键函数 |
| --- | --- |
| **排序** | `Sort`、`SortFunc`、`SortStableFunc`、`IsSorted` |
| **搜索** | `BinarySearch`、`BinarySearchFunc`、`Contains`、`Index`、`IndexFunc` |
| **修改** | `Insert`、`Delete`、`Replace`、`Compact`、`Reverse`、`Grow`、`Clip` |
| **创建** | `Concat`（1.22+）、`Repeat`（1.23+）、`Chunk`（1.23+） |
| **比较** | `Clone`、`Equal`、`EqualFunc`、`Compare`、`DeleteFunc` |

## `copy()` vs `append()` vs `slices.Clone()`

| 操作             | 使用场景                         |
| --------------------- | -------------------------------- |
| `copy(dst, src)`      | 复制到已预分配的 slice 中 |
| `append(dst, src...)` | 向 slice 追加             |
| `slices.Clone(s)`     | 创建独立副本        |
| `s[:len(s):len(s)]`   | 防止 append 别名       |
