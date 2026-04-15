# Go 中的函数式编程与 Monad

## 什么是函数式编程？

函数式编程（FP）将计算视为数学函数的求值。核心原则：

- **不可变性**——数据创建后不发生变化；转换产生新值
- **纯函数**——相同输入始终产生相同输出，无副作用
- **组合**——通过链式简单函数构建复杂行为
- **类型即文档**——类型表达约束和不变式

Go 不是纯函数式语言，但 Go 1.18+ 泛型让 FP 模式变得实用。samber/mo 将经过实战检验的 FP 抽象——Monad——引入 Go。

## 什么是 Monad？

Monad 是一种设计模式（不是类或接口），它：

1. **将值包装在上下文中**（Option 包装"可能不存在"，Result 包装"可能失败"）
2. **链式操作**转换包装后的值而无需解包
3. **自动处理上下文**——如果 Option 是 None，Map/FlatMap 跳过转换；如果 Result 是 Err，后续的 Map 自动短路

可以把它想象成**带有策略的容器**："我持有一个值，我知道操作成功或失败时该怎么做。"

### 铁路比喻

想象两条平行的铁轨：

- **正常轨道**（上方）：数据顺利通过转换
- **错误轨道**（下方）：一旦出现问题，列车切换到错误轨道并跳过剩余的转换

```
输入 → [转换 A] → [转换 B] → [转换 C] → 输出
          ↓ (错误)      (跳过)         (跳过)
       错误轨道 ───────────────────────────────→ 错误
```

这正是 Result.Map 和 Result.FlatMap 的工作方式——错误自动传播，无需显式的 if/else 检查。

## 为什么 Monad 在 Go 中有价值

### 1. 编译时 Nil 安全（Option）

Go 的类型系统不区分"这个指针可能为 nil"和"这个指针始终有效"。Option[T] 使这一点变得明确：

```go
// 不使用 mo —— 调用者必须记得检查 nil
func FindUser(id string) *User { ... }  // 可能返回 nil

// 使用 mo —— 类型告诉调用者它可能不存在
func FindUser(id string) mo.Option[User] { ... }  // 调用者必须处理 None
```

类型签名就是文档。运行时无 nil 指针 panic——编译器强制你处理值不存在的情况。

### 2. 面向铁路的错误处理（Result）

Go 惯用的错误处理需要在每一步检查错误：

```go
// 不使用 mo —— 重复的错误检查
data, err := readFile(path)
if err != nil { return err }
config, err := parseConfig(data)
if err != nil { return err }
validated, err := validate(config)
if err != nil { return err }
```

使用 Result 和 `mo.Do`，错误在链式调用中自动短路：

```go
// 使用 mo —— 错误通过 Do 记号自动传播
result := mo.Do(func() Config {
    data := mo.TupleToResult(readFile(path)).MustGet()
    config := mo.TupleToResult(parseConfig(data)).MustGet()
    validated := mo.TupleToResult(validate(config)).MustGet()
    return validated
})
```

相同的逻辑，更少的样板代码。错误路径由 Monad 处理——任何 `MustGet()` 失败都会短路到 `Err`。

**注意：** 直接 `.Map`/`.FlatMap` 方法无法改变类型参数（Go 方法无法引入新的泛型类型）。对于改变类型的流水线，请使用子包 `result.Pipe` 函数或如上所示的 `mo.Do` 记号。

### 3. 可组合的流水线

Monad 天然可组合。你可以从简单、可测试的组件构建复杂的数据转换：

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

每一步都是纯函数。流水线处理 None 的传播。每一步都可以独立测试。

## 三个核心 Monad

### Option —— 表示不存在

**解决的问题：** nil 指针 panic、模糊的零值。

| 概念 | 不使用 mo 的 Go | 使用 mo 的 Go |
| --- | --- | --- |
| 值存在 | `*User`（非 nil） | `mo.Some(user)` |
| 值不存在 | `*User`（nil） | `mo.None[User]()` |
| 安全访问 | `if u != nil { ... }` | `opt.OrElse(defaultUser)` |
| 转换 | 手动 nil 检查 | `opt.Map(transform)` |

以下场景使用 Option：值可能合法地不存在（可空数据库列、可选配置、缓存查找）。

以下场景不要使用 Option：零值有意义时（空字符串是有效的、0 是有效的计数）。

### Result —— 表示可能失败

**解决的问题：** 冗长的错误检查、链式调用中丢失的错误上下文。

| 概念 | 不使用 mo 的 Go | 使用 mo 的 Go |
| --- | --- | --- |
| 成功 | `return value, nil` | `mo.Ok(value)` |
| 失败 | `return zero, err` | `mo.Err[T](err)` |
| 链式操作 | 每步 `if err != nil` | `.Map(...)` / `.FlatMap(...)` |
| 默认值 | 手动回退 | `.OrElse(default)` |

以下场景使用 Result：你正在链式组合多个可能失败的操作，并希望错误自动传播。

以下场景不要使用 Result：你需要在每一步检查或修改错误（标准 Go 错误处理更明确）。

### Either —— 表示替代方案

**解决的问题：**  legitimately 返回两种类型之一的函数。

| 概念 | 示例 |
| --- | --- |
| 缓存 vs 新数据 | `Either[CachedUser, FreshUser]` |
| 同步 vs 异步结果 | `Either[SyncResult, AsyncResult]` |
| 左 vs 右策略 | `Either[StrategyA, StrategyB]` |

以下场景使用 Either：两种结果都是有效的，没有哪一个是"错误"。如果一侧始终是错误，请改用 Result。

## 何时使用 mo vs 原生 Go

**使用 mo 的场景：**

- 构建多步骤的数据转换流水线
- 需要类型安全的可空值（尤其是 JSON/数据库模型中）
- 错误处理链式调用变得重复
- 希望在类型系统中让不可能的状态无法被表示

**使用原生 Go 的场景：**

- 简单的一步操作，`if err != nil` 已足够清晰
- 性能关键的热路径（Monad 带来微小的分配开销）
- 团队不熟悉 FP 概念（可读性 > 技巧性）
- 操作在每一步都有复杂的错误恢复（显式处理更清晰）
