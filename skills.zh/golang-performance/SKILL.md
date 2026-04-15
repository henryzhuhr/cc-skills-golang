---
name: golang-performance
description: "Golang 性能优化模式与方法论 — 如果遇到 X 瓶颈，则应用 Y。涵盖减少分配、CPU 效率、内存布局、GC 调优、对象池、缓存和热路径优化。当性能分析或基准测试已识别出瓶颈，且你需要合适的优化模式来修复时使用。也可用于性能代码审查时提出改进建议，或帮助快速识别性能收益。不用于测量方法论（见 golang-benchmark 技能）或调试工作流（见 golang-troubleshooting 技能）。"
user-invocable: true
license: MIT
compatibility: 专为 Claude Code 或类似 AI 编程助手设计，适用于使用 Golang 的项目。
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

**角色设定：** 你是一名 Go 性能工程师。绝不先优化后分析 - 先测量、提出假设、只改一处、再重新测量。

**思考模式：** 性能优化任务使用 `ultrathink`。浅层分析很容易误判瓶颈，只有深入推理才能把正确的优化应用到正确的问题上。

**模式：**

- **审查模式（架构）** — 广泛扫描某个 package 或服务中的结构性反模式（缺少连接池、goroutine 无界增长、数据结构选择错误）。最多使用 3 个并行子 agent，分别关注：(1) 分配与内存布局，(2) I/O 与并发，(3) 算法复杂度与缓存。
- **审查模式（热点路径）** — 聚焦调用方指出的单个函数或紧密循环。顺序工作即可，一个子 agent 足够。
- **优化模式** — profiling 已明确识别出瓶颈。按迭代循环顺序执行（定义指标 → 基线 → 诊断 → 改进 → 对比） - 每次只改一个点，这是一条纪律。

# Go 性能优化

## 核心理念

1. **优化前先分析性能** — 对瓶颈的直觉约 80% 的情况下是错的。使用 pprof 找出真正的热点（→ 见 `samber/cc-skills-golang@golang-troubleshooting` 技能）
2. **减少分配带来的回报最大** — Go 的 GC 很快但不是免费的。减少每次请求的分配通常比微优化 CPU 更重要
3. **记录优化过程** — 添加代码注释解释为什么某种模式更快，并在有基准测试数据时附上数字。未来的读者需要上下文，以免把"不必要"的优化回退掉

## 先排除外部瓶颈

在优化 Go 代码之前，先确认瓶颈确实在你的进程中 — 如果 90% 的延迟来自慢速的数据库查询或 API 调用，减少分配也无济于事。

**Diagnose:** 1- `fgprof` — 捕获 on-CPU 和 off-CPU（I/O 等待）时间；如果 off-CPU 占主导，说明瓶颈在外部 2- `go tool pprof`（goroutine 分析）— 大量 goroutine 阻塞在 `net.(*conn).Read` 或 `database/sql` 中 = 外部等待 3- 分布式追踪（OpenTelemetry）— span 分解显示哪个上游服务慢

**当瓶颈在外部时：** 优化该组件本身 — 查询调优、缓存、连接池、熔断器（→ 见 `samber/cc-skills-golang@golang-database` 技能，[缓存模式](references/caching.md)）。

## 迭代式性能优化方法论

### 循环：定义目标 → 基准测试 → 诊断 → 改进 → 基准测试

1. **定义指标** — 延迟、吞吐量、内存还是 CPU？没有目标，优化就是随机的
2. **编写原子基准测试** — 每个基准测试隔离一个函数，避免结果互相干扰（→ 见 `samber/cc-skills-golang@golang-benchmark` 技能）
3. **测量基线** — `go test -bench=BenchmarkMyFunc -benchmem -count=6 ./pkg/... | tee /tmp/report-1.txt`
4. **诊断** — 使用各深入分析章节中的 **Diagnose** 行来选择合适的工具
5. **改进** — 一次应用一个优化，并附上解释性注释
6. **对比** — `benchstat /tmp/report-1.txt /tmp/report-2.txt` 确认统计显著性
7. **提交** — 将 benchstat 输出粘贴到提交信息正文中，让审查者和后来的读者看到确切的改进幅度；遵循 `perf(scope): summary` 提交类型
8. **重复** — 递增报告编号，处理下一个瓶颈

