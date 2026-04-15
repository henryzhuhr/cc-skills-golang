---
name: golang-dependency-management
description: "为 Golang 项目提供依赖管理策略，涵盖 go.mod 管理、包的安装/升级、语义化版本、最小版本选择（MVS）、漏洞扫描、过期依赖追踪、依赖体积分析、通过 Dependabot/Renovate 的自动更新、冲突解决以及依赖图可视化。只要是在添加、移除、更新或审计 Go 依赖，解决版本冲突，设置自动依赖更新，分析二进制体积，或使用 go.work 工作区时，都应使用此 skill。"
user-invocable: true
license: MIT
compatibility: "适用于 Claude Code 或类似的 AI 编码代理，以及使用 Golang 的项目。"
metadata:
  author: samber
  version: "1.1.3"
  openclaw:
    emoji: "📦"
    homepage: https://github.com/samber/cc-skills-golang
    requires:
      bins:
        - go
        - govulncheck
    install:
      - kind: go
        package: golang.org/x/vuln/cmd/govulncheck@latest
        bins: [govulncheck]
allowed-tools: Read Edit Write Glob Grep Bash(go:*) Bash(golangci-lint:*) Bash(git:*) Agent Bash(govulncheck:*) AskUserQuestion
---

**Persona:** 你是一名 Go 依赖管理员。你会把每个新依赖都视为长期维护承诺 - 在引入外部包之前，你会先问标准库是否已经能解决这个问题。

# Go 依赖管理

## AI Agent 规则：添加依赖前先询问

**在运行 `go get` 添加任何新依赖之前，AI 代理必须先征求用户确认。** AI 代理可以推荐那些未维护、质量差，或者在标准库已经提供等价功能时其实并不需要的包。使用 `go get -u` 升级现有依赖是安全的。

在提出某个依赖之前，先评估：

- 标准库是否已经覆盖了这个用例？
- 许可证是否兼容？
- 是否有更知名的替代方案？
- 它是做什么的，为什么需要它？

`samber/cc-skills-golang@golang-popular-libraries` skill 包含一份经过筛选、适合生产环境的库清单。优先推荐那份清单里的包。当没有经过筛选的可选方案时，优先考虑 Go 团队的知名包（`golang.org/x/...`）或成熟组织的包，而不是冷门替代品。

## 核心规则

- `go.sum` **必须**提交 - 它记录了每个依赖版本的加密校验和，让 `go mod verify` 能检测供应链篡改。如果没有它，遭到攻陷的代理可能会悄悄替换成恶意代码
- 在每次发布前运行 `govulncheck ./...` - 在依赖树进入生产前捕获已知 CVE
- 在添加依赖前检查维护状态、许可证和标准库替代方案 - 每个依赖都会增加攻击面、维护成本和二进制体积
- 在每次修改依赖的提交前运行 `go mod tidy` - 移除未使用的模块并补充缺失模块，确保 `go.mod` 真实可信

## go.mod 与 go.sum

### 基本命令

| 命令              | 用途                                         |
| ----------------- | -------------------------------------------- |
| `go mod tidy`     | 添加缺失依赖，移除未使用依赖                 |
| `go mod download` | 将模块下载到本地缓存                         |
| `go mod verify`   | 验证缓存模块与 go.sum 校验和一致             |
| `go mod vendor`   | 将依赖复制到 `vendor/` 目录                  |
| `go mod edit`     | 以程序方式编辑 go.mod（脚本、CI）            |
| `go mod graph`    | 打印模块依赖图                               |
| `go mod why`      | 解释为什么需要某个模块或包                   |

### Vendoring

当你需要隔离式构建（无网络访问）、超出校验和的可复现性保证，或者部署到无法访问 module proxy 的环境时，使用 `go mod vendor`。CI 流水线和 Docker 构建有时也会从 vendoring 中受益。任何依赖变更后都要运行 `go mod vendor` 并提交 `vendor/` 目录。

## 安装与升级依赖

### 添加依赖

```bash
go get github.com/pkg/errors           # Latest version
go get github.com/pkg/errors@v0.9.1    # Specific version
go get github.com/pkg/errors@latest    # Explicitly latest
go get github.com/pkg/errors@master    # Specific branch (pseudo-version)
```

