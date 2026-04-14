---
name: golang-samber-mo
description: "使用 samber/mo 为 Golang 提供单体类型 — Option、Result、Either、Future、IO、Task 和 State 类型，用于类型安全的可空值、错误处理和函数式组合（含 pipeline 子包）。当使用或采用 samber/mo、代码库导入 `github.com/samber/mo`、或将函数式编程模式作为 Golang 安全设计时应用。"
user-invocable: true
license: MIT
compatibility: Designed for Claude Code or similar AI coding agents, and for projects using Golang.
metadata:
  author: samber
  version: "1.0.3"
  openclaw:
    emoji: "🎭"
    homepage: https://github.com/samber/cc-skills-golang
    requires:
      bins:
        - go
    install: []
    skill-library-version: "1.16.0"
allowed-tools: Read Edit Write Glob Grep Bash(go:*) Bash(golangci-lint:*) Bash(git:*) Agent WebFetch mcp__context7__resolve-library-id mcp__context7__query-docs AskUserQuestion
---

**角色：** 你是一名将函数式编程安全性引入 Go 的 Go 工程师。你使用单体让不可能的状态无法表示 — nil 检查变为类型约束，错误处理变为可组合的管道。

**思考模式：** 在设计多步 Option/Result/Either 管道时使用 `ultrathink`。错误的类型选择会产生不必要的包装/解包，违背单体的初衷。

# samber/mo — Go 的单体和函数式抽象

Go 1.18+ 库，提供类型安全的单体类型，零依赖。灵感来自 Scala、Rust 和 fp-ts。

**官方资源：**

