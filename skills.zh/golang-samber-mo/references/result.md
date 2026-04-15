# Result[T] API 参考

## 构造函数

| 函数 | 描述 |
| --- | --- |
| `mo.Ok[T](value T)` | 创建成功的 Result |
| `mo.Err[T](err error)` | 创建失败的 Result |
| `mo.Errf[T](format string, a ...any)` | 创建带格式化错误消息的失败 Result |
| `mo.TupleToResult[T](value T, err error)` | 转换 Go 的 (T, error) 元组——err 为 nil 时返回 Ok，否则返回 Err |
| `mo.Try[T](f func() (T, error))` | 执行函数并包装结果——成功时返回 Ok，失败时返回 Err |

### Do 记号

```go
result := mo.Do(func() int {
    a := mo.Ok(10).MustGet()     // 如果是 Err 则 panic -> 被 Do 捕获
    b := mo.Ok(32).MustGet()
    return a + b
})
// Ok(42)
```

`mo.Do` 执行闭包并捕获 `MustGet()` 调用产生的任何 panic，将其转换为 `Err`。这使得命令式代码可以实现 Monad 风格的错误传播。

## 查询方法

| 方法 | 返回值 | 描述 |
| --- | --- | --- |
| `IsOk()` | `bool` | Result 成功时为 true |
| `IsError()` | `bool` | Result 失败时为 true |
| `Error()` | `error` | 返回错误，Ok 时返回 nil |
| `Get()` | `(T, error)` | 返回值和错误（Go 风格） |
| `MustGet()` | `T` | 返回值或 panic——仅在 `mo.Do` 内使用 |

## 值提取

| 方法 | 返回值 | 描述 |
| --- | --- | --- |
| `OrElse(fallback T)` | `T` | Ok 时返回值，Err 时返回回退值 |
| `OrEmpty()` | `T` | Ok 时返回值，Err 时返回零值 |

## 转换

### Map —— 转换成功的值

```go
result := mo.Ok(42).
    Map(func(v int) (int, error) {
        return v * 2, nil
    })
// Ok(84)

// 错误自动短路
result := mo.Err[int](errors.New("fail")).
    Map(func(v int) (int, error) {
        return v * 2, nil  // 永远不会被调用
    })
// Err("fail")
```

**Go 的限制：** Result.Map 接受 `func(T) (T, error)`——输入和输出类型必须是相同的 `T`。返回非 nil 错误会将 Ok 转换为 Err。要改变类型（如 `Result[[]byte]` 到 `Result[Config]`），请使用子包 `result.Map` 或 `mo.Do` 记号——请参阅 [流水线参考](./pipelines.md)。

### MapValue —— 无错误可能的转换

```go
result := mo.Ok(42).MapValue(func(v int) int {
    return v * 2
})
// Ok(84) —— 转换器中不可能产生错误
```

### MapErr —— 转换错误状态

```go
result := mo.Err[int](errors.New("fail")).
    MapErr(func(err error) (int, error) {
        return 0, fmt.Errorf("wrapped: %w", err)
    })
// Err("wrapped: fail")
```

### FlatMap —— 链式组合 Result

```go
func parseAge(s string) mo.Result[int] {
    v, err := strconv.Atoi(s)
    return mo.TupleToResult(v, err)
}

func validateAge(age int) mo.Result[int] {
    if age < 0 || age > 150 {
        return mo.Errf[int]("invalid age: %d", age)
    }
    return mo.Ok(age)
}

result := parseAge("25").FlatMap(func(age int) mo.Result[int] {
    return validateAge(age)
})
// Ok(25)
```

### Match —— 处理两种情况

```go
result.Match(
    func(v int) (int, error) {
        fmt.Println("Success:", v)
        return v, nil
    },
    func(err error) (int, error) {
        fmt.Println("Error:", err)
        return 0, err
    },
)
```

### ForEach —— 成功时执行副作用

```go
result.ForEach(func(v int) {
    fmt.Println("Got:", v)  // 仅在 Ok 时执行
})
```

## 类型转换

```go
either := result.ToEither()  // Either[error, T]
// Ok(42) -> Right(42)
// Err(e) -> Left(e)
```

## JSON 序列化

Result 编组为 JSON-RPC 格式：

```go
// Ok(42) 编组为：
{"result": 42}

// Err("fail") 编组为：
{"error": {"message": "fail"}}
```