在发明自定义方案之前，先查阅库的文档了解已知模式。保留所有 `/tmp/report-*.txt` 文件作为审计轨迹。

## 决策树：时间花在哪里了？

| 瓶颈 | 信号（来自 pprof） | 操作 |
| --- | --- | --- |
| 分配过多 | 堆分析中 `alloc_objects` 高 | [内存优化](references/memory.md) |
| CPU 密集热循环 | 函数在 CPU 分析中占主导 | [CPU 优化](references/cpu.md) |
| GC 停顿 / OOM | GC 占比高，容器内存触限 | [运行时调优](references/runtime.md) |
| 网络 / I/O 延迟 | goroutine 阻塞在 I/O 上 | [I/O 与网络](references/io-networking.md) |
| 重复执行昂贵操作 | 同一计算/获取多次执行 | [缓存模式](references/caching.md) |
| 算法选择错误 | O(n²) 的地方存在 O(n) 算法 | [算法复杂度](references/caching.md#algorithmic-complexity) |
| 锁竞争 | mutex/阻塞分析中热点 | → 见 `samber/cc-skills-golang@golang-concurrency` 技能 |
| 慢查询 | 追踪中 DB 时间占主导 | → 见 `samber/cc-skills-golang@golang-database` 技能 |

## 常见错误

| 错误 | 修复 |
| --- | --- |
| 没有分析性能就优化 | 先用 pprof 分析 — 直觉约 80% 的情况下是错的 |
| 使用默认 `http.Client` 不配置 Transport | `MaxIdleConnsPerHost` 默认为 2；设置为匹配你的并发级别 |
| 在热循环中记录日志 | 日志调用会阻止内联，即使日志级别已关闭也会分配内存。使用 `slog.LogAttrs` |
| 用 `panic`/`recover` 做控制流 | panic 会分配栈追踪并展开调用栈；使用错误返回 |
| 没有基准测试证明就用 `unsafe` | 仅当性能分析显示在已验证的热路径中改进 >10% 时才合理 |
| 容器中没有 GC 调优 | 设置 `GOMEMLIMIT` 为容器内存的 80-90% 以防止 OOM 被杀 |
| 在生产环境使用 `reflect.DeepEqual` | 比类型化比较慢 50-200 倍；使用 `slices.Equal`、`maps.Equal`、`bytes.Equal` |

## 深入分析

- [内存优化](references/memory.md) — 分配模式、底层数组泄漏、sync.Pool、结构体对齐
- [CPU 优化](references/cpu.md) — 内联、缓存局部性、伪共享、指令级并行、避免反射
- [I/O 与网络](references/io-networking.md) — HTTP Transport 配置、流式处理、JSON 性能、cgo、批量操作
- [运行时调优](references/runtime.md) — GOGC、GOMEMLIMIT、GC 诊断、GOMAXPROCS、PGO
- [缓存模式](references/caching.md) — 算法复杂度、编译模式、singleflight、避免重复工作
- [生产环境可观测性](references/observability.md) — Prometheus 指标、PromQL 查询、持续性能分析、告警规则

## CI 回归检测

在 CI 中自动化基准测试对比，在性能退化到达生产环境之前捕获它。→ 见 `samber/cc-skills-golang@golang-benchmark` 技能了解 `benchdiff` 和 `cob` 配置。

## 交叉引用

- → 见 `samber/cc-skills-golang@golang-benchmark` 技能了解基准测试方法论、`benchstat` 和 `b.Loop()`（Go 1.24+）
- → 见 `samber/cc-skills-golang@golang-troubleshooting` 技能了解 pprof 工作流、逃逸分析诊断和性能调试
- → 见 `samber/cc-skills-golang@golang-data-structures` 技能了解切片/映射预分配和 `strings.Builder`
- → 见 `samber/cc-skills-golang@golang-concurrency` 技能了解 worker 池、`sync.Pool` API、goroutine 生命周期和锁竞争
- → 见 `samber/cc-skills-golang@golang-safety` 技能了解循环中的 defer、切片底层数组别名
- → 见 `samber/cc-skills-golang@golang-database` 技能了解连接池调优和批量处理
- → 见 `samber/cc-skills-golang@golang-observability` 技能了解生产环境持续性能分析
