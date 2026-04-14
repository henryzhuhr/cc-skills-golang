# 性能故障排查

## CPU 分析

使用 pprof CPU profile 捕获 30 秒样本（命令参考 [pprof.md](./pprof.md)），然后使用 `top`、`web` 或 `list funcName` 检查。

**常见的 CPU 消耗者：**

1. 热路径中的 JSON marshal/unmarshal — 预分配缓冲区，使用更快的库
2. 关键路径中的反射
3. 不必要的分配 — 使用 sync.Pool
4. 嵌套循环中隐藏的 O(n^2)
5. 过多系统调用 — 批量操作

## 内存分析

使用 pprof 堆 profile（参考 [pprof.md](./pprof.md)）。使用 `go tool pprof -base heap1.prof heap2.prof` 比较不同时间的堆快照以找到增长。使用逃逸分析（参考 [diagnostic-tools.md](./diagnostic-tools.md)）找到热路径中意外的堆分配。

**常见内存泄漏：**

1. 没有淘汰策略的无界缓存
2. 循环中增长的 slice（忘记重置）
3. 从未清理的全局 map
4. 循环中的字符串拼接（使用 `strings.Builder`）
5. 大型结构体按值传递

## 锁争用

**症状：** CPU 高但吞吐量低、延迟随负载增加、多核无帮助。

**在代码中启用分析：**

```go
runtime.SetMutexProfileFraction(1)
runtime.SetBlockProfileRate(1)
```

然后使用 pprof mutex 和 block profile（参考 [pprof.md](./pprof.md)）。

**解决方案：**

1. 缩小临界区 — 持有锁的时间最小化
2. 分片 — 不同数据使用多个锁
3. `sync.Map` — 适用于读多写少的工作负载
4. `atomic` — 适用于简单计数器
5. `RWMutex` — 当读远多于写时
