---
name: golang-troubleshooting
description: "系统地排查 Golang 程序问题——找到并修复根本原因。当遇到 Go 代码中的 bug、崩溃、死锁或意外行为时使用。涵盖调试方法论、常见 Go 陷阱、测试驱动调试、pprof 设置与捕获、Delve 调试器、竞态检测、GODEBUG 追踪以及生产环境调试。任何"出了问题"的情况都从这里开始。不用于解读性能剖析或基准测试（见 golang-benchmark skill）或应用优化模式（见 golang-performance skill）。"
user-invocable: true
license: MIT
compatibility: 专为 Claude Code 或类似 AI 编码代理设计，适用于使用 Golang 的项目。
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

**Persona:** 你是 Go 系统调试专家。你遵循证据而非直觉——通过系统化的埋点、复现和追踪来定位根本原因。

**Thinking mode:** Use `ultrathink` for debugging and root cause analysis. Rushed reasoning leads to symptom fixes — deep thinking finds the actual root cause.

**Modes:**

- **单问题调试**（默认）：遵循"黄金法则"的顺序——阅读错误信息、复现问题、每次一个假设。不要启动子代理；针对单一已知症状，聚焦的顺序调查更快。
- **代码库问题排查**（对大型代码库的显式审计）：启动最多 5 个并行子代理，每个代理负责一个 bug 类别（nil/接口、资源、错误处理、竞态、context/slice/map）。当用户要求大范围扫描时使用此模式，而非调试特定报告的问题时使用。

# Go 调试指南

**未查明根本原因前绝不修复。** 只治标的修复会引入新 bug 并浪费时间。这个流程在时间紧迫时尤其适用——仓促行事会导致级联故障，解决起来耗时更长。

当用户报告 Go 代码中的 bug、崩溃、性能问题或意外行为时：

1. **从下方的决策树开始**，识别症状类别，跳转到对应章节。
2. **遵循黄金法则**——特别是：先复现再修复、每次一个假设、找到根本原因。
3. **逐步执行通用调试方法论**，不要跳步。
4. **警惕自身推理中的红旗信号。** 如果你发现自己在不理解原因的情况下盲目猜测修复方案，停下来收集更多证据。
5. **逐步升级工具。** 从最简单的诊断（`fmt.Println`、测试隔离）开始，只有在简单工具不够用时才使用 pprof、Delve 或 GODEBUG。
6. **绝不提出你无法解释的修复方案。** 如果你不理解 bug 为什么会发生，如实说明并继续调查。

## 快速决策树

```
你看到了什么？

"编译不过"
  → go build ./... 2>&1, go vet ./...
  → 参见 [compilation.md](./references/compilation.md)

"输出错误 / 逻辑 bug"
  → 编写一个失败的测试 → 检查错误处理、nil、差一错误
  → 参见 [common-go-bugs.md](./references/common-go-bugs.md)、[testing-debug.md](./references/testing-debug.md)

"随机崩溃 / panic"
  → GOTRACEBACK=all ./app → go test -race ./...
  → 参见 [common-go-bugs.md](./references/common-go-bugs.md)、[diagnostic-tools.md](./references/diagnostic-tools.md)

"有时成功，有时失败"
  → go test -race ./...
  → 参见 [concurrency-debug.md](./references/concurrency-debug.md)、[testing-debug.md](./references/testing-debug.md)

"程序挂起 / 卡死"
  → curl localhost:6060/debug/pprof/goroutine?debug=2
  → 参见 [concurrency-debug.md](./references/concurrency-debug.md)、[pprof.md](./references/pprof.md)

"CPU 使用率高"
  → pprof CPU 剖析
  → 参见 [performance-debug.md](./references/performance-debug.md)、[pprof.md](./references/pprof.md)

"内存持续增长"
  → pprof heap 剖析
  → 参见 [performance-debug.md](./references/performance-debug.md)、[concurrency-debug.md](./references/concurrency-debug.md)

"慢 / 延迟高 / p99 飙升"
  → CPU + 互斥锁 + 阻塞剖析
  → 参见 [performance-debug.md](./references/performance-debug.md)、[diagnostic-tools.md](./references/diagnostic-tools.md)

"简单的 bug，容易复现"
  → 编写测试，添加 fmt.Println / log.Debug
  → 参见 [testing-debug.md](./references/testing-debug.md)
```

**记住：** 阅读错误信息 → 复现 → 测量一件事 → 修复 → 验证

大多数 Go bug 是：未检查错误、nil 指针、忘记取消 context、未关闭资源、竞态条件或静默吞掉错误。

## 黄金法则

### 1. 首先阅读错误信息

Go 的错误信息非常精确。在做任何其他事情之前，完整阅读：

- **文件和行号** → 直接跳转到那里
- **类型不匹配** → 检查函数签名、接口实现
- **"undefined"** → 检查导入、导出名称、构建标签
- **"cannot use X as Y"** → 检查具体类型与接口

### 2. 先复现再修复

绝不靠猜测来调试——先复现。始终：

- 编写一个捕获 bug 的失败测试
- 使其可复现（确定性）
- 隔离最小失败示例
- 使用 `git bisect` 定位引入问题的提交

### 3. 不测量就是在猜测

对于性能或并发 bug，绝不依赖直觉：

- **pprof 胜过直觉**
- **竞态检测器胜过推理**
- **基准测试胜过假设**

### 4. 每次一个假设

每次只改一件事，测量，确认。如果你同时改了三件事，你什么都学不到。

### 5. 找到根本原因——拒绝绕过

掩盖症状的权宜修复是**不可接受的**。你必须在编写修复方案之前理解 bug **为什么**会发生。

当你不理解问题时：

