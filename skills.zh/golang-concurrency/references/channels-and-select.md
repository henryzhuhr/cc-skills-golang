# Channel 与 Select 模式

## goroutine 生命周期

绝不要在不知道它如何停止的情况下启动 goroutine。每个 goroutine 都必须回答：**它如何停止？**

```go
// ✗ 差 - 即抛即忘，没有停止或等待的办法
func startWorker() {
    go func() {
        for {
            doWork() // 一直运行，关闭时会泄漏
        }
    }()
}

// ✓ 好 - goroutine 遵守 context 取消，调用方可以等待
func startWorker(ctx context.Context) *sync.WaitGroup {
    var wg sync.WaitGroup
    wg.Add(1)
    go func() {
        defer wg.Done()
        for {
            select {
            case <-ctx.Done():
                return
            default:
                doWork(ctx)
            }
        }
    }()
    return &wg
}
```

### goroutine 边界处的 panic 恢复

goroutine 中的 panic 会让整个进程崩溃。在生产代码里，始终要在 goroutine 边界处恢复：

```go
go func() {
    defer func() {
        if r := recover(); r != nil {
            // ...
        }
    }()
    doWork(ctx)
}()
```

## Channel 方向

在函数签名中显式指定方向，以便在编译期防止误用：

```go
// ✗ 差 - 调用方可能误把它 close，或对只读 channel 发送
func consume(ch chan int) { ... }

// ✓ 好 - 编译器会强制正确使用
func produce(ch chan<- int) { ... } // 仅发送
func consume(ch <-chan int) { ... } // 仅接收
```

## Channel 关闭

channel **必须** 由发送者（producer）关闭，**绝不能** 由接收者关闭 - 否则如果发送者在关闭后继续写入，会触发 panic。

```go
// ✓ 好 - producer 完成后关闭
func generate(ctx context.Context) <-chan int {
    ch := make(chan int)
    go func() {
        defer close(ch) // 发送者关闭
        for i := 0; ; i++ {
            select {
            case ch <- i:
            case <-ctx.Done():
                return
            }
        }
    }()
    return ch
}
```

## 缓冲区大小

| 大小 | 适用场景 |
| --- | --- |
| 0（无缓冲） | 默认。同步发送者和接收者 - 当你需要交接保证时使用 |
| 1 | 信号 channel（`done := make(chan struct{}, 1)`），或发送者不应因单个待处理项而阻塞时 |
| N > 1 | 仅在经过测量并有充分理由时使用 - 需要在注释里说明为什么选 N，以及缓冲区满时会发生什么 |

```go
// ✓ 好 - 无缓冲，用于同步交接
ch := make(chan Result)

// ✓ 好 - 缓冲 1，用于信号
done := make(chan struct{}, 1)

// ✗ 可疑 - 随意设置的大缓冲会掩盖背压问题
// 需要在注释里解释。
ch := make(chan Task, 1000) // 为什么是 1000？满了怎么办？
```

## 使用 select 实现非阻塞通信

使用 `select` 来多路复用 channel 操作，并始终包含 `ctx.Done()`，以防止 goroutine 泄漏：

```go
func process(ctx context.Context, in <-chan Task, out chan<- Result) {
    for {
        select {
        case <-ctx.Done():
            return
        case task, ok := <-in:
            if !ok {
                return // channel 已关闭
            }
            result := handle(ctx, task)
            select {
            case out <- result:
            case <-ctx.Done():
                return
            }
        }
    }
}
```

## 绝不要在循环中使用 `time.After`

```go
// ✗ 差 - 每次迭代都会泄漏一个定时器，直到它触发
for {
    select {
    case msg := <-ch:
        handle(msg)
    case <-time.After(5 * time.Second): // 每次循环都会新建定时器 - 泄漏
        handleTimeout()
    }
}

// ✓ 好 - 复用同一个定时器
timer := time.NewTimer(5 * time.Second)
defer timer.Stop()
for {
    select {
    case msg := <-ch:
        if !timer.Stop() {
            <-timer.C
        }
        timer.Reset(5 * time.Second)
        handle(msg)
    case <-timer.C:
        handleTimeout()
        timer.Reset(5 * time.Second)
    }
}
```
