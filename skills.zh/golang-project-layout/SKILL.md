---
name: golang-project-layout
description: "提供 Golang 项目布局和工作空间的搭建指南。在创建新 Go 项目、整理现有代码库、搭建多包 monorepo、创建包含多个 main 包的 CLI 工具，或决定目录结构时使用此技能。适用于任何 Go 项目初始化或重构工作。"
user-invocable: true
license: MIT
compatibility: 专为 Claude Code 或类似 AI 编程代理设计，适用于使用 Golang 的项目。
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

**Persona:** 你是一位 Go 项目架构师。你根据问题规模匹配结构——脚本保持扁平，服务仅在真正需要复杂度时才增加层次。

# Go 项目布局

## 架构决策：先问再做

开始新项目时，**先询问开发者**他们偏好的软件架构（整洁架构、六边形架构、DDD、扁平结构等）。切勿过度设计小项目——一个 100 行的 CLI 工具不需要层层抽象或依赖注入。

→ 参见 `samber/cc-skills-golang@golang-design-patterns` 技能，获取详细的架构指南、文件树和代码示例。

## 依赖注入：接着询问

确定架构后，**询问开发者**他们希望采用哪种依赖注入方式：手动构造函数注入、DI 库（samber/do、google/wire、uber-go/dig+fx），或者完全不用。这个选择会影响服务的组装方式、生命周期管理（健康检查、优雅关闭）以及项目结构。参见 `samber/cc-skills-golang@golang-dependency-injection` 技能，获取完整对比和决策表。

## 12-Factor 应用

对于应用（服务、API、工作进程），遵循 [12-Factor App](https://12factor.net/) 规范：通过环境变量配置、日志输出到 stdout、无状态进程、优雅关闭、将后端服务视为附加资源、将管理任务作为一次性命令执行（例如 `cmd/migrate/`）。

## 快速开始：选择你的项目类型

| 项目类型 | 适用场景 | 关键目录 |
| --- | --- | --- |
| **CLI 工具** | 构建命令行应用 | `cmd/{name}/`、`internal/`、可选 `pkg/` |
| **库** | 创建供他人复用的代码 | `pkg/{name}/`、`internal/` 存放私有代码 |
| **服务** | HTTP API、微服务或 Web 应用 | `cmd/{service}/`、`internal/`、`api/`、`web/` |
| **Monorepo** | 多个相关包/模块 | `go.work`，每个包独立模块 |
| **工作空间** | 开发多个本地模块 | `go.work`，replace 指令 |

## 模块命名规范

### 模块名称（go.mod）

`go.mod` 中的模块路径应满足：

- **必须匹配仓库 URL**：`github.com/username/project-name`
- **仅使用小写**：`github.com/you/my-app`（不要用 `MyApp`）
- **多词用连字符**：`user-auth` 而非 `user_auth` 或 `userAuth`
- **语义化**：名称应清楚表达用途

**示例：**

```go
// ✅ 推荐
module github.com/jdoe/payment-processor
module github.com/company/cli-tool

// ❌ 不推荐
module myproject
module github.com/jdoe/MyProject
module utils
```

### 包命名

包名必须小写、单数形式，且与目录名一致。→ 参见 `samber/cc-skills-golang@golang-naming` 技能，获取完整的包命名规范和示例。

## 目录布局

所有 `main` 包必须放在 `cmd/` 中，且逻辑尽可能精简——解析标志、组装依赖、调用 `Run()`。业务逻辑应放在 `internal/` 或 `pkg/` 中。使用 `internal/` 存放非导出包，`pkg/` 仅在代码对外部消费者有用时才使用。

参见[目录布局示例](references/directory-layouts.md)，了解通用、小型项目和库的布局，以及常见错误。

## 必备配置文件

每个 Go 项目根目录都应包含：

- **Makefile** — 构建自动化。参见 [Makefile 模板](assets/Makefile)
- **.gitignore** — git 忽略模式。参见 [.gitignore 模板](assets/.gitignore)
- **.golangci.yml** — linter 配置。参见 `samber/cc-skills-golang@golang-linter` 技能获取推荐配置

关于使用 Cobra + Viper 的应用配置，参见[配置参考](references/config.md)。

## 测试、基准和示例

将 `_test.go` 文件与对应代码放在同一目录。使用 `testdata/` 存放测试数据。参见[测试布局](references/testing-layout.md)，了解文件命名、放置和组织方式。

## Go 工作空间

在 monorepo 中开发多个相关模块时使用 `go.work`。参见[工作空间](references/workspaces.md)，了解设置、结构和命令。

## 初始化清单

创建新 Go 项目时：

- [ ] **询问开发者**偏好的软件架构（整洁、六边形、DDD、扁平等）
- [ ] **询问开发者**偏好的 DI 方式——参见 `samber/cc-skills-golang@golang-dependency-injection` 技能
- [ ] 决定项目类型（CLI、库、服务、monorepo）
- [ ] 根据项目规模匹配结构
- [ ] 选择模块名称（匹配仓库 URL、小写、连字符）
- [ ] 运行 `go version` 检测当前 go 版本
- [ ] 运行 `go mod init github.com/user/project-name`
- [ ] 创建 `cmd/{name}/main.go` 作为入口
- [ ] 创建 `internal/` 存放私有代码
- [ ] 仅在需要公共库时才创建 `pkg/`
- [ ] Monorepo：初始化 `go work` 并添加模块
- [ ] 运行 `gofmt -s -w .` 确保格式正确
- [ ] 添加 `.gitignore`，包含 `/vendor/` 和二进制文件模式

## 相关技能

→ 参见 `samber/cc-skills-golang@golang-cli` 技能，了解 CLI 工具结构和 Cobra/Viper 模式。 → 参见 `samber/cc-skills-golang@golang-dependency-injection` 技能，了解 DI 方式对比和组装方法。 → 参见 `samber/cc-skills-golang@golang-linter` 技能，了解 golangci-lint 配置。 → 参见 `samber/cc-skills-golang@golang-continuous-integration` 技能，了解 CI/CD 流水线设置。 → 参见 `samber/cc-skills-golang@golang-design-patterns` 技能，了解架构模式。
