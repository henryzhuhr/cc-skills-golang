# 并发调试

## Goroutine 泄漏

**症状：** 内存缓慢增长、goroutine 数量增加、无明显 CPU 峰值。

**诊断：**

使用 pprof goroutine profile（参考 [pprof.md](./pprof.md)）配合 `?debug=2` 获取人类可读输出，然后查找卡在 `chan receive` 中的 goroutine。

```go
// 程序化监控 — 记录 goroutine 数量以检测泄漏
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
// 1. 未关闭的 channel — goroutine 永远阻塞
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

// 2. 忘记关闭响应体 — 泄漏 HTTP 连接
// 始终在 HTTP 调用后 defer resp.Body.Close()。
// 参考 production-debug.md 获取正确模式。

// 3. 循环中的 time.After — 每次迭代分配新 timer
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

**症状：** 间歇性失败、「有时成功有时失败」、不同机器上结果不同。

**诊断：** 竞态条件**必须**使用 `-race` 标志测试：

```bash
go test -race ./...
go run -race main.go
# 竞态检测器使代码慢约 10 倍，但可靠地发现数据竞态
```

**常见模式：**

- 没有 mutex 的共享 map
- 没有 atomic 的共享变量
- 初始化前发布引用
- go func() 访问外部变量无同步

## 死锁

**症状：** 程序挂起，goroutine 卡在 "chan receive" 或 "mutex lock"。

**诊断：**

```bash
curl http://localhost:6060/debug/pprof/goroutine?debug=2

# 或程序化方式
runtime.Stack(buf, true)
```

**常见模式：**

1. **循环等待** — A 等待 B，B 等待 A
2. **忘记 channel 发送** — 发送方 goroutine 已退出
3. **错误的锁顺序** — 始终以相同顺序获取锁
