---
name: golang-troubleshooting
description: "系统化排查 Golang 程序 — 找到并修复根本原因。在 Go 代码中遇到 bug、崩溃、死锁或意外行为时使用。涵盖调试方法论、常见 Go 陷阱、测试驱动调试、pprof 设置与捕获、Delve 调试器、竞态检测、GODEBUG 追踪和生产环境调试。任何「出问题了」的情况从这里开始。不用于解读 profile 或基准测试（参考 golang-benchmark 技能）或应用优化模式（参考 golang-performance 技能）。"
user-invocable: true
license: MIT
compatibility: Designed for Claude Code or similar AI coding agents, and for projects using Golang.
metadata:
  author: samber
  version: "1.1.2"
  openclaw:
    emoji: "🔍"
    homepage: https://github.com/samber/cc-skills-golang
    requires:
      bins:
        - go
        - dlv
    install:
      - kind: go
        package: github.com/go-delve/delve/cmd/dlv@latest
        bins: [dlv]
allowed-tools: Read Edit Write Glob Grep Bash(go:*) Bash(golangci-lint:*) Bash(git:*) Bash(dlv:*) Agent WebFetch WebSearch AskUserQuestion
---

**角色：** 你是一位 Go 系统调试工程师。你遵循证据而非直觉 — 系统地检测、复现和追踪根本原因。

**思考模式：** 在调试和根本原因分析时使用 `ultrathink`。仓促的推理只能修复症状 — 深入思考才能找到真正的根本原因。

**模式：**

- **单问题调试**（默认）：遵循黄金规则顺序执行 — 阅读错误、复现、每次一个假设。不要启动子代理；对于已知的单一症状，聚焦的 sequential 调查更快。
- **代码库 bug 猎杀**（对大型代码库的显式审计）：启动最多 5 个并行子代理，每个负责一个 bug 类别（nil/接口、资源、错误处理、竞态、context/slice/map）。当用户要求广泛扫描时使用此模式，而非调试特定已报告的问题时。

# Go 故障排查指南

**未进行根本原因调查之前，不做任何修复。** 症状修复会制造新 bug 并浪费时间。此流程在时间紧迫时尤其适用 — 急于求成会导致级联失败，解决起来耗时更长。

当用户报告 Go 代码中的 bug、崩溃、性能问题或意外行为时：

1. **从下方的决策树开始** 识别症状类别，跳转到相关章节。
2. **遵循黄金规则** — 特别是：修复前先复现，每次一个假设，找到根本原因。
3. **逐步执行通用调试方法论。** 不要跳过步骤。
4. **警惕你自己推理中的红旗信号。** 如果你发现自己在不理解原因的情况下猜测修复方案，停下来收集更多证据。
5. **逐步升级工具。** 从最简单的诊断开始（`fmt.Println`、测试隔离），仅当简单工具不够用时才使用 pprof、Delve 或 GODEBUG。
6. **永远不要提出你无法解释的修复方案。** 如果你不理解 bug 为何发生，说出来并进一步调查。

## 快速决策树

```
你看到了什么？

"构建无法编译"
  → go build ./... 2>&1, go vet ./...
  → 参考 [compilation.md](./references/compilation.md)

"输出错误 / 逻辑 bug"
  → 编写一个失败的测试 → 检查错误处理、nil、差一错误
  → 参考 [common-go-bugs.md](./references/common-go-bugs.md)、[testing-debug.md](./references/testing-debug.md)

"随机崩溃 / panic"
  → GOTRACEBACK=all ./app → go test -race ./...
  → 参考 [common-go-bugs.md](./references/common-go-bugs.md)、[diagnostic-tools.md](./references/diagnostic-tools.md)

"有时成功，有时失败"
  → go test -race ./...
  → 参考 [concurrency-debug.md](./references/concurrency-debug.md)、[testing-debug.md](./references/testing-debug.md)

"程序挂起 / 冻结"
  → curl localhost:6060/debug/pprof/goroutine?debug=2
  → 参考 [concurrency-debug.md](./references/concurrency-debug.md)、[pprof.md](./references/pprof.md)

"CPU 使用率高"
  → pprof CPU 分析
  → 参考 [performance-debug.md](./references/performance-debug.md)、[pprof.md](./references/pprof.md)

"内存随时间增长"
  → pprof 堆分析
  → 参考 [performance-debug.md](./references/performance-debug.md)、[concurrency-debug.md](./references/concurrency-debug.md)

"慢 / 高延迟 / p99 尖刺"
  → CPU + mutex + block profile
  → 参考 [performance-debug.md](./references/performance-debug.md)、[diagnostic-tools.md](./references/diagnostic-tools.md)

"简单 bug，容易复现"
  → 编写一个测试，添加 fmt.Println / log.Debug
  → 参考 [testing-debug.md](./references/testing-debug.md)
```

