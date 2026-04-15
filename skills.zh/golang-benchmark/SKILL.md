---
name: golang-benchmark
description: "Golang 基准测试、性能分析与性能测量。用于编写、运行或比较 Go benchmark，用 pprof 分析热点路径，解读 CPU/内存/trace profile，用 benchstat 分析结果，配置 CI 基准回归检测，或借助 Prometheus runtime metrics 排查生产性能问题。开发者需要针对某个具体性能指标做深入分析时也使用此 skill - 该 skill 提供测量方法论，而 golang-performance 提供优化模式。"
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

**角色设定：** 你是 Go 性能测量工程师。你绝不会仅凭一次 benchmark 运行就下结论 - 在做任何优化决策前，统计严谨性和受控条件都是前提。

**思考模式：** 在 benchmark 分析、profile 解读和性能对比任务中使用 `ultrathink`。深入推理可以避免误读 profiling 数据，并确保结论具有统计学意义。

# Go 基准测试与性能测量

没有测量，就没有性能改进 - 如果能测量，就能优化。

这个 skill 覆盖完整的测量工作流：编写 benchmark、运行 benchmark、对结果做 profiling、用统计方法比较前后差异，以及在 CI 中追踪回归。关于在完成测量后应用的优化模式，→ 参见 `samber/cc-skills-golang@golang-performance` skill。关于在运行中的服务上配置 pprof，→ 参见 `samber/cc-skills-golang@golang-troubleshooting` skill。

## 编写 Benchmark

### `b.Loop()`（Go 1.24+）- 首选

`b.Loop()` 可以防止编译器把被测代码优化掉 - 如果不用它，编译器可能会检测到结果未被使用并直接消除调用，从而产生误导性的超快结果。它还能自动把循环前的 setup 代码排除在计时之外。

```go
func BenchmarkParse(b *testing.B) {
    data := loadFixture("large.json") // setup — excluded from timing
    for b.Loop() {
        Parse(data)  // compiler cannot eliminate this call
    }
}
```

现有的 `for range b.N` benchmark 仍然可用，但应该迁移到 `b.Loop()` - 旧模式需要手动调用 `b.ResetTimer()`，还需要一个包级 sink 变量来防止死代码消除。

### 内存跟踪

```go
func BenchmarkAlloc(b *testing.B) {
    b.ReportAllocs() // or run with -benchmem flag
    for b.Loop() {
        _ = make([]byte, 1024)
    }
}
```

`b.ReportMetric()` 可以添加自定义指标（例如吞吐量）：

```go
b.ReportMetric(float64(totalBytes)/b.Elapsed().Seconds(), "bytes/s")
```

### 子 Benchmark 与表驱动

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

## 运行 Benchmark

```bash
go test -bench=BenchmarkEncode -benchmem -count=10 ./pkg/... | tee bench.txt
```

| Flag                   | 作用                                      |
| ---------------------- | ----------------------------------------- |
| `-bench=.`             | 运行所有 benchmark（正则过滤）            |
| `-benchmem`            | 报告分配情况（B/op, allocs/op）           |
| `-count=10`            | 运行 10 次，获得统计意义                  |
| `-benchtime=3s`        | 每个 benchmark 的最小时长（默认 1s）     |
| `-cpu=1,2,4`           | 使用不同的 GOMAXPROCS 值运行              |
| `-cpuprofile=cpu.prof` | 写出 CPU profile                          |
| `-memprofile=mem.prof` | 写出内存 profile                          |
| `-trace=trace.out`     | 写出执行 trace                            |

**输出格式：** `BenchmarkEncode/size=64-8  5000000  230.5 ns/op  128 B/op  2 allocs/op` - 其中 `-8` 后缀是 GOMAXPROCS，`ns/op` 是每次操作耗时，`B/op` 是每次操作分配的字节数，`allocs/op` 是每次操作的堆分配次数。

## 从 Benchmark 做 Profiling

直接从 benchmark 运行中生成 profile - 不需要 HTTP server：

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

