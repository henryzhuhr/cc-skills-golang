# 取消、超时与截止时间

## 取消

`context.WithCancel` 会返回一个派生的 context 和一个 `cancel` 函数。调用 `cancel()` 时，context 的 `Done()` 通道会关闭，通知所有监听者停止。

```go
func processItems(ctx context.Context, items []Item) error {
    ctx, cancel := context.WithCancel(ctx)
    defer cancel() // 始终 defer cancel，以释放资源

    errCh := make(chan error, len(items))
    for _, item := range items {
        go func(item Item) {
            errCh <- processOne(ctx, item)
        }(item)
    }

    for range items {
        if err := <-errCh; err != nil {
            cancel() // 出现第一个错误时取消其余 goroutine
            return fmt.Errorf("processing items: %w", err)
        }
    }
    return nil
}
```

### 为什么 `defer cancel()` 很重要

每个 `WithCancel`、`WithTimeout` 和 `WithDeadline` 都会分配内部资源（定时器、goroutine）。必须通过 `defer` 调用 `cancel()`，以避免资源泄漏。即使 context 最终会自己过期，也要始终 defer cancel。

```go
// ✗ 不佳 - 从未调用 cancel，会导致资源泄漏
func fetch(ctx context.Context) error {
    ctx, _ = context.WithTimeout(ctx, 5*time.Second)
    return doWork(ctx)
}

// ✓ 正确 - 立即 defer cancel
func fetch(ctx context.Context) error {
    ctx, cancel := context.WithTimeout(ctx, 5*time.Second)
    defer cancel()
    return doWork(ctx)
}
```

## 超时与截止时间

### `context.WithTimeout` - 相对时长

```go
func (s *UserService) GetUser(ctx context.Context, id string) (*User, error) {
    ctx, cancel := context.WithTimeout(ctx, 3*time.Second)
    defer cancel()

    return s.repo.FindByID(ctx, id)
}
```

### `context.WithDeadline` - 绝对时间点

```go
func (s *BatchService) ProcessBatch(ctx context.Context, batch Batch) error {
    // 批处理必须在 SLA 截止时间前完成
    ctx, cancel := context.WithDeadline(ctx, batch.SLADeadline)
    defer cancel()

    for _, item := range batch.Items {
        if err := s.process(ctx, item); err != nil {
            return fmt.Errorf("processing batch item %s: %w", item.ID, err)
        }
    }
    return nil
}
```

### 嵌套超时始终采用更短的截止时间

如果父 context 的超时是 5s，而你创建了一个 10s 的子 context，那么子 context 仍会在 5s 时过期。更短的截止时间始终胜出。

```go
// 父 context 只有 2s 超时 - 子 context 的 10s 实际上会被忽略
parentCtx, cancel := context.WithTimeout(ctx, 2*time.Second)
defer cancel()

childCtx, childCancel := context.WithTimeout(parentCtx, 10*time.Second)
defer childCancel()
// childCtx 会在 2s 后过期，而不是 10s
```

## 监听取消

### `select` 模式

在 `select` 语句中使用 `ctx.Done()`，即可在处理其他工作时同时响应取消：

```go
func poll(ctx context.Context, interval time.Duration) error {
    ticker := time.NewTicker(interval)
    defer ticker.Stop()

    for {
        select {
        case <-ctx.Done():
            return ctx.Err() // context.Canceled 或 context.DeadlineExceeded
        case <-ticker.C:
            if err := doWork(ctx); err != nil {
                return fmt.Errorf("polling: %w", err)
            }
        }
    }
}
```

### 在循环中检查取消

对于 CPU 密集型工作，定期检查 `ctx.Err()`：

```go
func processLargeDataset(ctx context.Context, items []Item) error {
    for i, item := range items {
        if ctx.Err() != nil {
            return fmt.Errorf("processing interrupted after %d/%d items: %w", i, len(items), ctx.Err())
        }
        process(item)
    }
    return nil
}
```

## `context.AfterFunc`（Go 1.21+）

注册一个回调：当 context 被取消时，它会在自己的 goroutine 中运行。适用于无需阻塞主流程的清理操作。

```go
func watchResource(ctx context.Context, res *Resource) {
    stop := context.AfterFunc(ctx, func() {
        // ctx 被取消时，会在新的 goroutine 中运行
        res.Release()
    })

    // 如果不再需要这个回调，可以取消它：
    // stop() 在回调成功取消时返回 true
    _ = stop
}
```

## `context.WithoutCancel`（Go 1.21+）

创建一个子 context：父 context 被取消时，它不会被取消。适用于请求结束后仍必须继续的后台工作 - 例如异步日志、审计轨迹或投递后续任务。

```go
func (h *Handler) CreateOrder(w http.ResponseWriter, r *http.Request) {
    ctx := r.Context()

    order, err := h.orderService.Create(ctx, req)
    if err != nil {
        // handle error
        return
    }

    // 即使客户端断开，审计日志也必须完成。
    // WithoutCancel 会保留 context 值（trace_id），但会分离取消信号。
    auditCtx := context.WithoutCancel(ctx)
    go h.auditService.LogOrderCreated(auditCtx, order)

    w.WriteHeader(http.StatusCreated)
}
```

如果没有 `WithoutCancel`，你就只能在 `ctx`（handler 返回时会被取消，导致后台工作中断）和 `context.Background()`（会丢失 trace_id 等值）之间二选一。`WithoutCancel` 两者兼得：保留值，同时分离取消。
