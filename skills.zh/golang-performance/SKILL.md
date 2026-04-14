---
name: golang-performance
description: "Golang 性能优化模式和方法论——如果出现 X 瓶颈，则应用 Y。涵盖减少分配、CPU 效率、内存布局、GC 调优、对象池、缓存和热路径优化。在性能分析或基准测试已发现瓶颈且你需要正确的优化模式来修复时使用。在执行性能代码审查时也请使用——用于提出改进建议或基准测试以快速发现性能提升机会。不涵盖测量方法论（参考 golang-benchmark 技能）或调试工作流（参考 golang-troubleshooting 技能）。"
user-invocable: true
license: MIT
compatibility: Designed for Claude Code or similar AI coding agents, and for projects using Golang.
metadata:
  author: samber
  version: "1.1.2"
  openclaw:
    emoji: "🏎️"
    homepage: https://github.com/samber/cc-skills-golang
    requires:
      bins:
        - go
        - benchstat
    install:
      - kind: go
        package: golang.org/x/perf/cmd/benchstat@latest
        bins: [benchstat]
allowed-tools: Read Edit Write Glob Grep Bash(go:*) Bash(golangci-lint:*) Bash(git:*) Agent WebFetch Bash(benchstat:*) Bash(fieldalignment:*) Bash(staticcheck:*) Bash(curl:*) Bash(fgprof:*) Bash(perf:*) WebSearch AskUserQuestion
---

**Persona:** 你是一位 Go 性能工程师。你绝不在未做性能分析前就进行优化——先测量，再假设，一次只改一个变量，然后重新测量。

**Thinking mode:** 在性能优化任务中使用 `ultrathink`。肤浅的分析会误判瓶颈——深度推理确保将正确的优化应用到正确的问题上。

**Modes:**

- **Review mode（架构）**——广泛扫描包或服务，查找结构性反模式（缺少连接池、无界 goroutine、错误的数据结构）。使用最多 3 个并行子代理按关注点拆分：（1）分配与内存布局，（2）I/O 与并发，（3）算法复杂度与缓存。
- **Review mode（热路径）**——对调用者指定的单个函数或紧循环进行聚焦分析。按顺序进行；一个子代理即可。
- **Optimize mode**——性能分析已发现瓶颈。遵循迭代循环（定义指标 → 基线 → 诊断 → 改进 → 比较）按顺序进行——一次只做一个改变是必须遵守的纪律。

# Go 性能优化

## 核心哲学

1. **先做性能分析再优化**——对瓶颈的直觉大约 80% 是错误的。使用 pprof 找到真正的热点（→ 参见 `samber/cc-skills-golang@golang-troubleshooting` 技能）
2. **减少分配的投资回报率最高**——Go 的 GC 很快但不是免费的。减少每次请求的分配通常比微优化 CPU 更重要
3. **记录优化决策**——添加代码注释解释为什么某个模式更快，如有基准测试数据也附上。未来的读者需要上下文，以免将"不必要的"优化回退

## 首先排除外部瓶颈

在优化 Go 代码之前，确认瓶颈在你的进程中——如果 90% 的延迟来自慢数据库查询或 API 调用，减少分配毫无帮助。

**诊断:** 1- `fgprof`——捕获 CPU 内和 CPU 外（I/O 等待）时间；如果 CPU 外时间占主导，瓶颈在外部 2- `go tool pprof`（goroutine 分析）——许多 goroutine 阻塞在 `net.(*conn).Read` 或 `database/sql` = 外部等待 3- 分布式追踪（OpenTelemetry）——Span 分解显示哪个上游服务响应慢

**当瓶颈在外部时:** 优化该组件本身——查询调优、缓存、连接池、熔断器（→ 参见 `samber/cc-skills-golang@golang-database` 技能，[缓存模式](references/caching.md)）。

## 迭代优化方法论

### 循环：定义目标 → 基准测试 → 诊断 → 改进 → 基准测试

1. **定义你的指标**——延迟、吞吐量、内存还是 CPU？没有目标，优化就是盲目的
2. **编写原子基准测试**——每个基准测试隔离一个函数以避免结果污染（→ 参见 `samber/cc-skills-golang@golang-benchmark` 技能）
3. **测量基线**——`go test -bench=BenchmarkMyFunc -benchmem -count=6 ./pkg/... | tee /tmp/report-1.txt`
4. **诊断**——使用每个深入章节中的**诊断**行选择合适的工具
5. **改进**——一次应用一个优化，并附带解释性注释
6. **比较**——`benchstat /tmp/report-1.txt /tmp/report-2.txt` 确认统计显著性
7. **提交**——将 benchstat 输出粘贴到提交正文中，使审阅者和未来读者看到具体改进；遵循 `perf(scope): summary` 提交类型
8. **重复**——递增报告编号，处理下一个瓶颈