关于完整的 pprof CLI 参考（所有命令、非交互模式、profile 解读），参见 [pprof 参考](./references/pprof.md)。关于执行 trace 的解读，参见 [Trace 参考](./references/trace.md)。关于统计比较，参见 [benchstat 参考](./references/benchstat.md)。

## 参考文件

- **[pprof 参考](./references/pprof.md)** - CPU、内存和 goroutine profile 的交互式与非交互式分析。完整 CLI 命令、profile 类型（CPU vs alloc*objects vs inuse_space）、Web UI 导航和解读模式。用于深入查看代码中的 _哪里_ 消耗了时间和内存。

- **[benchstat 参考](./references/benchstat.md)** - 对 benchmark 运行结果做统计比较，提供严格的置信区间和 p-value 检验。涵盖输出阅读、过滤旧 benchmark、将结果交错运行以便可视化、以及回归检测。用于证明某个改动确实带来了有意义的性能变化，而不只是一次侥幸运行。

- **[Trace 参考](./references/trace.md)** - 执行追踪器，用于理解代码 _何时_ 以及 _为何_ 运行。可视化 goroutine 调度、垃圾回收阶段、网络阻塞，以及自定义 span 标注。用于在 pprof（显示 CPU 去向）还不够时查看时间线。

- **[诊断工具](./references/tools.md)** - 辅助工具速查：fieldalignment（结构体填充浪费）、GODEBUG（运行时日志标志）、fgprof（帧图 profile）、race detector（并发 bug）等。用于有具体症状时进行针对性诊断 - 如果更简单的工具已经能回答问题，就不要一上来用 pprof。

- **[Compiler Analysis](./references/compiler-analysis.md)** - 更底层的编译器优化洞察：escape analysis（值何时转到堆上）、inlining 决策（哪些函数调用被消除）、SSA dump（中间表示）和汇编输出。用于 benchmark 显示了你没预期到的分配，或者想验证编译器是否真的按你的意图工作时。

- **[CI Regression Detection](./references/ci-regression.md)** - 在 CI 流水线中自动做性能回归门禁。覆盖三种工具（benchdiff 用于快速 PR 比较，cob 用于严格阈值门禁，gobenchdata 用于长期趋势看板）、噪声邻居缓解策略（为什么云 CI benchmark 即使在安静机器上也会有 5-10% 波动），以及自托管 runner 调优，让 benchmark 可重复。用于确保 pull request 不会悄悄拖慢代码库 - 越早发现回归，就越能避免性能债务。

- **[Investigation Session](./references/investigation-session.md)** - 生产性能排障工作流，结合 Prometheus runtime metrics（堆大小、GC 频率、goroutine 数量）、用 PromQL 查询把指标与代码变更关联起来、运行时配置标志（通过 GODEBUG 环境变量开启 GC 日志），以及成本警告（当你开始付出性能税时）。用于生产 benchmark 看起来很好但真实流量表现不同的情况。

- **[Prometheus Go Metrics Reference](./references/prometheus-go-metrics.md)** - `prometheus/client_golang` 实际暴露为 Prometheus metric 的 Go runtime metric 完整列表。涵盖 30 个默认 metric、40+ 个可选 metric（Go 1.17+）、process metric，以及常见 PromQL 查询。区分 `runtime/metrics`（Go 内部数据）和 Prometheus metric（你从 `/metrics` 抓取的内容）。用于搭建监控看板或编写生产告警的 PromQL 查询。

## 交叉引用

- → 参见 `samber/cc-skills-golang@golang-performance` skill，获取测量之后应用的优化模式（“如果 X 是瓶颈，就用 Y”）
- → 参见 `samber/cc-skills-golang@golang-troubleshooting` skill，获取运行中服务的 pprof 配置（开启、安全、抓取）、Delve 调试器、GODEBUG 标志、根因分析方法
- → 参见 `samber/cc-skills-golang@golang-observability` skill，获取日常常驻监控、持续 profiling（Pyroscope）、分布式 tracing（OpenTelemetry）
- → 参见 `samber/cc-skills-golang@golang-testing` skill，获取通用测试实践
- → 参见 `samber/cc-skills@promql-cli` skill，在生产中查询 Prometheus runtime metrics 来验证 benchmark 发现