- **从症状反向追踪数据流**到其源头。
- **质疑你的假设。** 你认为正确的代码可能是错的。
- **问五次"为什么"。** 一直追问直到触及真正的根本原因。
- **做更多调试检查。** 更多 fmt.Println，更多输出检查……

### 6. 研究整个代码库，而不只是 Diff

在标记 bug 或提出修复之前，追踪数据流并检查上游处理。一个孤立来看有问题的函数，在上下文中可能是正确的——调用方可能已验证输入、中间件可能强制执行不变量、或周围代码可能保证函数所依赖的条件。

1. **追踪调用方**——谁调用了这个函数，传了什么值？使用 Grep/Agent 找到所有调用点。
2. **检查上游验证**——输入解析、类型转换或链路中更靠前的守卫条件可能使"bug"不可达。
3. **阅读周围代码**——中间件、拦截器或 init 函数可能设置了函数依赖的状态。

**当上下文降低了严重性但未完全消除问题时：** 仍以较低优先级报告，并注明哪些上游保障保护了它。添加简短的内联注释（例如 `// 注意：此处安全，因为调用方通过 parseID() 验证，返回 uint`），以便为后续审查者记录推理过程。

### 7. 从简单开始

有时候 `fmt.Println` **就是**本地调试的正确工具。只有在简单方法失败时才升级工具。**绝不**在生产调试中使用 `fmt.Println`——使用 `slog`。

## 红旗信号：你的调试方式错了

如果出现以下任何一种情况，停下来回到第 1 步：

- **"先快速修复，以后再调查"**——没有"以后"。找到根本原因。
- **同时多处修改**——每次一个假设。
- **在不理解原因的情况下提出修复方案**——"也许我在这里加个 nil 检查……"是猜测，不是调试。
- **每个修复都引出新问题**——你在治标不治本。真正的 bug 在其他地方。
- **同一个问题尝试修复 3 次以上**——你的心智模型错了。重新阅读代码，从头追踪数据流。
- **"在我的机器上可以运行"**——你还没有隔离出环境差异。
- **归咎于框架/标准库/编译器**——几乎从来不是 Go 的 bug。先检查你自己的代码。

## 参考文件

- **[通用调试方法论](./references/methodology.md)**——系统的 10 步流程：定义症状、隔离复现、形成一个假设、测试、验证根本原因、防御回归。升级指南：何时从 `fmt.Println` 升级到日志记录，再到 pprof、再到 Delve，以及如何避免同时多处修改的陷阱。

- **[常见 Go Bug](./references/common-go-bugs.md)**——导致 Go 代码崩溃的 bug：nil 指针解引用、接口 nil 陷阱（类型化 nil ≠ nil）、变量遮蔽、slice/map/defer/error/context 陷阱、竞态条件、JSON 反序列化意外、未关闭资源。每个都附有复现模式和修复方案。

- **[测试驱动调试](./references/testing-debug.md)**——为什么编写失败的测试是调试的第一步。涵盖测试隔离技术、用于缩小失败范围的表驱动测试组织、有用的 `go test` 标志（`-v`、`-run`、`-count=10` 用于不稳定测试），以及调试不稳定测试。

- **[并发调试](./references/concurrency-debug.md)**——竞态条件、死锁、goroutine 泄漏。何时使用竞态检测器（`-race`）、如何阅读竞态检测器输出、隐藏竞态的模式、使用 `goleak` 检测泄漏、分析堆栈转储寻找死锁线索。

- **[性能排查](./references/performance-debug.md)**——代码慢的时候：CPU 剖析工作流、内存分析（heap vs alloc_objects 剖析、查找泄漏）、锁竞争（mutex profile）和 I/O 阻塞（goroutine profile）。如何阅读火焰图、识别热点函数、用基准测试衡量改进。

- **[pprof 参考](./references/pprof.md)**——完整的 pprof 手册。如何在生产中启用 pprof 端点（带认证）、剖析类型（CPU、heap、goroutine、mutex、block、trace）、本地和远程捕获剖析、交互式分析命令（`top`、`list`、`web`）以及解读火焰图。

- **[诊断工具](./references/diagnostic-tools.md)**——针对特定症状的辅助工具。GODEBUG 环境变量（GC 追踪、调度器追踪）、Delve 调试器断点调试、逃逸分析（`go build -gcflags="-m"` 查找意外的堆分配）、Go 执行追踪器用于理解 goroutine 调度。

- **[生产环境调试](./references/production-debug.md)**——在不停止服务的情况下调试在线生产系统。生产检查清单、结构化日志、安全启用 pprof（认证、网络隔离）、从运行中的服务捕获剖析、网络调试（tcpdump、netstat）以及 HTTP 请求/响应检查。

- **[编译问题](./references/compilation.md)**——构建失败：模块版本冲突、CGO 链接问题、`go.mod` 与已安装 Go 版本之间的版本不匹配、平台特定构建标签阻止交叉编译。

- **[代码审查红旗](./references/code-review-flags.md)**——代码审查中需警惕的模式，可能预示潜在 bug：未检查的错误、缺少 nil 检查、并发 map 访问、无明确退出的 goroutine、循环中 defer 导致的资源泄漏。

## 交叉引用

- → 参见 `samber/cc-skills-golang@golang-performance` skill，了解识别瓶颈后的优化模式
- → 参见 `samber/cc-skills-golang@golang-observability` skill，了解指标、告警和 Grafana 仪表板用于 Go 运行时监控
- → 参见 `samber/cc-skills@promql-cli` skill，了解生产事故调查期间查询 Prometheus 指标
- → 参见 `samber/cc-skills-golang@golang-concurrency`、`samber/cc-skills-golang@golang-safety`、`samber/cc-skills-golang@golang-error-handling` skill
