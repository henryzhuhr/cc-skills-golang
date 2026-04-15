# 指针类型深度解析

## 常规指针（`*T`）

### 栈 vs 堆（逃逸分析）

Go 编译器会决定变量是分配在栈上还是堆上。当一个变量的生命周期超出函数范围时，它就会“逃逸”到堆上：

```go
func noEscape() int {
    x := 42
    return x // x stays on stack — copied on return
}

func escapes() *int {
    x := 42
    return &x // x escapes to heap — pointer outlives function
}
```

使用 `go build -gcflags="-m"` 可以查看逃逸分析的决定。堆分配会增加 GC 压力——在热点路径中应避免不必要的逃逸。

### `new(T)` vs `&T{}`

两者都会分配并返回指针。更推荐 `&T{}`，因为它允许初始化字段：

```go
p := new(Point)       // *Point with zero values
p := &Point{X: 1}     // *Point with initialized fields — preferred
```

## `unsafe.Pointer`

`unsafe.Pointer` 会绕过 Go 的类型系统，用于 FFI 和底层内存操作。只有 Go 规范中的 6 种模式是安全的；其他任何模式都属于未定义行为。

### 6 种合法模式（来自 Go 规范）

这些是使用 `unsafe.Pointer` 的**唯一**安全方式。其他任何模式都属于未定义行为。

**模式 1：通过 `unsafe.Pointer` 将 `*T` 转换为 `*U`**

```go
// Reinterpret a float64 as its raw bits
f := 1.5
bits := *(*uint64)(unsafe.Pointer(&f))
```

**模式 2：将 `unsafe.Pointer` 转换为 `uintptr` 再转回去（同一表达式内）**

```go
// Pointer arithmetic — MUST be a single expression
p := unsafe.Pointer(uintptr(unsafe.Pointer(&s.field)) + offset)
```

**模式 3：从 `reflect.Value.Pointer()` 或 `UnsafeAddr()` 转到 `unsafe.Pointer`**

```go
p := unsafe.Pointer(reflect.ValueOf(&x).Pointer())
```

**模式 4：`syscall.Syscall` 参数**

```go
syscall.Syscall(SYS_READ, fd, uintptr(unsafe.Pointer(&buf[0])), uintptr(len(buf)))
```

### 关键规则：绝不要跨语句存储 `uintptr`

```go
// ✗ DANGEROUS — GC can move the object between these two lines
u := uintptr(unsafe.Pointer(&x))
// ... GC may run here, moving x ...
p := unsafe.Pointer(u) // dangling pointer

// ✓ Safe — single expression
p := unsafe.Pointer(uintptr(unsafe.Pointer(&x)) + offset)
```

### 现代替代方案（优先使用）

| 函数 | 起始版本 | 用途 |
| --- | --- | --- |
| `unsafe.Add(ptr, len)` | Go 1.17 | 无需 `uintptr` 转换的指针运算 |
| `unsafe.Slice(ptr, len)` | Go 1.17 | 通过指针 + 长度创建 slice |
| `unsafe.String(ptr, len)` | Go 1.20 | 通过指针 + 长度创建字符串 |
| `unsafe.SliceData(s)` | Go 1.17 | 获取 slice 底层数组的指针 |
| `unsafe.StringData(s)` | Go 1.20 | 获取字符串底层数组的指针 |

这些方式比手动 `uintptr` 运算更安全，因为它们在整个过程中都保持为指针（对 GC 可见）。

## `weak.Pointer[T]`（Go 1.24+）

弱指针会持有对象的引用，但不会阻止垃圾回收。当 GC 回收对象后，`Value()` 会返回 `nil`。

```go
strong := new(MyType)
w := weak.Make(strong)

if p := w.Value(); p != nil {
    // object still alive
} else {
    // object was garbage collected
}
```

### 使用场景

- **去重缓存**——在不阻止 GC 的前提下归一化等价值
- **自动缓存驱逐**——当没有强引用时，缓存对象自动被驱逐

### `runtime.AddCleanup` vs `runtime.SetFinalizer`

与 `runtime.SetFinalizer` 相比，更推荐使用 `runtime.AddCleanup`（Go 1.24+）：

- 每个对象可以注册多个清理函数
- 清理函数接收的是一个值，而不是被回收对象的指针
- 不会有对象“复活”的风险
- 与弱指针配合时行为正确