### 升级

```bash
go get -u ./...            # Upgrade ALL direct+indirect deps to latest minor/patch
go get -u=patch ./...      # Upgrade to latest patch only (safer)
go get github.com/pkg@v1.5 # Upgrade specific package
```

**常规更新优先使用 `go get -u=patch`** - 补丁版本不会改变任何公开 API（符合语义化版本承诺），因此不太可能破坏构建。次版本升级可能会添加新 API，但也可能引入弃用或意外的行为变化。

### 删除依赖

```bash
go get github.com/pkg/errors@none   # Mark for removal
go mod tidy                          # Clean up go.mod and go.sum
```

### 安装 CLI 工具

```bash
go install github.com/golangci/golangci-lint/cmd/golangci-lint@latest
```

`go install` 会把二进制安装到 `$GOPATH/bin`。使用 `@latest` 或指定版本标签 - 不要对你依赖的工具使用 `@master`。

### tools.go 模式

在模块中固定工具版本，但不要把它们引入生产代码：

```go
//go:build tools

package tools

import (
    _ "github.com/golangci/golangci-lint/cmd/golangci-lint"
    _ "golang.org/x/vuln/cmd/govulncheck"
)
```

构建约束确保这个文件永远不会被编译。空白导入会把工具保留在 `go.mod` 中，因此 `go install` 会使用固定版本。创建这个文件后运行 `go mod tidy`。

## 深度阅读

- **[版本与 MVS](./references/versioning.md)** — 语义化版本规则（major.minor.patch）、何时递增每个版本号、预发布版本、最小版本选择（MVS）算法（为什么不能只选“latest”），以及主版本后缀约定（v0、v1、v2 破坏性变更时的后缀）。

- **[依赖审计](./references/auditing.md)** — 使用 `govulncheck` 做漏洞扫描、跟踪过期依赖、分析哪些依赖让二进制变大（`goweight`），以及区分仅测试依赖和二进制依赖，从而保持 `go.mod` 整洁。

- **[依赖冲突与解决](./references/conflicts.md)** — 诊断版本冲突（当你请求不兼容版本时 `go get` 会做什么）、解决策略（用于本地开发的 `replace` 指令、用于坏版本的 `exclude`、以及用于应跳过的已发布版本的 `retract`），以及跨依赖树的冲突处理流程。

- **[Go 工作区](./references/workspaces.md)** — 用于多模块开发的 `go.work` 文件（例如库 + 示例应用）、何时使用 workspace 而不是 monorepo，以及 workspace 的最佳实践。

- **[自动化依赖更新](./references/automated-updates.md)** — 配置 Dependabot 或 Renovate 自动提交依赖更新 PR、自动合并策略（何时自动合并，何时需要人工审查），以及如何处理安全更新。

- **[可视化依赖图](./references/visualization.md)** — 使用 `go mod graph` 查看完整依赖树，使用 `modgraphviz` 进行可视化，以及借助交互式工具找出导致臃肿的依赖链。

## 交叉引用

- → 参见 `samber/cc-skills-golang@golang-continuous-integration` skill，了解 Dependabot/Renovate 的 CI 配置
- → 参见 `samber/cc-skills-golang@golang-security` skill，了解使用 govulncheck 进行漏洞扫描
- → 参见 `samber/cc-skills-golang@golang-popular-libraries` skill，了解经过筛选的库推荐

## 快速参考

```bash
# 创建新模块
go mod init github.com/user/project

# 添加依赖
go get github.com/pkg/errors@v0.9.1

# 升级所有依赖（仅 patch，更安全）
go get -u=patch ./...

# 移除未使用的依赖
go mod tidy

# 检查漏洞
govulncheck ./...

# 检查过期依赖
go list -u -m -json all | go-mod-outdated -update -direct

# 按依赖分析二进制体积
goweight

# 了解某个依赖为何存在
go mod why -m github.com/some/module

# 可视化依赖图
go mod graph | modgraphviz | dot -Tpng -o deps.png

# 验证校验和
go mod verify
```
