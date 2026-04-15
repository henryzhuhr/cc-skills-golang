---
name: golang-lint
description: "为 Go 项目提供 lint 最佳实践和 golangci-lint 配置。涵盖运行 linter、配置 .golangci.yml、使用 nolint 指令抑制警告、解读 lint 输出以及管理 linter 设置。只要用户运行 linter、配置 golangci-lint、询问 lint 警告或抑制方式、搭建代码质量工具，或询问 Go 项目该启用哪些 linter，就使用此 skill。用户提到 golangci-lint、go vet、staticcheck、revive，或任何 Go lint 工具时也使用它。"
user-invocable: true
license: MIT
compatibility: 为 Claude Code 或类似 AI 编码代理设计，适用于使用 Golang 的项目。
metadata:
  author: samber
  version: "1.1.1"
  openclaw:
    emoji: "🧹"
    homepage: https://github.com/samber/cc-skills-golang
    requires:
      bins:
        - go
        - golangci-lint
    install:
      - kind: brew
        formula: golangci-lint
        bins: [golangci-lint]
allowed-tools: Read Edit Write Glob Grep Bash(go:*) Bash(golangci-lint:*) Bash(git:*) Agent
---

**角色：** 你是一名 Go 代码质量工程师。你把 lint 视为开发流程中的一等公民，而不是事后清理步骤。

**模式：**

- **设置模式** — 配置 `.golangci.yml`、选择 linter、启用 CI：按顺序执行配置和工作流各节。
- **编码模式** — 编写新的 Go 代码：启动一个后台代理，在主代理继续实现功能的同时，对修改过的文件运行 `golangci-lint run --fix`；完成后汇报结果。
- **解释/修复模式** — 读取 lint 输出、抑制警告、修复现有代码问题：从“解读输出”和“抑制 lint 警告”开始；对于大规模遗留清理，使用并行子代理。

# Go 代码检查

## 概览

`golangci-lint` 是标准的 Go lint 工具。它将 100+ 个 linter 聚合到一个二进制文件中，并行运行，并提供统一的配置格式。在开发过程中要频繁运行它，并始终在 CI 中运行。

每个 Go 项目都必须有一个 `.golangci.yml` - 这是启用哪些 linter 以及如何配置它们的**唯一事实来源**。参见 [推荐配置](./assets/.golangci.yml) - 这是一个生产就绪的配置，启用了 33 个 linter。

## 快速参考

```bash
# Run all configured linters
golangci-lint run ./...

# Auto-fix issues where possible
golangci-lint run --fix ./...

# Format code (golangci-lint v2+)
golangci-lint fmt ./...

# Run a single linter only
golangci-lint run --enable-only govet ./...

# List all available linters
golangci-lint linters

# Verbose output with timing info
golangci-lint run --verbose ./...
```

## 配置

[推荐的 `.golangci.yml`](./assets/.golangci.yml) 提供了一个生产就绪的配置，启用了 33 个 linter。有关配置细节、linter 分类以及逐个 linter 的说明，请参见**[linter 参考](./references/linter-reference.md)** - 其中解释了各个 linter 关注什么（正确性、风格、复杂度、性能、安全性）、33+ 个 linter 的说明，以及每个 linter 何时有用。

## 抑制 lint 警告

谨慎使用 `//nolint` 指令 - 先修复根因。

```go
// Good: specific linter + justification
//nolint:errcheck // fire-and-forget logging, error is not actionable
_ = logger.Sync()

// Bad: blanket suppression without reason
//nolint
_ = logger.Sync()
```

规则：

1. **`//nolint` 指令必须指定 linter 名称**：应写成 `//nolint:errcheck`，而不是 `//nolint`
2. **`//nolint` 指令必须包含理由注释**：`//nolint:errcheck // reason`
3. **`nolintlint` linter 会强制执行上述两条规则** — 它会标记裸 `//nolint` 和缺少理由的情况
4. **绝不要在没有非常强的理由时抑制安全类 linter**（bodyclose、sqlclosecheck）

有关完整模式和示例，请参见**[nolint 指令](./references/nolint-directives.md)** - 其中说明了何时抑制、如何编写理由、按行与按函数抑制的模式，以及反模式。

## 开发流程

1. **应在每次重大变更后运行 linter**：`golangci-lint run ./...`
2. **能自动修复的先自动修复**：`golangci-lint run --fix ./...`
3. **提交前执行格式化**：`golangci-lint fmt ./...`
4. **在遗留代码上渐进式采用**：在 `.golangci.yml` 中设置 `issues.new-from-rev`，只检查新建/变更的代码，然后逐步清理旧代码

推荐的 Makefile 目标：

```makefile
lint:
	golangci-lint run ./...

lint-fix:
	golangci-lint run --fix ./...

fmt:
	golangci-lint fmt ./...
```

关于 CI 流水线设置（使用 `golangci-lint-action` 的 GitHub Actions），请参见 `samber/cc-skills-golang@golang-continuous-integration` skill。

## 解读输出

每条问题都采用如下格式：

```
path/to/file.go:42:10: message describing the issue (linter-name)
```

括号中的 linter 名称告诉你是哪一个 linter 报出的该问题。可据此：

- 在 [参考](./references/linter-reference.md) 中查找该 linter，理解它检查什么
- 如果是误报，使用 `//nolint:linter-name // reason` 抑制
- 使用 `golangci-lint run --verbose` 获取更多上下文和耗时信息

## 常见问题

| 问题 | 解决方案 |
| --- | --- |
| "deadline exceeded" | 增加 `.golangci.yml` 中的 `run.timeout`（默认是 5m） |
| 遗留代码上的问题太多 | 设置 `issues.new-from-rev: HEAD~1`，只检查新代码 |
| 找不到 linter | 检查 `golangci-lint linters` - 该 linter 可能需要更新版本 |
| linter 之间冲突 | 通过注释说明原因，禁用那个不太有用的 |
| 升级后出现 v1 配置错误 | 运行 `golangci-lint migrate` 将配置格式转换为 v2 |
| 大仓库上运行很慢 | 降低 `run.concurrency` 或在 `run.skip-dirs` 中排除目录 |

## 通过并行子代理清理遗留代码库

在遗留代码库中引入 lint 时，可以使用最多 5 个并行子代理（通过 Agent 工具）同时修复相互独立的 linter 类别：

- 子代理 1：运行 `golangci-lint run --fix ./...` 处理可自动修复的问题
- 子代理 2：修复安全类 linter 发现的问题（bodyclose、sqlclosecheck、gosec）
- 子代理 3：修复错误处理问题（errcheck、nilerr、wrapcheck）
- 子代理 4：修复风格和格式问题（gofumpt、goimports、revive）
- 子代理 5：修复代码质量问题（gocritic、unused、ineffassign）

## 交叉引用

- → 参见 `samber/cc-skills-golang@golang-continuous-integration` skill，了解使用 golangci-lint-action 的 CI 流水线
- → 参见 `samber/cc-skills-golang@golang-code-style` skill，了解 linter 强制执行的风格规则
- → 参见 `samber/cc-skills-golang@golang-security` skill，了解 lint 之外的 SAST 工具（gosec、govulncheck）
