# 并发调试

## Goroutine 泄漏

**症状：** 内存缓慢增长、goroutine 数量增加、没有明显的 CPU 峰值。

**诊断：**

使用 pprof goroutine profile（参见 [pprof.md](./pprof.md)），加上 `?debug=2` 获取人类可读输出，然后寻找卡在 `chan receive` 中的 goroutine。

```go
// 编程式监控——记录 goroutine 数量来检测泄漏
go func() {
    for {
        log.Printf("goroutines: %d", runtime.NumGoroutine())
        time.Sleep(3 * time.Second)
    }
}()

// 在测试中，使用 goleak 检测 goroutine 泄漏
// import "go.uber.org/goleak"
// func TestMain(m *testing.M) { goleak.VerifyTestMain(m) }
```

**常见原因：**

```go
// 1. 未关闭的 channel——goroutine 永远阻塞
// 错误
for {
    job := <-jobs
    process(job)
}
// 正确
for {
    select {
    case job, ok := <-jobs:
        if !ok { return }
        process(job)
    case <-ctx.Done():
        return
    }
}

// 2. 忘记关闭响应体——泄漏 HTTP 连接
// 始终在 HTTP 调用后 defer resp.Body.Close()
// 参见 production-debug.md 中的正确模式。

// 3. 循环中的 time.After——每次迭代分配新 timer
// 错误
for {
    select {
    case <-time.After(time.Second):
        do()
    }
}
// 正确
ticker := time.NewTicker(time.Second)
defer ticker.Stop()
for {
    select {
    case <-ticker.C:
        do()
    case <-ctx.Done():
        return
    }
}
```

## 竞态条件

**症状：** 间歇性失败、"有时行有时不行"、不同机器上结果不同。

**诊断：** 竞态条件**必须**使用 `-race` 标志测试：

```bash
go test -race ./...
go run -race main.go
# 竞态检测器会使代码变慢约 10 倍，但能可靠发现数据竞态
```

**常见模式：**

- 没有 mutex 的共享 map
- 没有 atomic 的共享变量
- 初始化完成前发布引用
- go func() 访问外部变量而无同步

## 死锁

**症状：** 程序挂起、goroutine 卡在 "chan receive" 或 "mutex lock"。

**诊断：**

```bash
curl http://localhost:6060/debug/pprof/goroutine?debug=2

# 或编程方式
runtime.Stack(buf, true)
```

**常见模式：**

1. **循环等待**——A 等 B，B 等 A
2. **忘记的 channel 发送**——发送方 goroutine 已退出
3. **错误的加锁顺序**——始终按相同顺序获取锁
