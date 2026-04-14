# Either[L, R] API 参考

判别联合，表示值是两种可能类型之一。按照约定，Left 是"替代"路径，Right 是"主要"路径，但任一侧都不表示成功或失败。

## 构造器

| 函数 | 描述 |
| --- | --- |
| `mo.Left[L, R](value L)` | 创建左侧 Either |
| `mo.Right[L, R](value R)` | 创建右侧 Either |

## 类型检查

| 方法 | 返回 | 描述 |
| --- | --- | --- |
| `IsLeft()` | `bool` | 值在左侧则为 true |
| `IsRight()` | `bool` | 值在右侧则为 true |

## 值提取

| 方法 | 返回 | 描述 |
| --- | --- | --- |
| `Left()` | `(L, bool)` | 左侧值以及是否存在 |
| `Right()` | `(R, bool)` | 右侧值以及是否存在 |
| `MustLeft()` | `L` | 左侧值，不存在则 panic |
| `MustRight()` | `R` | 右侧值，不存在则 panic |
| `LeftOrElse(fallback L)` | `L` | 左侧值或回退值 |
| `RightOrElse(fallback R)` | `R` | 右侧值或回退值 |
| `LeftOrEmpty()` | `L` | 左侧值或零值 |
| `RightOrEmpty()` | `R` | 右侧值或零值 |
| `Unpack()` | `(L, R)` | 两个值（其中一个为零值） |

## 转换

### Swap — 交换左右

```go
e := mo.Left[string, int]("hello")
swapped := e.Swap()  // Either[int, string] — Right("hello")
```

### MapLeft / MapRight — 转换一侧

回调接收值并必须返回新的 `Either[L, R]`：

```go
e := mo.Left[string, int]("hello")
upper := e.MapLeft(func(s string) mo.Either[string, int] {
    return mo.Left[string, int](strings.ToUpper(s))
})
// Left("HELLO")

e2 := mo.Right[string, int](42)
doubled := e2.MapRight(func(v int) mo.Either[string, int] {
    return mo.Right[string, int](v * 2)
})
// Right(84)
```

**Go 的限制：** 类似 Option.Map 和 Result.Map，直接 Either 方法不能改变类型参数。对于改变类型的转换，使用子包 `either.MapLeft`/`either.MapRight` — 参见 [管道参考](./pipelines.md)。

### Match — 模式匹配

```go
e.Match(
    func(left string) mo.Either[string, int] {
        fmt.Println("Left:", left)
        return mo.Left[string, int](left)
    },
    func(right int) mo.Either[string, int] {
        fmt.Println("Right:", right)
        return mo.Right[string, int](right)
    },
)
```

### ForEach — 副作用

```go
e.ForEach(
    func(left string) { fmt.Println("Left:", left) },
    func(right int) { fmt.Println("Right:", right) },
)
```

## Either vs Result

| 特性 | Either[L, R] | Result[T] |
| --- | --- | --- |
| Left/Err 类型 | 任意类型 L | 始终为 `error` |
| 语义 | 两种有效替代方案 | 成功或失败 |
| 使用场景 | 缓存 vs 新鲜数据，A vs B | 可能失败的操作 |
| JSON | 不支持 | JSON-RPC 格式 |

`Result[T]` 等价于 `Either[error, T]` — 使用 `result.ToEither()` 进行转换。

## Either3[T1, T2, T3] — 三种类型的联合

### 构造器

```go
e := mo.NewEither3Arg1[string, int, bool]("hello")  // T1 变体
e := mo.NewEither3Arg2[string, int, bool](42)         // T2 变体
e := mo.NewEither3Arg3[string, int, bool](true)       // T3 变体
```

### 类型检查和提取

```go
e.IsArg1()  // T1 则为 true
e.IsArg2()  // T2 则为 true
e.IsArg3()  // T3 则为 true

val, ok := e.Arg1()      // (T1, bool)
val := e.MustArg1()      // T1，否则 panic
val := e.Arg1OrElse(fb)  // T1 或回退值
val := e.Arg1OrEmpty()   // T1 或零值
t1, t2, t3 := e.Unpack() // 全部三个（两个为零值）
```

### 模式匹配

```go
e.Match(
    func(s string) mo.Either3[string, int, bool] { ... },
    func(i int) mo.Either3[string, int, bool] { ... },
    func(b bool) mo.Either3[string, int, bool] { ... },
)
```

### 转换

MapArg 回调接收值并返回新的 Either3：

```go
e.MapArg1(func(s string) mo.Either3[string, int, bool] {
    return mo.NewEither3Arg1[string, int, bool](strings.ToUpper(s))
})
e.MapArg2(func(i int) mo.Either3[string, int, bool] {
    return mo.NewEither3Arg2[string, int, bool](i * 2)
})
```

## Either4 和 Either5

遵循与 Either3 完全相同的模式，分别带有 4 和 5 个类型参数：

- **Either4[T1, T2, T3, T4]**：`NewEither4Arg1` 到 `NewEither4Arg4`、`IsArg1`-`IsArg4`、`MapArg1`-`MapArg4`
- **Either5[T1, T2, T3, T4, T5]**：`NewEither5Arg1` 到 `NewEither5Arg5`、`IsArg1`-`IsArg5`、`MapArg1`-`MapArg5`

当你需要类型安全的多类型联合时使用 Either3+ — 例如，根据请求类型返回不同响应结构的 API。
