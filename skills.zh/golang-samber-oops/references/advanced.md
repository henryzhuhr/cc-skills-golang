# samber/oops — 高级模式

## 断言

使用断言进行不变量检查（谨慎使用 — 断言会 panic）：

```go
func ProcessPayment(amount int) error {
    return oops.
        In("payment-service").
        Recover(func() {
            oops.Assertf(amount > 0, "amount must be positive, got %d", amount)
            oops.Assert(amount < 1_000_000)
            // ... 支付逻辑
        })
}
```

断言在 Go 中应该很少使用。仅将它们用于真正不可能的状态 — 这些状态表明存在 bug。

## 配置

```go
oops.StackTraceMaxDepth = 20          // 调整堆栈跟踪深度
oops.SourceFragmentsHidden = false    // 启用源代码片段
loc, _ := time.LoadLocation("America/New_York")
oops.Local = loc                      // 设置错误时间戳的时区
```

## 日志器集成

`samber/oops` 可与任何日志器配合使用。错误结构体提供提取结构化数据的方法：

```go
oopsErr := err.(oops.OopsError)
fmt.Println("operation failed",
    "code", oopsErr.Code(),
    "domain", oopsErr.Domain(),
    "user_id", oopsErr.User(),
    "error", oopsErr,
)

// 使用 slog
slog.Error(err.Error(), slog.Any("error", err))

// 使用 zerolog（可用格式化器）
log.Error().Err(err).Msg("operation failed")

// 使用 logrus（可用格式化器）
log.WithError(err).Error("operation failed")
```
