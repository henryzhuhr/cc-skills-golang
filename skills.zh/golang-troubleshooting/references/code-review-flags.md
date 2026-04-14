# 代码审查红旗

如果你在代码审查中看到这些，标记它们：

| 模式 | 为什么不好 |
| --- | --- |
| `result, _ := doSomething()` | 静默错误 — 后续产生神秘 bug |
| `go func() { }()` 没有 context | 无法取消，泄漏 goroutine |
| 没有 close 的 channel | 发送方退出时 goroutine 泄漏 |
| 循环中的 `time.After` | 内存泄漏（每次迭代分配 timer） |
| 没有 mutex 的全局 map | 数据竞态 |
| 热循环中的 `defer` | Deferred 调用堆积直到 return |
| 热路径中的 `json.Marshal` | 昂贵，导致 GC 压力 |
| `for range` 没有 `ok` 检查 | 错过 channel 关闭 |
| `var err *MyError; return err` | 接口 nil 陷阱 |
| `http.Get` 没有 timeout | 默认客户端没有超时 |
| `fmt.Errorf("...: %v", err)` | 使用 `%w` 保留错误链 |
| `:=` 遮蔽外部 `err` | 内部 err 是新变量，外部保持 nil |
| `func (c Counter) Lock()` | 值接收器复制 sync 类型 |
| goroutine 内部的 `wg.Add(1)` | 竞态：Wait() 可能在 Add() 之前返回 |
| `http.Error(...)` 没有 return | Handler 在错误后继续执行 |
| 从 0 开始的 `iota` 枚举 | 零值与第一个常量歧义 |
| `strings.Trim(s, "prefix")` | 剥离字符集合，而非子串 |
| 带 defer 的函数中的 `log.Fatal(err)` | `os.Exit` 跳过所有 deferred 清理 |
| `time.Time` 使用 `t1 == t2` | 使用 `.Equal()` — 单调时钟不同 |
| `rows, _ := db.Query(...)` 没有 Close | 泄漏数据库连接 |
| `close(ch)` 之后的 `ch <- val` | Panic — 只有发送方应该关闭 |
| 循环中的 `select { default: }` | 忙循环 — 不阻塞地燃烧 CPU |
| `int32(bigInt64)` | 静默截断 — 没有溢出检查 |
| `filepath.Join(base, userInput)` | 不能防止 `../` 路径遍历 |
| handler 中的 `regexp.MustCompile` | 每次调用都重新编译 — 移到包变量 |
| switch 中的 `fallthrough` | 无条件执行下一个 case |
