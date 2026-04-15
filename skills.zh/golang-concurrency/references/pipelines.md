# Pipeline 和 Worker Pool

## Pipeline 模式

Pipeline 是一系列通过 channel 相连的阶段，每个阶段都是一个 goroutine（或一组 goroutine），它会：

1. 从上游 channel 接收值
2. 处理每个值
3. 将结果发送到下游 channel

```go
// 阶段 1：生成整数
func generate(ctx context.Context, nums ...int) <-chan int {
    out := make(chan int)
    go func() {
        defer close(out)
        for _, n := range nums {
            select {
            case out <- n:
            case <-ctx.Done():
                return
            }
        }
    }()
    return out
}

// 阶段 2：对每个整数求平方
func square(ctx context.Context, in <-chan int) <-chan int {
    out := make(chan int)
    go func() {
        defer close(out)
        for n := range in {
            select {
            case out <- n * n:
            case <-ctx.Done():
                return
            }
        }
    }()
    return out
}

// 用法
func main() {
    ctx, cancel := context.WithCancel(context.Background())
    defer cancel()

    ch := generate(ctx, 2, 3, 4)
    results := square(ctx, ch)

    for v := range results {
        fmt.Println(v) // 4, 9, 16
    }
}
```

**Pipeline 的关键规则**：

- Pipeline 阶段 **必须** 接受并尊重 context 取消 - 每个阶段都必须对 `ctx.Done()` 进行 select，以避免在提前取消时泄漏 goroutine
- 生产者（第一阶段）关闭它的输出 channel；之后的每个阶段关闭自己的输出
- 绝不要在 pipeline 阶段中创建无上限的 goroutine
- 除非经过测量并确实需要吞吐量，否则使用无缓冲 channel

## Fan-Out / Fan-In

**Fan-out**：多个 goroutine 从同一个 channel 读取，以并行化 CPU 密集型工作。**Fan-in**：多个 channel 合并为一个输出 channel。

```go
// Fan-out：N 个 worker 从同一个输入 channel 读取
func fanOut(ctx context.Context, in <-chan Task, workers int) <-chan Result {
    out := make(chan Result)
    var wg sync.WaitGroup

    for i := 0; i < workers; i++ {
        wg.Add(1)
        go func() {
            defer wg.Done()
            for task := range in {
                select {
                case out <- process(ctx, task):
                case <-ctx.Done():
                    return
                }
            }
        }()
    }

    go func() {
        wg.Wait()
        close(out)
    }()
    return out
}
```

```go
// Fan-in：将多个 channel 合并为一个
func fanIn(ctx context.Context, channels ...<-chan Result) <-chan Result {
    out := make(chan Result)
    var wg sync.WaitGroup

    for _, ch := range channels {
        wg.Add(1)
        go func(c <-chan Result) {
            defer wg.Done()
            for v := range c {
                select {
                case out <- v:
                case <-ctx.Done():
                    return
                }
            }
        }(ch)
    }

    go func() {
        wg.Wait()
        close(out)
    }()
    return out
}
```

## 使用 errgroup 的 Worker Pool

Fan-out worker **应该** 使用 `errgroup.SetLimit` 来限制并发。对于大多数场景，`errgroup.SetLimit` 可以替代手写的 worker pool：

```go
func processAll(ctx context.Context, tasks []Task) error {
    g, ctx := errgroup.WithContext(ctx)
    g.SetLimit(10) // 最多 10 个并发 worker

    for _, task := range tasks {
        g.Go(func() error {
            return process(ctx, task)
        })
    }
    return g.Wait()
}
```

只有在你需要以下能力时，才使用手写 worker pool：

- 每个 worker 的状态（连接、缓冲区）
- 自定义背压或优先级调度
- 带着正在执行的任务进行优雅排空

## 使用 Semaphore 进行有界并发

当你需要细粒度并发控制，但不想使用 errgroup 时：

```go
func processAll(ctx context.Context, items []Item) error {
    sem := make(chan struct{}, 10) // 10 个令牌的 semaphore
    var wg sync.WaitGroup

    for _, item := range items {
        wg.Add(1)
        sem <- struct{}{} // 获取令牌
        go func(item Item) {
            defer wg.Done()
            defer func() { <-sem }() // 释放令牌
            process(ctx, item)
        }(item)
    }
    wg.Wait()
    return nil
}
```

当需要错误传播时，优先使用 `errgroup.SetLimit`，而不是这种模式。

## Pipeline 替代方案

### Go 1.23+ 迭代器（range-over-func）

对于不需要并发的进程内数据转换，迭代器可以避免 goroutine 和 channel 的开销：

```go
func Filter[T any](seq iter.Seq[T], pred func(T) bool) iter.Seq[T] {
    return func(yield func(T) bool) {
        for v := range seq {
            if pred(v) {
                if !yield(v) {
                    return
                }
            }
        }
    }
}

func Map[T, U any](seq iter.Seq[T], f func(T) U) iter.Seq[U] {
    return func(yield func(U) bool) {
        for v := range seq {
            if !yield(f(v)) {
                return
            }
        }
    }
}
```

在以下场景使用迭代器：

- 处理是 CPU 密集型，且无法从并行中获益
- 你想要惰性求值，但不想承担 goroutine 开销
- 数据源本身已经是顺序的（slice、数据库游标）

在以下场景使用 goroutine + channel pipeline：

- 阶段涉及 I/O（网络、磁盘），并发可以带来收益
- 你需要跨 CPU 核心的真正并行
- 各阶段的吞吐特性不同

### samber/ro

`samber/ro` 为只读集合提供了流式、类型安全的 pipeline API：

```go
import "github.com/samber/ro"

emails, _ := ro.Collect( // 忽略错误
    ro.Pipe(
        ro.FromSlice(users),
        ro.Filter(func(u User) bool { return u.Active }),
        ro.Map(func(u User) string { return u.Email }),
    ),
)

```

对于能受益于流式 API 的顺序数据转换，使用 `samber/ro`。如果需要，它也可能支持并行处理。

## goroutine 泄漏检测

goroutine 泄漏 **应该** 在测试中使用 goleak 检测。使用 `go.uber.org/goleak` 的 `TestMain` 来捕获所有测试中的泄漏 goroutine：

```go
func TestMain(m *testing.M) {
    goleak.VerifyTestMain(m)
}
```

## 常见 Pipeline 错误

| 错误 | 修复 |
| --- | --- |
| pipeline 阶段缺少 `ctx.Done()` | 始终在 context 上 select，以允许取消 |
| 没有关闭输出 channel | 生产者必须 `defer close(out)` |
| 无上限地启动 goroutine | 使用 `errgroup.SetLimit` 或 semaphore |
| 通过 channel 发送可变数据 | 发送副本或不可变值 |
| 没有 select 的阻塞发送 | 将 channel 发送包裹在带有 `ctx.Done()` 的 select 中 |

→ 参见 `samber/cc-skills-golang@golang-concurrency` 技能，了解 sync 原语和 channel 模式。
