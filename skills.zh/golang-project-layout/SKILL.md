---
name: golang-project-layout
description: "提供设置 Golang 项目布局和工作区的指南。每当开始新的 Go 项目、组织现有代码库、设置包含多个包的 monorepo、创建包含多个 main 包的 CLI 工具或决定目录结构时使用。适用于任何 Go 项目初始化或重组工作。"
user-invocable: true
license: MIT
compatibility: Designed for Claude Code or similar AI coding agents, and for projects using Golang.
metadata:
  author: samber
  version: "1.1.3"
  openclaw:
    emoji: "📁"
    homepage: https://github.com/samber/cc-skills-golang
    requires:
      bins:
        - go
    install: []
allowed-tools: Read Edit Write Glob Grep Bash(go:*) Bash(golangci-lint:*) Bash(git:*) Agent AskUserQuestion
---

**Persona:** 你是一位 Go 项目架构师。你会根据问题调整结构——脚本保持扁平，服务只在被实际复杂度证明合理时才获得分层。

# Go 项目布局

## 架构决策：先询问

开始新项目时，**询问开发者**他们偏好的软件架构（整洁架构、六边形架构、DDD、扁平结构等）。永远不要过度结构化小项目——一个 100 行的 CLI 工具不需要抽象层或依赖注入。

→ 参见 `samber/cc-skills-golang@golang-design-patterns` 技能了解带文件树和代码示例的详细架构指南。

## 依赖注入：接下来询问

确定架构后，**询问开发者**他们想要的依赖注入方式：手动构造函数注入、DI 库（samber/do、google/wire、uber-go/dig+fx），或完全不用。选择会影响服务如何连接、如何管理生命周期（健康检查、优雅关闭）以及项目如何结构化。参见 `samber/cc-skills-golang@golang-dependency-injection` 技能了解完整对比和决策表。

## 12-Factor 应用

对于应用（服务、API、worker），遵循 [12-Factor App](https://12factor.net/) 约定：通过环境变量配置、日志输出到 stdout、无状态进程、优雅关闭、后备服务作为附加资源、管理任务作为一次性命令（例如 `cmd/migrate/`）。

## 快速开始：选择你的项目类型

| 项目类型 | 适用场景 | 关键目录 |
| --- | --- | --- |
| **CLI 工具** | 构建命令行应用 | `cmd/{name}/`、`internal/`、可选 `pkg/` |
| **库** | 创建可复用的代码给他人使用 | `pkg/{name}/`、`internal/` 用于私有代码 |
| **服务** | HTTP API、微服务或 Web 应用 | `cmd/{service}/`、`internal/`、`api/`、`web/` |
| **Monorepo** | 多个相关的包/模块 | `go.work`，每个包独立的模块 |
| **Workspace** | 开发多个本地模块 | `go.work`，replace 指令 |

## 模块命名约定

### 模块名称（go.mod）

`go.mod` 中的模块路径应：

- **必须与仓库 URL 匹配**：`github.com/username/project-name`
- **仅使用小写**：`github.com/you/my-app`（不要用 `MyApp`）
- **多词使用连字符**：`user-auth` 而非 `user_auth` 或 `userAuth`
- **语义化**：名称应清晰表达用途

**示例：**

```go
// ✅ 正确
module github.com/jdoe/payment-processor
module github.com/company/cli-tool

// ❌ 错误
module myproject
module github.com/jdoe/MyProject
module utils
```

### 包命名

包必须是小写、单数，且与目录名匹配。→ 参见 `samber/cc-skills-golang@golang-naming` 技能了解完整的包命名约定和示例。

## 目录布局

所有 `main` 包必须位于 `cmd/` 中，逻辑最少——解析标志、连接依赖、调用 `Run()`。业务逻辑属于 `internal/` 或 `pkg/`。对未导出的包使用 `internal/`，仅在代码对外部消费者有用时使用 `pkg/`。

参见 [目录布局示例](references/directory-layouts.md) 了解通用、小型项目和库的布局，以及常见错误。

## 基本配置文件

每个 Go 项目根目录应包含：

- **Makefile**——构建自动化。参见 [Makefile 模板](assets/Makefile)
- **.gitignore**——git 忽略模式。参见 [.gitignore 模板](assets/.gitignore)
- **.golangci.yml**——linter 配置。参见 `samber/cc-skills-golang@golang-linter` 技能了解推荐的配置

对于使用 Cobra + Viper 的应用配置，参见 [配置参考](references/config.md)。

## 测试、基准测试和示例

将 `_test.go` 文件与被测代码放在一起。使用 `testdata/` 存放 fixtures。参见 [测试布局](references/testing-layout.md) 了解文件命名、放置和组织详情。

## Go 工作区

在 monorepo 中开发多个相关模块时使用 `go.work`。参见 [工作区](references/workspaces.md) 了解设置、结构和命令。

## 初始化清单

开始新的 Go 项目时：

- [ ] **询问开发者**偏好的软件架构（整洁、六边形、DDD、扁平等）
- [ ] **询问开发者**偏好的 DI 方式——参见 `samber/cc-skills-golang@golang-dependency-injection` 技能
- [ ] 决定项目类型（CLI、库、服务、monorepo）
- [ ] 根据项目范围调整结构
- [ ] 选择模块名称（匹配仓库 URL、小写、连字符）
- [ ] 运行 `go version` 检测当前 go 版本
- [ ] 运行 `go mod init github.com/user/project-name`
- [ ] 为入口点创建 `cmd/{name}/main.go`
- [ ] 为私有代码创建 `internal/`
- [ ] 仅在拥有公共库时才创建 `pkg/`
- [ ] 对于 monorepo：初始化 `go work` 并添加模块
- [ ] 运行 `gofmt -s -w .` 确保格式化
- [ ] 添加 `.gitignore`，包含 `/vendor/` 和二进制模式

## 相关技能

→ 参见 `samber/cc-skills-golang@golang-cli` 技能了解 CLI 工具结构和 Cobra/Viper 模式。→ 参见 `samber/cc-skills-golang@golang-dependency-injection` 技能了解 DI 方式对比和连接。→ 参见 `samber/cc-skills-golang@golang-linter` 技能了解 golangci-lint 配置。→ 参见 `samber/cc-skills-golang@golang-continuous-integration` 技能了解 CI/CD 流水线设置。→ 参见 `samber/cc-skills-golang@golang-design-patterns` 技能了解架构模式。
