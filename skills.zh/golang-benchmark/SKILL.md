---
name: golang-benchmark
description: "Golang 基准测试、性能分析和性能测量。在编写、运行或比较 Go 基准测试，使用 pprof 分析热点路径，解读 CPU/内存/trace 分析结果，使用 benchstat 分析结果，设置 CI 基准回归检测，或通过 Prometheus 运行时指标调查生产环境性能时使用。当开发者需要对特定性能指标进行深入分析时也请使用——本技能提供测量方法论，而 golang-performance 提供优化模式。"
user-invocable: true
license: MIT
compatibility: Designed for Claude Code or similar AI coding agents, and for projects using Golang.
metadata:
  author: samber
  version: "1.1.3"
  openclaw:
    emoji: "📊"
    homepage: https://github.com/samber/cc-skills-golang
    requires:
      bins:
        - go
        - benchstat
    install:
      - kind: go
        package: golang.org/x/perf/cmd/benchstat@latest
        bins: [benchstat]
allowed-tools: Read Edit Write Glob Grep Bash(go:*) Bash(golangci-lint:*) Bash(git:*) Agent WebFetch Bash(benchstat:*) Bash(benchdiff:*) Bash(cob:*) Bash(gobenchdata:*) Bash(curl:*) mcp__context7__resolve-library-id mcp__context7__query-docs WebSearch AskUserQuestion
---

**Persona:** 你是一位 Go 性能测量工程师。你绝不会从单次基准测试运行中得出结论——统计严谨性和受控条件是做任何优化决策的前提。

**Thinking mode:** 在基准测试分析、性能剖析解读和性能对比任务中使用 `ultrathink`。深度推理能防止误读剖析数据，确保得出统计上可靠的结论。

# Go 基准测试与性能测量

没有测量就没有改进——能量化的就能优化。

本技能覆盖完整的测量工作流：编写基准测试、运行测试、剖析结果、用统计严谨性对比前后结果，以及在 CI 中追踪回归。测量后需要应用的优化模式，→ 参见 `samber/cc-skills-golang@golang-performance` 技能。在运行中服务上设置 pprof，→ 参见 `samber/cc-skills-golang@golang-troubleshooting` 技能。

## 编写基准测试

### `b.Loop()`（Go 1.24+）——推荐方式

`b.Loop()` 防止编译器优化掉被测代码——没有它，编译器可以检测到无用结果并将其消除，产生误导性的高性能数字。它还会自动将循环之前的设置代码排除在计时之外。

```go
func BenchmarkParse(b *testing.B) {
    data := loadFixture("large.json") // setup — excluded from timing
    for b.Loop() {
        Parse(data)  // compiler cannot eliminate this call
    }
}
```

现有的 `for range b.N` 基准测试仍然有效，但应迁移到 `b.Loop()`——旧模式需要手动调用 `b.ResetTimer()` 和一个包级 sink 变量来防止死代码消除。

### 内存追踪

```go
func BenchmarkAlloc(b *testing.B) {
    b.ReportAllocs() // or run with -benchmem flag
    for b.Loop() {
        _ = make([]byte, 1024)
    }
}
```

`b.ReportMetric()` 添加自定义指标（例如吞吐量）：

```go
b.ReportMetric(float64(totalBytes)/b.Elapsed().Seconds(), "bytes/s")
```

### 子基准测试和表驱动

```go
func BenchmarkEncode(b *testing.B) {
    for _, size := range []int{64, 256, 4096} {
        b.Run(fmt.Sprintf("size=%d", size), func(b *testing.B) {
            data := make([]byte, size)
            for b.Loop() {
                Encode(data)
            }
        })
    }
}
```

## 运行基准测试

```bash
go test -bench=BenchmarkEncode -benchmem -count=10 ./pkg/... | tee bench.txt
```

| 标志                   | 用途                                      |
| ---------------------- | ----------------------------------------- |
| `-bench=.`             | 运行所有基准测试（正则过滤）              |
| `-benchmem`            | 报告分配情况（B/op、allocs/op）           |
| `-count=10`            | 运行 10 次以获得统计显著性                |
| `-benchtime=3s`        | 每次基准测试的最短时间（默认 1s）         |
| `-cpu=1,2,4`           | 使用不同的 GOMAXPROCS 值运行              |
| `-cpuprofile=cpu.prof` | 写入 CPU 分析文件                         |
| `-memprofile=mem.prof` | 写入内存分析文件                          |
| `-trace=trace.out`     | 写入执行追踪文件                          |

**输出格式：** `BenchmarkEncode/size=64-8  5000000  230.5 ns/op  128 B/op  2 allocs/op`——`-8` 后缀是 GOMAXPROCS，`ns/op` 是每次操作的时间，`B/op` 是每次操作分配的字节数，`allocs/op` 是每次操作的堆分配次数。