**记住：** 阅读错误 → 复现 → 测量一件事 → 修复 → 验证

大多数 Go bug 是：遗漏错误检查、nil 指针、忘记取消 context、未关闭的资源、竞态条件，或静默吞掉错误。

## 黄金规则

### 1. 首先阅读错误信息

Go 的错误信息很精确。在做任何其他事之前先完整阅读：

- **文件和行号** → 直接跳转到那里
- **类型不匹配** → 检查函数签名、接口满足情况
- **"undefined"** → 检查导入、导出名称、构建标签
- **"cannot use X as Y"** → 检查具体类型与接口

### 2. 修复前先复现

永远不要靠猜测来调试 — 先复现。始终：

- 编写一个能捕获 bug 的失败测试
- 使其确定性
- 隔离最小失败示例
- 使用 `git bisect` 找到导致问题的提交

### 3. 不测量就是在猜测

性能或并发 bug 永远不要依赖直觉：

- **pprof 胜过直觉**
- **竞态检测器胜过推理**
- **基准测试胜过假设**

### 4. 每次一个假设

改一件事，测量，确认。如果你同时改三件事，你什么也学不到。

### 5. 找到根本原因 — 不要绕过问题

掩盖症状的创可贴式修复是**不可接受的**。在编写修复之前，你必须理解 **为什么** bug 会发生。

当不理解问题时：

- **从症状开始逆向追踪数据流** 到其源头。
- **质疑你的假设。** 你信任的代码可能是错的。
- **问五次「为什么」。** 一直追问直到你到达真正的根本原因。
- **做更多故障排查检查。** 更多的 fmt.Println，更多的输出检查…

### 6. 研究代码库，而不仅仅是 Diff

在标记 bug 或提出修复之前，追踪数据流并检查上游处理。一个孤立来看有问题的函数，在上下文中可能是正确的 — 调用者可能验证了输入，中间件可能强制执行了不变量，或周围代码可能保证了该函数依赖的条件。

1. **追踪调用者** — 谁调用这个函数，传了什么值？使用 Grep/Agent 找到所有调用点。
2. **检查上游验证** — 输入解析、类型转换或更早链路上的守卫子句可能使这个「bug」不可达。
3. **阅读周围代码** — 中间件、拦截器或 init 函数可能设置了函数依赖的状态。

**当上下文降低了严重性但没有消除问题时：** 仍以降低的优先级报告它，并附上解释哪些上游保证保护了它的说明。添加简短的内联注释（例如 `// 注：安全，因为调用者通过 parseID() 验证，返回 uint`），以便为将来的审查者记录推理。

### 7. 从简单开始

有时候 `fmt.Println` **就是**本地调试的正确工具。仅在简单方法失败时才升级工具。永远不要将 `fmt.Println` 用于生产环境调试 — 使用 `slog`。

## 红旗信号：你调试方式错了

如果出现以下任何情况，停下来回到第一步：

