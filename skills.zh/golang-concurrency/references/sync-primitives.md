# Sync 原语深度解析

## sync.Mutex

使用独占访问来保护共享状态。**必须** 尽可能缩短持锁时间 - 绝不要在 I/O、网络调用或 channel 操作期间持有 mutex。

```go
type SafeCache struct {
    mu    sync.Mutex
    items map[string]string
}

func (c *SafeCache) Get(key string) (string, bool) {
    c.mu.Lock()
    defer c.mu.Unlock()
    v, ok := c.items[key]
    return v, ok
}

func (c *SafeCache) Set(key, value string) {
    c.mu.Lock()
    defer c.mu.Unlock()
    c.items[key] = value
}
```

### 嵌入约定

将 mutex 作为未导出的字段嵌入，并直接放在它所保护的字段上方：

```go
type Registry struct {
    mu      sync.Mutex // 保护 entries
    entries map[string]Entry
}
```

## sync.RWMutex

当读远多于写时，**应该** 使用它。多个 goroutine 可以同时持有 `RLock`；`Lock` 是独占的。

```go
type Config struct {
    mu     sync.RWMutex
    values map[string]string
}

func (c *Config) Get(key string) string {
    c.mu.RLock()
    defer c.mu.RUnlock()
    return c.values[key]
}

func (c *Config) Set(key, value string) {
    c.mu.Lock()
    defer c.mu.Unlock()
    c.values[key] = value
}
```

**陷阱**：不要把 RLock 升级成 Lock - 这会死锁。先释放 RLock，再获取 Lock。

## sync/atomic

用于简单值的无锁操作。对于简单计数器操作，**应该** 优先于 Mutex。对于低竞争的计数器和标志位，它比 mutex 更快。

```go
// ✓ 好 - 对简单计数器使用 atomic
var requestCount atomic.Int64

func handleRequest() {
    requestCount.Add(1)
}

func getCount() int64 {
    return requestCount.Load()
}
```

```go
// ✓ 好 - 用 atomic.Bool 表示关闭标志
var shuttingDown atomic.Bool

func shutdown() {
    shuttingDown.Store(true)
}

func isRunning() bool {
    return !shuttingDown.Load()
}
```

Go 1.19+ 提供了具名原子类型（`atomic.Int64`、`atomic.Bool`、`atomic.Pointer[T]`）- 优先使用这些，而不是原始的 `atomic.AddInt64` / `atomic.LoadInt64`。

## sync.Map

**应该** 仅用于写一次、读多次的模式。它针对两种常见模式做了优化：（1）键只写入一次并被读取很多次，（2）多个 goroutine 读写彼此不重叠的键集。对于其他模式，普通 `map` + `sync.RWMutex` 更快。

```go
var cache sync.Map

func Get(key string) (any, bool) {
    return cache.Load(key)
}

func Set(key string, value any) {
    cache.Store(key, value)
}

func GetOrSet(key string, compute func() any) any {
    if v, ok := cache.Load(key); ok {
        return v
    }
    v, _ := cache.LoadOrStore(key, compute())
    return v
}
```

**何时不要使用 `sync.Map`**：当你需要遍历、获取长度，或者写入频繁且键高度重叠时。此时请改用 `sync.RWMutex` + `map`。

## sync.Pool

复用临时对象以减少 GC 压力。**绝不能** 存储指向栈上分配对象的指针。池中的对象可能在任何 GC 周期被回收 - 不要存储持久状态。

```go
var bufPool = sync.Pool{
    New: func() any {
        return new(bytes.Buffer)
    },
}

func process(data []byte) string {
    buf := bufPool.Get().(*bytes.Buffer)
    defer func() {
        buf.Reset()
        bufPool.Put(buf)
    }()

    buf.Write(data)
    // ... 转换 ...
    return buf.String()
}
```

**规则**：

- 在 `Put()` 前始终 `Reset()` - 返回脏对象会导致 bug
- 不要假设从 `Get()` 拿到的对象是清空的 - 只有池为空时 `New` 函数才会运行
- 最适合短生命周期、频繁分配的对象（缓冲区、编码器、临时结构体）

## sync.Once

**必须** 用于一次性初始化。无论有多少 goroutine 并发调用，都只会执行一次。它在设计上就是线程安全的。