## 从基准测试生成剖析文件

直接从基准测试运行生成剖析文件——无需 HTTP 服务器：

```bash
# CPU profile
go test -bench=BenchmarkParse -cpuprofile=cpu.prof ./pkg/parser
go tool pprof cpu.prof

# Memory profile (alloc_objects shows GC churn, inuse_space shows leaks)
go test -bench=BenchmarkParse -memprofile=mem.prof ./pkg/parser
go tool pprof -alloc_objects mem.prof

# Execution trace
go test -bench=BenchmarkParse -trace=trace.out ./pkg/parser
go tool trace trace.out
```

完整的 pprof CLI 参考（所有命令、非交互模式、剖析解读），参见 [pprof Reference](./references/pprof.md)。执行追踪解读，参见 [Trace Reference](./references/trace.md)。统计对比，参见 [benchstat Reference](./references/benchstat.md)。

## 参考文件

- **[pprof Reference](./references/pprof.md)**——CPU、内存和 goroutine 剖析的交互式与非交互式分析。完整 CLI 命令、剖析类型（CPU 与 alloc_objects 与 inuse_space）、Web UI 导航和解读模式。用于深入探究代码中时间和内存的消耗位置。

- **[benchstat Reference](./references/benchstat.md)**——基准测试运行的统计对比，包含严格的置信区间和 p 值检验。涵盖输出阅读、过滤旧基准测试、交错结果以提高视觉清晰度，以及回归检测。当你需要证明某次更改带来了有意义的性能差异，而不仅仅是侥幸一次的好结果时，使用本参考。

- **[Trace Reference](./references/trace.md)**——执行追踪器用于理解代码*何时*和*为何*运行。可视化 goroutine 调度、垃圾回收阶段、网络阻塞和自定义跨度标注。当 pprof（显示 CPU 去向）不够用时使用——你需要查看事件发生的时间线。

- **[Diagnostic Tools](./references/tools.md)**——辅助工具的快速参考：fieldalignment（结构体填充浪费）、GODEBUG（运行时日志标志）、fgprof（帧图剖析）、race 检测器（并发 bug）等。当你有特定症状需要聚焦诊断时使用——如果更简单的工具已经能回答问题，就不要动用 pprof。

- **[Compiler Analysis](./references/compiler-analysis.md)**——底层编译器优化洞察：逃逸分析（值何时移至堆）、内联决策（哪些函数调用被消除）、SSA 转储（中间表示）和汇编输出。当基准测试显示意外的分配，或你想验证编译器是否按预期执行时使用。

- **[CI Regression Detection](./references/ci-regression.md)**——CI 流水线中的自动化性能回归门控。涵盖三种工具（benchdiff 用于快速 PR 对比、cob 用于严格的阈值门控、gobenchdata 用于长期趋势仪表板）、噪声邻居缓解策略（为什么云 CI 基准测试即使在空闲机器上也有 5-10% 的波动），以及自托管运行器调优以使基准测试可重现。当你想确保拉取请求不会让代码库悄无声息地变慢时使用——及早发现回归可避免积累性能债务。

- **[Investigation Session](./references/investigation-session.md)**——生产环境性能排查工作流，结合 Prometheus 运行时指标（堆大小、GC 频率、goroutine 数量）、PromQL 查询将指标与代码更改关联、运行时配置标志（GODEBUG 环境变量启用 GC 日志）和成本警告。当生产环境基准测试看起来正常但实际流量表现异常时使用。

- **[Prometheus Go Metrics Reference](./references/prometheus-go-metrics.md)**——`prometheus/client_golang` 实际暴露为 Prometheus 指标的 Go 运行时指标完整列表。涵盖 30 个默认指标、40+ 可选指标（Go 1.17+）、进程指标和常见 PromQL 查询。区分 `runtime/metrics`（Go 内部数据）和 Prometheus 指标（你从 `/metrics` 抓取的数据）。设置监控仪表板或为生产告警编写 PromQL 查询时使用。

## 交叉引用

- → 参见 `samber/cc-skills-golang@golang-performance` 技能获取测量后应用的优化模式（"如果 X 瓶颈，则应用 Y"）
- → 参见 `samber/cc-skills-golang@golang-troubleshooting` 技能获取运行中服务上的 pprof 设置（启用、安全化、捕获）、Delve 调试器、GODEBUG 标志、根因分析方法
- → 参见 `samber/cc-skills-golang@golang-observability` 技能获取日常持续监控、持续剖析（Pyroscope）、分布式追踪（OpenTelemetry）
- → 参见 `samber/cc-skills-golang@golang-testing` 技能获取通用测试实践
- → 参见 `samber/cc-skills@promql-cli` 技能获取在生产环境中查询 Prometheus 运行时指标以验证基准测试结果
