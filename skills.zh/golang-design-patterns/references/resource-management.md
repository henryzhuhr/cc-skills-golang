# 资源管理模式

## 立即 defer Close

`defer Close()` MUST 在打开资源后立刻调用 - 绝不要延后。这能防止后续修改代码时新增返回路径导致资源泄漏：

```go
// Good — defer is right next to open
f, err := os.Open(path)
if err != nil {
    return err
}
defer f.Close()

// Bad — Close() is far from Open(), easy to forget when adding early returns
f, err := os.Open(path)
if err != nil {
    return err
}
// ... 50 lines of code ...
f.Close() // might never run if a new return is added above
```

这适用于所有可关闭的资源：文件、SQL rows、HTTP response body、gzip reader、包装 reader 的 bufio scanner 等。

```go
resp, err := http.Get(url)
if err != nil {
    return err
}
defer resp.Body.Close()

rows, err := db.QueryContext(ctx, query)
if err != nil {
    return err
}
defer rows.Close()
```

## `runtime.AddCleanup` 优于 `runtime.SetFinalizer`

`runtime.AddCleanup` SHOULD 优先于 `runtime.SetFinalizer`（Go 1.24+）：

```go
type Resource struct {
    handle uintptr
}

func NewResource() *Resource {
    r := &Resource{handle: acquireHandle()}
    runtime.AddCleanup(r, func(handle uintptr) {
        releaseHandle(handle)
    }, r.handle)
    return r
}
```

优先使用 `AddCleanup` 的原因是：

- 可以为同一个对象附加多个 cleanup
- cleanup 函数接收的是值的副本，而不是对象本身 - 不会有对象复活风险
- 即使对象处于循环引用中，cleanup 也会运行

## 资源池

资源池 SHOULD 使用固定容量的 channel 来实现有界分配。使用基于 channel 的池或 `sync.Pool` 来管理消费者之间的有限资源。始终设置最大大小：

```go
type ConnPool struct {
    conns chan *Conn
}

func NewConnPool(maxSize int, factory func() (*Conn, error)) (*ConnPool, error) {
    pool := &ConnPool{
        conns: make(chan *Conn, maxSize),
    }
    // Pre-fill with initial connections
    for range maxSize {
        conn, err := factory()
        if err != nil {
            return nil, fmt.Errorf("creating connection: %w", err)
        }
        pool.conns <- conn
    }
    return pool, nil
}

func (p *ConnPool) Get(ctx context.Context) (*Conn, error) {
    select {
    case conn := <-p.conns:
        return conn, nil
    case <-ctx.Done():
        return nil, ctx.Err()
    }
}

func (p *ConnPool) Put(conn *Conn) {
    select {
    case p.conns <- conn:
    default:
        conn.Close() // pool is full, discard
    }
}
```

## 优雅关闭

优雅关闭 MUST 使用 `signal.NotifyContext` 实现干净终止。所有资源（连接、文件、通道）在进程退出前都 MUST 被清理。使用 `os/signal` 和 context 取消：

```go
func main() {
    ctx, stop := signal.NotifyContext(context.Background(),
        syscall.SIGINT, syscall.SIGTERM,
    )
    defer stop()

    srv := &http.Server{Addr: ":8080", Handler: router}

    // Start server in background
    go func() {
        if err := srv.ListenAndServe(); err != nil && err != http.ErrServerClosed {
            slog.Error("server error", "error", err)
        }
    }()

    slog.Info("server started", "addr", ":8080")

    // Wait for interrupt signal
    <-ctx.Done()
    slog.Info("shutting down...")

    // Give outstanding requests time to complete
    shutdownCtx, cancel := context.WithTimeout(context.Background(), 30*time.Second)
    defer cancel()

    if err := srv.Shutdown(shutdownCtx); err != nil {
        slog.Error("shutdown error", "error", err)
    }

    // Close other resources: database connections, message queues, etc.
    db.Close()
    slog.Info("shutdown complete")
}
```

这种模式适用于任何长运行服务 - gRPC 服务器、消息消费者、后台 worker。关键点是：

1. 使用 `signal.NotifyContext` 捕获操作系统信号
2. 在 goroutine 中启动服务器
3. 阻塞等待 context 取消
4. 使用带超时的 shutdown 来清理正在处理中的请求
5. 按顺序关闭所有剩余资源

关于 goroutine 关闭模式，请参见 `samber/cc-skills-golang@golang-concurrency` 技能。
