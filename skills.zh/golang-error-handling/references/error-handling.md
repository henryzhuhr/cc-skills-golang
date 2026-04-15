# 错误处理模式与日志

## 单次处理规则

每个错误都必须且只能被处理一次：要么记录日志，要么返回，绝不能两者都做。两者都做会造成重复日志条目，并让调试更困难。

```go
// ✗ 不佳：既记录日志又返回同一个错误（重复噪音）
func processOrder(id string) error {
    err := chargeCard(id)
    if err != nil {
        log.Printf("failed to charge card: %v", err)
        return fmt.Errorf("charging card: %w", err)
    }
    return nil
}

// ✓ 正确：带上下文返回，让调用方决定如何处理
func processOrder(id string) error {
    err := chargeCard(id)
    if err != nil {
        return oops.
            With("order_id", id).
            Wrapf(err, "charging card")
    }
    return nil
}

// ✓ 正确：在顶层处理（HTTP handler、main 等）
func handleOrder(w http.ResponseWriter, r *http.Request) {
    err := processOrder(r.FormValue("id"))
    if err != nil {
        slog.Error("order failed", "error", err)
        http.Error(w, "internal error", http.StatusInternalServerError)
        return
    }
    w.WriteHeader(http.StatusOK)
}
```

## panic 和 recover

### 何时使用 panic

panic 只能用于真正不可恢复的状态：程序员错误、不可能发生的情况，或已经损坏的不变量。绝不要把 panic 用在网络超时或缺少文件这类可预期失败上。

```go
// ✓ 可接受：初始化阶段的程序员错误
func MustCompileRegex(pattern string) *regexp.Regexp {
    re, err := regexp.Compile(pattern)
    if err != nil {
        panic(fmt.Sprintf("invalid regex %q: %v", pattern, err))
    }
    return re
}

// ✗ 不佳：把正常失败交给 panic
func GetUser(id string) *User {
    user, err := db.Find(id)
    if err != nil {
        panic(err) // 调用方无法优雅恢复
    }
    return user
}
```

### 从 panic 恢复

在 goroutine 边界（HTTP handler、worker goroutine）里的 deferred 函数中使用 `recover`，防止某个 panic 把整个进程带崩。

```go
func safeHandler(next http.Handler) http.Handler {
    return http.HandlerFunc(func(w http.ResponseWriter, r *http.Request) {
        defer func() {
            if r := recover(); r != nil {
                slog.Error("panic recovered",
                    "panic", r,
                    "stack", string(debug.Stack()),
                )
                http.Error(w, "internal error", http.StatusInternalServerError)
            }
        }()
        next.ServeHTTP(w, r)
    })
}
```

如果需要使用 `samber/oops` 进行结构化 panic 恢复，参见 `samber/cc-skills-golang@golang-samber-oops` skill。

<a id="why-use-samberoops"></a>
## 为什么使用 `samber/oops`

- **堆栈跟踪**：你只看到 `"connection refused"`，但还需要知道它最初是从哪里产生的
- **结构化上下文**：把用户 ID、租户 ID 或请求元数据直接附加到错误上
- **错误代码**：用于监控仪表盘的机器可读标识符
- **公私分离**：给终端用户展示的安全消息
- ...

`samber/oops` 是一个可以直接替换的方案，正好填补这些空缺。每个 `oops` 错误都实现标准 `error` 接口，能与 `errors.Is`/`errors.As` 协作，并且会附带结构化属性：

```go
// ✗ 之前：标准错误，没有上下文
func (s *OrderService) CreateOrder(ctx context.Context, req CreateOrderReq) error {
    err := s.db.Insert(ctx, req.Order)
    if err != nil {
        return fmt.Errorf("inserting order: %w", err)
    }
    return nil
}

// ✓ 之后：samber/oops，带丰富上下文便于调试
func (s *OrderService) CreateOrder(ctx context.Context, req CreateOrderReq) error {
    err := s.db.Insert(ctx, req.Order)
    if err != nil {
        return oops.
            In("order-service").
            Code("order_insert_failed").
            User(req.UserID).
            With("order_id", req.Order.ID).
            Wrapf(err, "inserting order")
    }
    return nil
}
```

当这个错误被记录时，你会得到堆栈跟踪、用户 ID、订单 ID、domain、错误码以及完整错误链，全部都是结构化且可被机器解析的。

## 使用 `slog` 记录错误

→ 参见 `samber/cc-skills-golang@golang-observability` skill，获取完整的结构化日志指南，包括 `slog` 配置、日志级别、日志处理器、HTTP 中间件和成本考量。