在发明自定义解决方案之前，先查阅库文档了解已知模式。保留所有 `/tmp/report-*.txt` 文件作为审计轨迹。

## 决策树：时间花在哪里？

| 瓶颈 | 信号（来自 pprof） | 操作 |
| --- | --- | --- |
| 过多分配 | 堆分析中 `alloc_objects` 高 | [内存优化](references/memory.md) |
| CPU 密集热循环 | 函数主导 CPU 分析 | [CPU 优化](references/cpu.md) |
| GC 停顿 / OOM | GC 占比高，容器限制 | [运行时调优](references/runtime.md) |
| 网络 / I/O 延迟 | goroutine 阻塞在 I/O | [I/O 与网络](references/io-networking.md) |
| 重复昂贵操作 | 同一计算/获取多次执行 | [缓存模式](references/caching.md) |
| 错误算法 | 存在 O(n) 却使用 O(n²) | [算法复杂度](references/caching.md#algorithmic-complexity) |
| 锁竞争 | mutex/阻塞分析热点 | → 参见 `samber/cc-skills-golang@golang-concurrency` 技能 |
| 慢查询 | DB 时间在追踪中占主导 | → 参见 `samber/cc-skills-golang@golang-database` 技能 |

## 常见错误

| 错误 | 修复 |
| --- | --- |
| 未做性能分析就优化 | 先用 pprof 做分析——直觉大约 80% 是错误的 |
| 使用默认 `http.Client` 不配置 Transport | `MaxIdleConnsPerHost` 默认为 2；设置为你需要的并发级别 |
| 在热循环中打日志 | 日志调用阻止内联，即使日志级别已禁用也会分配内存。使用 `slog.LogAttrs` |
| 用 `panic`/`recover` 做控制流 | panic 分配栈跟踪并展开栈；使用错误返回 |
| 没有基准测试证明就用 `unsafe` | 仅在性能分析显示已验证的热路径中 >10% 改进时才有理由使用 |
| 容器中不做 GC 调优 | 设置 `GOMEMLIMIT` 为容器内存的 80-90% 以防止 OOM 杀死 |
| 在生产中使用 `reflect.DeepEqual` | 比类型化比较慢 50-200 倍；使用 `slices.Equal`、`maps.Equal`、`bytes.Equal` |

## 深入章节

- [内存优化](references/memory.md)——分配模式、底层数组泄漏、sync.Pool、结构体对齐
- [CPU 优化](references/cpu.md)——内联、缓存局部性、伪共享、指令级并行、反射避免
- [I/O 与网络](references/io-networking.md)——HTTP Transport 配置、流式处理、JSON 性能、cgo、批量操作
- [运行时调优](references/runtime.md)——GOGC、GOMEMLIMIT、GC 诊断、GOMAXPROCS、PGO
- [缓存模式](references/caching.md)——算法复杂度、预编译模式、singleflight、工作避免
- [生产可观测性](references/observability.md)——Prometheus 指标、PromQL 查询、持续性能分析、告警规则

## CI 回归检测

在 CI 中自动化基准测试比较，在回归到达生产环境之前捕获它们。→ 参见 `samber/cc-skills-golang@golang-benchmark` 技能了解 `benchdiff` 和 `cob` 配置。

## 交叉引用

- → 参见 `samber/cc-skills-golang@golang-benchmark` 技能了解基准测试方法论、`benchstat` 和 `b.Loop()`（Go 1.24+）
- → 参见 `samber/cc-skills-golang@golang-troubleshooting` 技能了解 pprof 工作流、逃逸分析诊断和性能调试
- → 参见 `samber/cc-skills-golang@golang-data-structures` 技能了解切片/映射预分配和 `strings.Builder`
- → 参见 `samber/cc-skills-golang@golang-concurrency` 技能了解工作池、`sync.Pool` API、goroutine 生命周期和锁竞争
- → 参见 `samber/cc-skills-golang@golang-safety` 技能了解循环中的 defer、切片底层数组别名
- → 参见 `samber/cc-skills-golang@golang-database` 技能了解连接池调优和批处理
- → 参见 `samber/cc-skills-golang@golang-observability` 技能了解生产环境持续性能分析