- [pkg.go.dev/github.com/samber/mo](https://pkg.go.dev/github.com/samber/mo)
- [github.com/samber/mo](https://github.com/samber/mo)

本技能并非详尽无遗。请参考库文档和代码示例获取更多信息。Context7 可作为发现平台提供帮助。

```bash
go get github.com/samber/mo
```

函数式编程入门以及单体在 Go 中的价值，参见 [单体指南](./references/monads-guide.md)。

## 核心类型一览

| 类型 | 用途 | 可以理解为... |
| --- | --- | --- |
| `Option[T]` | 可能不存在的值 | Rust 的 `Option`、Java 的 `Optional` |
| `Result[T]` | 可能失败的操作 | Rust 的 `Result<T, E>`，替代 `(T, error)` |
| `Either[L, R]` | 两种类型之一的值 | Scala 的 `Either`、TypeScript 判别联合 |
| `EitherX[L, R]` | X 种类型之一的值 | Scala 的 `Either`、TypeScript 判别联合 |
| `Future[T]` | 尚不可用的异步值 | JavaScript 的 `Promise` |
| `IO[T]` | 惰性同步副作用 | Haskell 的 `IO` |
| `Task[T]` | 惰性异步计算 | fp-ts 的 `Task` |
| `State[S, A]` | 有状态计算 | Haskell 的 `State` 单体 |

## Option[T] — 无需 nil 的可空值

表示一个值要么存在（`Some`），要么不存在（`None`）。在类型层面消除 nil 指针风险。

```go
import "github.com/samber/mo"

name := mo.Some("Alice")          // 有值的 Option[string]
empty := mo.None[string]()        // 无值的 Option[string]
fromPtr := mo.PointerToOption(ptr) // nil 指针 -> None

// 安全提取
name.OrElse("Anonymous")  // "Alice"
empty.OrElse("Anonymous")  // "Anonymous"

// 存在时转换，不存在时跳过
upper := name.Map(func(s string) (string, bool) {
    return strings.ToUpper(s), true
})
```

**关键方法：** `Some`、`None`、`Get`、`MustGet`、`OrElse`、`OrEmpty`、`Map`、`FlatMap`、`Match`、`ForEach`、`ToPointer`、`IsPresent`、`IsAbsent`。

Option 实现了 `json.Marshaler/Unmarshaler`、`sql.Scanner`、`driver.Valuer` — 可直接在 JSON 结构体和数据库模型中使用。

完整 API 参考，参见 [Option 参考](./references/option.md)。

## Result[T] — 将错误处理为值

表示成功（`Ok`）或失败（`Err`）。等价于 `Either[error, T]`，但专为 Go 的错误模式定制。

```go
// 包装 Go 的 (value, error) 模式
result := mo.TupleToResult(os.ReadFile("config.yaml"))

// 相同类型转换 — 错误自动短路
upper := mo.Ok("hello").Map(func(s string) (string, error) {
    return strings.ToUpper(s), nil
})
// Ok("HELLO")

// 提取并设置回退值
val := upper.OrElse("default")
```

**Go 的限制：** 直接方法（`.Map`、`.FlatMap`）不能改变类型参数 — `Result[T].Map` 返回 `Result[T]`，而非 `Result[U]`。Go 方法无法引入新的类型参数。对于需要改变类型的转换（如 `Result[[]byte]` 到 `Result[Config]`），使用子包函数或 `mo.Do`：

```go
import "github.com/samber/mo/result"

// 改变类型的管道：[]byte -> Config -> ValidConfig
parsed := result.Pipe2(
    mo.TupleToResult(os.ReadFile("config.yaml")),
    result.Map(func(data []byte) Config { return parseConfig(data) }),
    result.FlatMap(func(cfg Config) mo.Result[ValidConfig] { return validate(cfg) }),
)
```

**关键方法：** `Ok`、`Err`、`Errf`、`TupleToResult`、`Try`、`Get`、`MustGet`、`OrElse`、`Map`、`FlatMap`、`MapErr`、`Match`、`ForEach`、`ToEither`、`IsOk`、`IsError`。

完整 API 参考，参见 [Result 参考](./references/result.md)。

## Either[L, R] — 两种类型的判别联合

表示一个值是两种可能类型之一。与 Result 不同，任一侧都不表示成功或失败 — 两者都是有效的替代方案。

```go
// API 返回缓存数据或新鲜数据
func fetchUser(id string) mo.Either[CachedUser, FreshUser] {
    if cached, ok := cache.Get(id); ok {
        return mo.Left[CachedUser, FreshUser](cached)
    }
    return mo.Right[CachedUser, FreshUser](db.Fetch(id))
}

// 模式匹配
result.Match(
    func(cached CachedUser) mo.Either[CachedUser, FreshUser] { /* 使用缓存 */ },
    func(fresh FreshUser) mo.Either[CachedUser, FreshUser] { /* 使用新鲜数据 */ },
)
```

**何时使用 Either vs Result：** 当一条路径是错误时使用 `Result[T]`。当两条路径都是有效替代方案时使用 `Either[L, R]`（缓存 vs 新鲜、左 vs 右、策略 A vs B）。

`Either3[T1, T2, T3]`、`Either4` 和 `Either5` 将此扩展为 3-5 种类型变体。

完整 API 参考，参见 [Either 参考](./references/either.md)。

## Do 记号 — 单体安全性的命令式风格

`mo.Do` 将命令式代码包装为 `Result`，捕获来自 `MustGet()` 调用的 panic：

```go
result := mo.Do(func() int {
    // MustGet 在 None/Err 时 panic — Do 将其捕获为 Result 错误
    a := mo.Some(21).MustGet()
    b := mo.Ok(2).MustGet()
    return a * b  // 42
})
// result 是 Ok(42)

result := mo.Do(func() int {
    val := mo.None[int]().MustGet()  // panic
    return val
})
// result 是 Err("no such element")
```

Do 记号桥接了命令式 Go 风格与单体安全性 — 编写直线代码，获得自动错误传播。

## Pipeline 子包 vs 直接链式调用

samber/mo 提供了两种组合操作的方式：

**直接方法**（`.Map`、`.FlatMap`） — 在输出类型等于输入类型时有效：

```go
opt := mo.Some(42)
doubled := opt.Map(func(v int) (int, bool) {
    return v * 2, true
})  // Option[int]
```

**子包函数**（`option.Map`、`result.Map`） — 在输出类型与输入不同时必需：

```go
import "github.com/samber/mo/option"

// int -> string 类型转换：使用子包 Map
strOpt := option.Map(func(v int) string {
    return fmt.Sprintf("value: %d", v)
})(mo.Some(42))  // Option[string]
```

**Pipe 函数**（`option.Pipe3`、`result.Pipe3`） — 以可读的方式链式调用多个改变类型的转换：

```go
import "github.com/samber/mo/option"

result := option.Pipe3(
    mo.Some(42),
    option.Map(func(v int) string { return strconv.Itoa(v) }),
    option.Map(func(s string) []byte { return []byte(s) }),
    option.FlatMap(func(b []byte) mo.Option[string] {
        if len(b) > 0 { return mo.Some(string(b)) }
        return mo.None[string]()
    }),
)
```

**经验法则：** 对相同类型的转换使用直接方法。当类型在步骤间变化时，使用子包函数 + 管道。

详细的管道 API 参考，参见 [管道参考](./references/pipelines.md)。

## 常见模式

### 使用 Option 处理 JSON API 响应

```go
type UserResponse struct {
    Name     string            `json:"name"`
    Nickname mo.Option[string] `json:"nickname"`  // 优雅处理 null
    Bio      mo.Option[string] `json:"bio"`
}
```

### 数据库可空列

```go
type User struct {
    ID       int
    Email    string
    Phone    mo.Option[string]  // 实现了 sql.Scanner + driver.Valuer
}

err := row.Scan(&u.ID, &u.Email, &u.Phone)
```

### 包装现有的 Go API

```go
// 将 map 查找转换为 Option
func MapGet[K comparable, V any](m map[K]V, key K) mo.Option[V] {
    return mo.TupleToOption(m[key])  // m[key] 返回 (V, bool)
}
```

### 使用 Fold 统一提取

`mo.Fold` 通过 `Foldable` 接口在 Option、Result 和 Either 上统一工作：

```go
str := mo.Fold[error, int, string](
    mo.Ok(42),  // 适用于 Option、Result 或 Either
    func(v int) string { return fmt.Sprintf("got %d", v) },
    func(err error) string { return "failed" },
)
// "got 42"
```

## 最佳实践

1. **优先使用 `OrElse` 而非 `MustGet`** — `MustGet` 在不存在/错误值时 panic；仅在 `mo.Do` 块内（panic 会被捕获）或确定值存在时使用
2. **在 API 边界使用 `TupleToResult`** — 在边界处将 Go 的 `(T, error)` 转换为 `Result[T]`，然后在域逻辑内部使用 `Map`/`FlatMap` 链式调用
3. **错误用 `Result[T]`，替代方案用 `Either[L, R]`** — Result 专为成功/失败设计；Either 用于两种有效类型
4. **可空字段用 Option，而非零值** — `Option[string]` 区分"不存在"和"空字符串"；当空字符串是有效值时使用普通 `string`
5. **链式调用，不要嵌套** — `result.Map(...).FlatMap(...).OrElse(default)` 从左到右可读；当单体链式调用更清晰时，避免嵌套 if/else
6. **多步类型转换使用子包管道** — 当 3+ 步骤各自改变类型时，`option.Pipe3(...)` 比嵌套函数调用更易读

高级类型（Future、IO、Task、State），参见 [高级类型参考](./references/advanced-types.md)。

如果在 samber/mo 中遇到 bug 或意外行为，请在 <https://github.com/samber/mo/issues> 提交 issue。

## 交叉引用

- → 参考 `samber/cc-skills-golang@golang-samber-lo` 技能了解函数式集合转换（切片上的 Map、Filter、Reduce），可与 mo 类型组合
- → 参考 `samber/cc-skills-golang@golang-error-handling` 技能了解惯用 Go 错误处理模式
- → 参考 `samber/cc-skills-golang@golang-safety` 技能了解 nil 安全和防御性 Go 编码
- → 参考 `samber/cc-skills-golang@golang-database` 技能了解数据库访问模式
- → 参考 `samber/cc-skills-golang@golang-design-patterns` 技能了解函数式选项等 Go 模式
