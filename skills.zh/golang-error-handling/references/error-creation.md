# 错误创建

## 错误作为值

Go 将错误视为实现了 `error` 接口的普通值：

```go
type error interface {
    Error() string
}
```

这意味着错误是“返回”的，而不是“抛出”的。每个可能失败的函数都会把 `error` 作为最后一个返回值，而每个调用方都必须检查它。

```go
// ✗ 不佳：静默丢弃错误
data, _ := os.ReadFile("config.yaml")

// ✗ 不佳：只在部分分支检查错误
result, err := doSomething()
fmt.Println(result) // 在没有检查 err 的情况下使用 result

// ✓ 正确：在使用其他返回值之前始终检查错误
data, err := os.ReadFile("config.yaml")
if err != nil {
    return fmt.Errorf("reading config: %w", err)
}
```

## 错误字符串约定

错误字符串必须小写，末尾不要加标点，并且不应重复包装层会添加的上下文。

```go
// ✗ 不佳：首字母大写、带标点、前缀冗余
return errors.New("Failed to connect to database.")
return fmt.Errorf("UserService: failed to fetch user: %w", err)

// ✓ 正确：小写、无标点、简洁
return errors.New("connection refused")
return fmt.Errorf("fetching user: %w", err)
```

当错误通过多层包装时，每一层都会添加自己的前缀。最终读起来像一条链：

```
creating order: charging card: connecting to payment gateway: connection refused
```

## 创建错误

### `errors.New` - 静态错误消息

```go
var ErrNotFound = errors.New("not found")
var ErrUnauthorized = errors.New("unauthorized")
```

### `fmt.Errorf` - 动态错误消息

```go
import "github.com/samber/oops"

// ✗ 避免：高基数消息，每个 user/tenant 组合都会变成唯一字符串
return fmt.Errorf("user %s not found in tenant %s", userID, tenantID)

// ✓ 推荐：静态消息，把变量数据作为结构化属性
return oops.With("user_id", userID).With("tenant_id", tenantID).Errorf("user not found")
```

参见 [低基数错误消息](#low-cardinality-error-messages)，了解为什么这很重要。

### 决策表：应该使用哪种错误策略

| 场景 | 策略 | 示例 |
| --- | --- | --- |
| 调用方需要匹配某个特定条件 | 哨兵错误（把 `errors.New` 作为包级变量） | `var ErrNotFound = errors.New("not found")` |
| 调用方需要提取结构化数据 | 自定义错误类型 | `type ValidationError struct { Field, Msg string }` |
| 错误只是信息提示，不需要匹配 | `fmt.Errorf` 或 `errors.New` | `fmt.Errorf("connecting to %s: %w", addr, err)` |
| 需要堆栈跟踪、用户上下文、结构化属性 | `samber/oops` | 参见 [为什么使用 samber/oops](./error-handling.md#why-use-samberoops) |

<a id="low-cardinality-error-messages"></a>
## 低基数错误消息

APM 和日志聚合工具（Datadog、Loki、Sentry）会按消息对错误分组。把变量数据拼进错误字符串时，每一种唯一组合都会生成一个单独分组，仪表盘会变得不可用，告警也会失效。

```go
import "github.com/samber/oops"

// ✗ 不佳：高基数，每个 file/line 组合都会生成唯一错误消息
fmt.Errorf("error in %s at line %d of the csv", csvPath, line)

// ✓ 正确（stdlib）：静态错误，在日志位置附加结构化属性
err := errors.New("csv parsing error")
// ... 之后，在日志边界：
slog.Error("csv parsing failed", "error", err, "csv_file_path", csvPath, "csv_file_line", line)

// ✓ 正确（samber/oops，外部依赖）：属性会跟着错误一起传播
oops.With("csv_file_path", csvPath).With("csv_file_line", line).Errorf("csv parsing error")
```

标准库方案是可行的，但它会把上下文打散：错误沿着调用栈向上传播时，负责记录它的处理程序可能已经拿不到这些变量数据了。`samber/oops`（外部依赖 `github.com/samber/oops`）通过把结构化属性直接附加到错误上来解决这个问题，因此错误最终在哪里被记录，这些属性都还可用。

**静态包装前缀是没问题的**，例如 `fmt.Errorf("fetching user: %w", err)` 就是低基数的，因为前缀永远不会变。需要避免的是把 ID、路径、计数或其他变量数据直接拼进消息本身。

## 自定义错误类型

当调用方需要从错误中提取结构化数据时，就创建自定义错误类型。

```go
type ValidationError struct {
    Field   string
    Message string
}

func (e *ValidationError) Error() string {
    return fmt.Sprintf("validation failed on %s: %s", e.Field, e.Message)
}

// 用法
func validateAge(age int) error {
    if age < 0 {
        return &ValidationError{Field: "age", Message: "must be non-negative"}
    }
    return nil
}
```

### 会包装其他错误的自定义类型

实现 `Unwrap()`，这样 `errors.Is` 和 `errors.As` 就能穿透错误链：

```go
type QueryError struct {
    Query string
    Err   error
}

func (e *QueryError) Error() string {
    return fmt.Sprintf("query %q: %v", e.Query, e.Err)
}

func (e *QueryError) Unwrap() error {
    return e.Err
}
```