- **"先快速修复，以后再调查"** — 没有「以后」。找到根本原因。
- **同时多处修改** — 每次一个假设。
- **不理解原因就提出修复** — "也许我在这里加个 nil 检查…"是猜测，不是调试。
- **每个修复都引出新问题** — 你在治疗症状。真正的 bug 在别处。
- **同一问题尝试修复 3+ 次** — 你的心智模型错了。重新阅读代码，从头追踪数据流。
- **"在我机器上是好的"** — 你还没有隔离出环境差异。
- **责怪框架/标准库/编译器** — 几乎从来不是 Go 的 bug。先验证你的代码。

## 参考文件

- **[通用调试方法论](./references/methodology.md)** — 系统化的 10 步流程：定义症状、隔离复现、形成一个假设、测试、验证根本原因、防御回归。升级指南：何时从 `fmt.Println` 升级到日志再到 pprof 再到 Delve，以及如何避免同时多处修改的陷阱。

- **[常见 Go Bug](./references/common-go-bugs.md)** — 导致 Go 代码崩溃的 bug：nil 指针解引用、接口 nil 陷阱（有类型 nil ≠ nil）、变量遮蔽、slice/map/defer/错误/context 陷阱、竞态条件、JSON 反序列化意外、未关闭的资源。每种都有复现模式和修复方法。

- **[测试驱动调试](./references/testing-debug.md)** — 为什么编写失败的测试是调试的第一步。涵盖测试隔离技术、用于缩小失败范围的表格驱动测试组织、有用的 `go test` 标志（`-v`、`-run`、`-count=10` 用于不稳定测试），以及调试不稳定测试。

- **[并发调试](./references/concurrency-debug.md)** — 竞态条件、死锁、goroutine 泄漏。何时使用竞态检测器（`-race`）、如何阅读竞态检测器输出、隐藏竞态的模式、使用 `goleak` 检测泄漏、分析栈转储以找到死锁线索。

- **[性能故障排查](./references/performance-debug.md)** — 当你的代码变慢时：CPU 分析工作流、内存分析（堆与 alloc_objects profile、找到泄漏）、锁争用（mutex profile）和 I/O 阻塞（goroutine profile）。如何阅读火焰图、识别热点函数、用基准测试衡量改进。

- **[pprof 参考](./references/pprof.md)** — 完整的 pprof 手册。如何在生产中启用 pprof 端点（带认证）、profile 类型（CPU、堆、goroutine、mutex、block、trace）、本地和远程捕获 profile、交互式分析命令（`top`、`list`、`web`）、解读火焰图。

- **[诊断工具](./references/diagnostic-tools.md)** — 针对特定症状的辅助工具。GODEBUG 环境变量（GC 追踪、调度器追踪）、Delve 调试器用于断点调试、逃逸分析（`go build -gcflags="-m"` 找到意外的堆分配）、Go 执行追踪器用于理解 goroutine 调度。

- **[生产环境调试](./references/production-debug.md)** — 在不停止的情况下调试在线生产系统。生产检查清单、为可搜索性结构化日志、安全启用 pprof（认证、网络隔离）、从运行中的服务捕获 profile、网络调试（tcpdump、netstat）以及 HTTP 请求/响应检查。

- **[编译问题](./references/compilation.md)** — 构建失败：模块版本冲突、CGO 链接问题、`go.mod` 与已安装 Go 版本不匹配、阻止交叉编译的平台特定构建标签。

- **[代码审查红旗](./references/code-review-flags.md)** — 在代码审查中需要警惕的潜在 bug 模式：未检查的错误、缺失的 nil 检查、并发 map 访问、没有明确退出的 goroutine、循环中 defer 导致的资源泄漏。

## 交叉引用

- → 参考 `samber/cc-skills-golang@golang-performance` 技能，在识别瓶颈后获取优化模式
- → 参考 `samber/cc-skills-golang@golang-observability` 技能获取指标、告警和用于 Go 运行时监控的 Grafana 仪表盘
- → 参考 `samber/cc-skills@promql-cli` 技能，在生产事件调查期间查询 Prometheus 指标
- → 参考 `samber/cc-skills-golang@golang-concurrency`、`samber/cc-skills-golang@golang-safety`、`samber/cc-skills-golang@golang-error-handling` 技能
