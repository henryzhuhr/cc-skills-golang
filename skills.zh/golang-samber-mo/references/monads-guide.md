# Go 中的函数式编程与单体

## 什么是函数式编程？

函数式编程（FP）将计算视为数学函数的求值。核心原则：

- **不可变性** — 数据创建后不改变；转换产生新值
- **纯函数** — 相同输入始终产生相同输出，无副作用
- **组合** — 通过链式简单函数构建复杂行为
- **类型即文档** — 类型表达约束和不变量

Go 不是纯 FP 语言，但 Go 1.18+ 泛型使 FP 模式变得实用。samber/mo 将经过实战考验的 FP 抽象 — 单体 — 引入 Go。

## 什么是单体？

单体是一种设计模式（不是类或接口），它：

1. **将值包装在上下文中**（Option 包装"可能不存在"，Result 包装"可能失败"）
2. **链式操作** 转换包装后的值而无需解包
3. **自动处理上下文** — 如果 Option 是 None，Map/FlatMap 跳过转换；如果 Result 是 Err，后续 Map 短路

把它想象成**带有策略的容器**："我持有一个值，我知道操作成功或失败时该怎么做。"

### 铁路隐喻

想象两条平行的铁路轨道：

- **快乐轨道**（上）：数据成功流经转换
- **错误轨道**（下）：一旦出问题，列车切换到错误轨道并跳过剩余转换

```
Input → [Transform A] → [Transform B] → [Transform C] → Output
          ↓ (error)       (skipped)       (skipped)
       Error track ────────────────────────────────────→ Error
```

这正是 Result.Map 和 Result.FlatMap 的工作方式 — 错误自动传播，无需显式 if/else 检查。

## 为什么单体在 Go 中有价值

### 1. 编译时 nil 安全（Option）

Go 的类型系统不区分"这个指针可能为 nil"和"这个指针始终有效"。Option[T] 使其明确：

```go
// 不使用 mo — 调用者必须记得检查 nil
func FindUser(id string) *User { ... }  // 可能返回 nil

// 使用 mo — 类型告诉你可能不存在
func FindUser(id string) mo.Option[User] { ... }  // 调用者必须处理 None
```

类型签名就是文档。运行时无 nil 指针 panic — 编译器强制你处理缺失情况。

### 2. 面向铁路的错误处理（Result）

Go 惯用的错误处理需要在每一步检查错误：

```go
// 不使用 mo — 重复的错误检查
data, err := readFile(path)
if err != nil { return err }
config, err := parseConfig(data)
if err != nil { return err }
validated, err := validate(config)
if err != nil { return err }
```

使用 Result 和 `mo.Do`，错误在链中自动短路：

```go
// 使用 mo — 错误通过 Do 记号自动传播
result := mo.Do(func() Config {
    data := mo.TupleToResult(readFile(path)).MustGet()
    config := mo.TupleToResult(parseConfig(data)).MustGet()
    validated := mo.TupleToResult(validate(config)).MustGet()
    return validated
})
```

相同的逻辑，更少的样板代码。错误路径由单体处理 — 任何 `MustGet()` 失败都会短路到 `Err`。

**注意：** 直接 `.Map`/`.FlatMap` 方法不能改变类型参数（Go 方法无法引入新的泛型类型）。对于改变类型的管道，使用子包 `result.Pipe` 函数或如上所示的 `mo.Do` 记号。

### 3. 可组合管道

单体自然地组合。你可以从简单、可测试的片段构建复杂的数据转换：

```go
import "github.com/samber/mo/option"

result := option.Pipe3(
    getUserOption(id),
    option.Map(func(u User) string { return u.Email }),
    option.FlatMap(func(email string) mo.Option[string] {
        if isValid(email) { return mo.Some(email) }
        return mo.None[string]()
    }),
    option.Map(func(email string) EmailAddress { return NewEmailAddress(email) }),
)
```

每一步都是纯函数。管道处理 None 传播。每一步都可独立测试。

## 三个核心单体

### Option — 表示缺失

**解决的问题：** nil 指针 panic、模糊的零值。

| 概念 | 不使用 mo 的 Go | 使用 mo 的 Go |
| --- | --- | --- |
| 值存在 | `*User`（非 nil） | `mo.Some(user)` |
| 值缺失 | `*User`（nil） | `mo.None[User]()` |
| 安全访问 | `if u != nil { ... }` | `opt.OrElse(defaultUser)` |
| 转换 | 手动 nil 检查 | `opt.Map(transform)` |

以下场景使用 Option：值可能合法地不存在（可空 DB 列、可选配置、缓存查找）。

以下场景不要使用 Option：零值有意义时（空字符串是有效的、0 是有效的计数）。

### Result — 表示可能失败

**解决的问题：** 冗长的错误检查、链中丢失错误上下文。

| 概念 | 不使用 mo 的 Go | 使用 mo 的 Go |
| --- | --- | --- |
| 成功 | `return value, nil` | `mo.Ok(value)` |
| 失败 | `return zero, err` | `mo.Err[T](err)` |
| 链式操作 | 每步 `if err != nil` | `.Map(...)` / `.FlatMap(...)` |
| 默认值 | 手动回退 | `.OrElse(default)` |

以下场景使用 Result：链式调用多个可能失败的操作并希望错误自动传播。

以下场景不要使用 Result：需要在每一步检查或修改错误（标准 Go 错误处理更明确）。

### Either — 表示替代方案

**解决的问题：** 合法地返回两种类型之一的函数。

| 概念 | 示例 |
| --- | --- |
| 缓存 vs 新鲜数据 | `Either[CachedUser, FreshUser]` |
| 同步 vs 异步结果 | `Either[SyncResult, AsyncResult]` |
| 左 vs 右策略 | `Either[StrategyA, StrategyB]` |

以下场景使用 Either：两种结果都有效，没有一个是"错误"。如果一侧始终是错误，使用 Result。

## 何时使用 mo vs 纯 Go

**使用 mo 的场景：**

- 构建多步骤的数据转换管道
- 需要类型安全的可空值（尤其是 JSON/DB 模型中）
- 错误处理链变得重复
- 想在类型系统中使不可能的状态无法表示

**坚持使用纯 Go 的场景：**

- 简单的一步操作，`if err != nil` 已经足够清晰
- 性能关键的热路径（单体有轻微的分配开销）
- 团队不熟悉 FP 概念（可读性 > 聪明）
- 操作在每一步都有复杂的错误恢复（显式处理更清晰）