```go
type DBClient struct {
    initOnce  sync.Once
    closeOnce sync.Once
    conn      *sql.DB
}

func (c *DBClient) getConn() *sql.DB {
    c.initOnce.Do(func() {
        var err error
        c.conn, err = sql.Open("postgres", dsn)
        if err != nil {
            panic(fmt.Sprintf("db init: %v", err))
        }
    })
    return c.conn
}

func (c *DBClient) Close() error {
    var err error
    c.closeOnce.Do(func() {
        err = c.conn.Close()
    })
    return err
}
```

Go 1.21+ 还提供了 `sync.OnceFunc`、`sync.OnceValue` 和 `sync.OnceValues`，适用于更简单的场景：

```go
var loadConfig = sync.OnceValue(func() *Config {
    cfg, err := parseConfig("config.yaml")
    if err != nil {
        panic(err)
    }
    return cfg
})

// 用法: cfg := loadConfig()
```

## sync.WaitGroup

协调 goroutine 的完成。`Add` 要在启动 goroutine 之前调用，`Done` 在 goroutine 内部调用，`Wait` 在调用方中调用。

```go
func processAll(ctx context.Context, items []Item) {
    var wg sync.WaitGroup
    for _, item := range items {
        wg.Add(1) // 必须在 go 之前 Add
        go func(item Item) {
            defer wg.Done()
            process(ctx, item)
        }(item)
    }
    wg.Wait() // 阻塞直到所有 goroutine 完成
}
```

```go
// ✗ 差 - 在 goroutine 内部 Add（竞态：Wait 可能在 Add 运行前返回）
go func() {
    wg.Add(1)
    defer wg.Done()
    process(item)
}()
```

### Go 1.24+: wg.Go()

Go 1.24 引入了 `wg.Go()`，可以去掉手写的 `Add` / `Done` 记账：

```go
func processAll(ctx context.Context, items []Item) error {
    var wg sync.WaitGroup
    var mu sync.Mutex
    var lastErr error

    for _, item := range items {
        item := item // 可选，Go 1.22+ 起（按迭代作用域）
        wg.Go(func() {
            if err := process(ctx, item); err != nil {
                mu.Lock()
                lastErr = err
                mu.Unlock()
            }
        })
    }

    wg.Wait()
    return lastErr
}
```

**`wg.Go()` 的好处**：

- 不会忘记 `Add` 或 `Done`
- API 更简洁，出错更少
- 语义更清晰：表示“并发执行这件事”
- 在内部自动处理 Add / Done

**适用场景**：Go 1.24+ 项目中，所有并发工作都需要完成，并且你希望代码更简洁。

## golang.org/x/sync/singleflight

对相同 key 的并发调用进行去重。当多个 goroutine 同时请求同一个资源时，只有一个会执行，其余 goroutine 等待并共享结果。

```go
var group singleflight.Group

func GetUser(ctx context.Context, id string) (*User, error) {
    v, err, _ := group.Do(id, func() (any, error) {
        // 对于给定 id，只有一个 goroutine 会执行这里
        return db.QueryUser(ctx, id)
    })
    if err != nil {
        return nil, err
    }
    return v.(*User), nil
}
```

**使用场景**：防止缓存击穿、对昂贵的查询（DB、API）去重、受限速的外部服务调用。

## golang.org/x/sync/errgroup

带错误传播的 goroutine 组。返回任意 goroutine 的第一个错误。使用 `WithContext` 时，会在第一个错误出现时取消其余 goroutine。

```go
func fetchAll(ctx context.Context, urls []string) ([]Response, error) {
    g, ctx := errgroup.WithContext(ctx) // 出现第一个错误时取消兄弟 goroutine
    results := make([]Response, len(urls))

    for i, url := range urls {
        g.Go(func() error {
            resp, err := fetch(ctx, url)
            if err != nil {
                return fmt.Errorf("fetching %s: %w", url, err)
            }
            results[i] = resp // 安全：每个 goroutine 只写自己的索引
            return nil
        })
    }

    if err := g.Wait(); err != nil {
        return nil, err
    }
    return results, nil
}
```

### 使用 SetLimit 限制并发

**应该** 使用 `SetLimit` 来限制并发，避免无上限地启动 goroutine。

```go
g, ctx := errgroup.WithContext(ctx)
g.SetLimit(10) // 最多 10 个 goroutine 同时运行

for _, task := range tasks {
    g.Go(func() error {
        return process(ctx, task)
    })
}
return g.Wait()
```

这在大多数场景下可以替代手写的 worker pool。

→ 参见 `samber/cc-skills-golang@golang-concurrency` 技能，了解高层模式和决策树。
