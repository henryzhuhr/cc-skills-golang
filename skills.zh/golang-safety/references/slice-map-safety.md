# Slice 和 Map 安全深入分析

## Range 循环变量捕获

### Go 1.22 之前：共享循环变量

在 Go < 1.22 中，绝不要存储循环变量的指针——按值捕获。Go 1.22 之前，range 循环变量在迭代间复用。在闭包中捕获或存储其地址会导致所有引用指向最终值：

```go
// ✗ 错误（pre-1.22） — 所有 goroutine 看到 v 的最后一个值
var funcs []func()
for _, v := range []string{"a", "b", "c"} {
    funcs = append(funcs, func() { fmt.Println(v) })
}
for _, f := range funcs {
    f() // 打印 "c", "c", "c"
}

// ✓ 修复（pre-1.22） — 遮蔽变量
for _, v := range []string{"a", "b", "c"} {
    v := v // 在内层作用域重新声明 v
    funcs = append(funcs, func() { fmt.Println(v) })
}
```

### Go 1.22+：每次迭代独立作用域

Go 1.22 改变了循环变量语义——每次迭代创建一个新变量。闭包 bug 不再发生。但如果你的模块在 `go.mod` 中目标是 `go 1.21` 或更早版本，则适用旧行为。检查你的 `go.mod` 版本。

## 存储循环变量的指针

同样的 pre-1.22 问题也适用于存储 `&v`：

```go
// ✗ 错误（pre-1.22） — 所有指针指向同一地址
type Item struct{ Name string }
items := []Item{{Name: "a"}, {Name: "b"}}
var ptrs []*Item
for _, item := range items {
    ptrs = append(ptrs, &item) // 都指向同一个循环变量
}
// ptrs[0].Name == "b", ptrs[1].Name == "b"

// ✓ 正确 — 直接取 slice 元素的地址
for i := range items {
    ptrs = append(ptrs, &items[i])
}
```

在 Go 1.22+ 中，`&item` 是安全的，因为每次迭代有自己的 `item`。但取 `&items[i]` 仍然更清晰且避免拷贝。

## Slice Header 与底层数组

Slice 是一个 3 字 struct：`{pointer, length, capacity}`。多个 slice 可以共享同一个底层数组：

```
a := make([]int, 3, 5)
┌─────┬─────┬─────┐
│ ptr │ len=3│cap=5│  ← a 的 slice header
└──┬──┴─────┴─────┘
   │
   ▼
┌───┬───┬───┬───┬───┐
│ 0 │ 0 │ 0 │   │   │  ← 底层数组（5 个元素）
└───┴───┴───┴───┴───┘

b := a[1:2]
┌─────┬─────┬─────┐
│ ptr │ len=1│cap=4│  ← b 的 slice header（共享底层数组）
└──┬──┴─────┴─────┘
   │ （指向 a[1]）
```

这就是为什么 `append(a, x)` 如果 `a` 有剩余容量会影响 `b`。使用完整 slice 表达式 `a[:len(a):len(a)]` 设置 cap == len，在 append 时强制新分配。

## 子 Slice 保留完整底层数组

子 slice 保留：保留大型底层数组中的小块时**必须**使用 `slices.Clone` 或 `copy`。从大 slice 中切出一小块会阻止 GC 回收整个底层数组：

```go
// ✗ 错误 — 小块保留了整个 1MB 数组
func getHeader(data []byte) []byte {
    return data[:64] // 与 data 共享底层数组
}

// ✓ 正确 — 拷贝以释放大数组
func getHeader(data []byte) []byte {
    header := make([]byte, 64)
    copy(header, data[:64])
    return header
}

// ✓ 正确（Go 1.21+） — 使用 slices.Clone
import "slices"

func getHeader(data []byte) []byte {
    return slices.Clone(data[:64])
}
```

## 标准库 Clone 辅助函数（Go 1.21+）

```go
import (
    "maps"
    "slices"
)

// 浅拷贝 slice
clone := slices.Clone(original)

// 浅拷贝 map
clone := maps.Clone(original)
```

这是制作防御性拷贝的首选方式。比手动 `make` + `copy` 更清晰，且能正确处理 nil 输入（返回 nil 而非空集合）。

## Map 迭代顺序

Map 迭代顺序绝不能依赖——运行时将其随机化：

```go
// ✗ 错误 — 输出顺序每次运行都变化
m := map[string]int{"a": 1, "b": 2, "c": 3}
for k, v := range m {
    fmt.Printf("%s=%d ", k, v) // 可能是 "b=2 a=1 c=3" 或任意排列
}

// ✓ 正确（Go 1.23+） — 需要排序时对键排序
keys := slices.Sorted(maps.Keys(m))
for _, k := range keys {
    fmt.Printf("%s=%d ", k, m[k])
}
```

## 迭代期间删除

### Map — 安全

在 `range` 期间删除 map 条目在 Go 中是显式安全的：

```go
// ✓ 安全 — 已定义的行为
for k, v := range m {
    if shouldDelete(v) {
        delete(m, k) // range 期间删除是安全的
    }
}
```

### Slice — 需要小心

迭代期间从 slice 删除需要索引管理：

```go
// ✗ 错误 — 删除后跳过元素
for i, v := range items {
    if shouldDelete(v) {
        items = append(items[:i], items[i+1:]...) // 移动元素，下一次迭代跳过一个
    }
}

// ✓ 正确 — 反向迭代
for i := len(items) - 1; i >= 0; i-- {
    if shouldDelete(items[i]) {
        items = append(items[:i], items[i+1:]...)
    }
}

// ✓ 正确（Go 1.21+） — 使用 slices.DeleteFunc
items = slices.DeleteFunc(items, shouldDelete)
```

## 比较 Slice 和 Map

Slice/map 比较必须使用 `slices.Equal`/`maps.Equal`（Go 1.21+），绝不用 `==`（slice 无法编译）。使用标准库辅助函数：

```go
import (
    "maps"
    "slices"
)

// ✓ 正确（Go 1.21+）
slices.Equal(a, b)      // 逐元素比较
maps.Equal(m1, m2)      // 键值比较

// 自定义比较
slices.EqualFunc(a, b, func(x, y Item) bool {
    return x.ID == y.ID
})
```

参考 `samber/cc-skills-golang@golang-modernize` 技能了解 Go 1.22+ 循环变量语义。
