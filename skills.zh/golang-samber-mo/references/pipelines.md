# 管道子包参考

samber/mo 提供子包（`option`、`result`、`either`、`either3`、`either4`、`either5`），包含用于改变类型的转换和可组合管道的独立函数。

## 为什么需要子包

Option/Result/Either 上的直接方法（`.Map`、`.FlatMap`）不能改变类型参数，因为 Go 方法无法引入新的类型参数。例如：

```go
opt := mo.Some(42)
// opt.Map 可以返回 Option[int]，但不能返回 Option[string]
// 因为 Map 的签名是：func (o Option[T]) Map(func(T) (T, bool)) Option[T]
```

子包函数通过作为独立的泛型函数来解决这个问题：

```go
import "github.com/samber/mo/option"

// option.Map 可以改变类型：Option[int] -> Option[string]
strOpt := option.Map(func(v int) string {
    return strconv.Itoa(v)
})(mo.Some(42))
// Some("42")
```

## option/ 包

### 转换函数

| 函数 | 签名 | 描述 |
| --- | --- | --- |
| `option.Map` | `func(I) O -> func(Option[I]) Option[O]` | 转换值，改变类型 |
| `option.FlatMap` | `func(I) Option[O] -> func(Option[I]) Option[O]` | 链式调用，改变类型 |
| `option.Match` | `(onValue, onNone) -> func(Option[I]) Option[O]` | 分支，改变类型 |
| `option.FlatMatch` | `(onValue, onNone) -> func(Option[I]) Option[O]` | 分支，返回 Option |

### Pipe 函数

以可读的方式链式调用多个转换：

```go
import "github.com/samber/mo/option"

result := option.Pipe3(
    mo.Some(42),                                                          // Option[int]
    option.Map(func(v int) string { return strconv.Itoa(v) }),            // -> Option[string]
    option.Map(func(s string) []byte { return []byte(s) }),               // -> Option[[]byte]
    option.FlatMap(func(b []byte) mo.Option[string] {                     // -> Option[string]
        if len(b) > 0 { return mo.Some(string(b)) }
        return mo.None[string]()
    }),
)
```

可用：`option.Pipe1` 到 `option.Pipe10`（1 到 10 个转换步骤）。

## result/ 包

### 转换函数

| 函数 | 签名 | 描述 |
| --- | --- | --- |
| `result.Map` | `func(I) O -> func(Result[I]) Result[O]` | 转换成功值，改变类型 |
| `result.FlatMap` | `func(I) Result[O] -> func(Result[I]) Result[O]` | 链式调用，改变类型 |
| `result.Match` | `(onValue, onError) -> func(Result[I]) Result[O]` | 分支，改变类型 |
| `result.FlatMatch` | `(onValue, onError) -> func(Result[I]) Result[O]` | 分支，返回 Result |

### Pipe 函数

```go
import "github.com/samber/mo/result"

parsed := result.Pipe2(
    mo.TupleToResult(os.ReadFile("config.yaml")),                         // Result[[]byte]
    result.Map(func(data []byte) Config {                                 // -> Result[Config]
        var cfg Config
        yaml.Unmarshal(data, &cfg)
        return cfg
    }),
    result.FlatMap(func(cfg Config) mo.Result[ValidConfig] {              // -> Result[ValidConfig]
        return validateConfig(cfg)
    }),
)
```

可用：`result.Pipe1` 到 `result.Pipe10`。

## either/ 包

### 转换函数

| 函数 | 签名 | 描述 |
| --- | --- | --- |
| `either.MapLeft` | `func(Lin) Lout -> func(Either[Lin, R]) Either[Lout, R]` | 转换左侧类型 |
| `either.MapRight` | `func(Rin) Rout -> func(Either[L, Rin]) Either[L, Rout]` | 转换右侧类型 |
| `either.FlatMapLeft` | `func(Lin) Either[Lout, R] -> func(Either[Lin, R]) Either[Lout, R]` | 链式左侧，改变类型 |
| `either.FlatMapRight` | `func(Rin) Either[L, Rout] -> func(Either[L, Rin]) Either[L, Rout]` | 链式右侧，改变类型 |
| `either.Match` | `(onLeft, onRight) -> func(Either[Lin, Rin]) Either[Lout, Rout]` | 两侧分支 |
| `either.Swap` | `func(Either[I, O]) Either[O, I]` | 交换左右 |

### Pipe 函数

```go
import "github.com/samber/mo/either"

result := either.Pipe2(
    mo.Right[error, int](42),
    either.MapRight(func(v int) string { return strconv.Itoa(v) }),
    either.MapRight(func(s string) []byte { return []byte(s) }),
)
```

可用：`either.Pipe1` 到 `either.Pipe10`。

## either3/、either4/、either5/ 包

每个提供：

- 针对每种参数类型的 `Match` 处理器
- `MapArg1`、`MapArg2`、`MapArg3`（either5 到 `MapArg5`）
- `Pipe1` 到 `Pipe10`

## 何时使用 Pipe vs 直接方法

| 场景 | 使用 | 原因 |
| --- | --- | --- |
| 输入输出类型相同 | 直接方法（`.Map`） | 更简单，无需导入 |
| 步骤间类型变化 | 子包函数 | Go 方法无法添加类型参数 |
| 3+ 链式类型转换 | `Pipe3`+ | 可读的从左到右流程 |
| 单个类型转换 | 子包函数调用 | Pipe1 过于复杂 |
| 混合同类型和跨类型 | 两者结合 | 同类型用直接方法，跨类型用管道 |

### 示例：组合使用

```go
// 从直接方法开始（相同类型）
opt := mo.Some(42).
    Map(func(v int) (int, bool) { return v * 2, true })  // 仍是 Option[int]

// 然后使用管道进行类型转换
result := option.Pipe2(
    opt,
    option.Map(func(v int) string { return strconv.Itoa(v) }),  // -> Option[string]
    option.Map(func(s string) User { return User{Name: s} }),   // -> Option[User]
)
```
