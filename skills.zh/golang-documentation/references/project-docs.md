# 项目文档

→ 关于自动化生成 Changelog 和发布工作流，参见 `samber/cc-skills-golang@golang-continuous-integration` skill。

## README 文档

每个项目都必须有 `LICENSE` 文件。README 是项目首页。它应该简单、清晰、便于快速浏览。可直接复制的空模板位于 [templates/README.md](../assets/templates/README.md)。

### 章节顺序

请严格按照这个顺序排列（模板里已经包含所有章节）：

1. **标题** - 项目名，使用 `# heading`
2. **徽章** - shields.io 图标（Go 版本、许可证、CI、覆盖率、Go Report Card）
3. **摘要** - 用 1-2 句话解释项目做什么
4. **演示** - 代码片段（库）、GIF/视频（CLI）或截图（Web UI）
5. **快速开始** - 安装 + 最小可运行示例
6. **功能 / 规格** - 最长的一节，按功能领域组织
7. **贡献** - 链接到 CONTRIBUTING.md，或者如果很短就直接内联
8. **许可证** - 许可证名称 + 链接

模板中还包含面向应用的注释掉的章节（二进制下载表、Docker、Homebrew），需要时可以取消注释。

---

## CONTRIBUTING 文档

目标：新的贡献者应当能够克隆仓库、做出修改并在 **10 分钟内** 跑通测试。如果项目比这更慢，就添加工具来修复它。

可从 [templates/CONTRIBUTING.md](../assets/templates/CONTRIBUTING.md) 复制模板。

### 10 分钟规则

如果环境搭建超过 10 分钟，请增加这些改进：

| 问题 | 解决方案 |
| --- | --- |
| 构建步骤复杂 | 增加 `Makefile`，提供 `make build`、`make test`、`make lint` |
| 依赖外部服务 | 为本地开发增加 `docker-compose.yml` |
| 开发环境不一致 | 增加 `.devcontainer/` 供 VS Code devcontainer 使用 |
| 测试套件太慢 | 将单元测试（快）与集成测试（build tags）分开 |
| 文档缺失 | 增加 `make help`，列出可用目标 |

---

## 变更日志

每次发布都必须更新 CHANGELOG。记录每个版本的重要变更。使用 [Keep a Changelog](https://keepachangelog.com/) 格式。可从 [templates/CHANGELOG.md](../assets/templates/CHANGELOG.md) 复制模板。

### 格式

```markdown
## [1.2.0] - 2026-03-08

### Added

- New `WithTimeout` option for client configuration

### Changed

- Improved retry logic to use exponential backoff

### Fixed

- Race condition in connection pool under heavy load

### Deprecated

- `SetTimeout()` method — use `WithTimeout()` option instead

[1.2.0]: https://github.com/{owner}/{repo}/compare/v1.1.0...v1.2.0
```

### 变更类别

- **Added** - 新功能
- **Changed** - 现有功能的变化
- **Deprecated** - 将被移除的功能
- **Removed** - 已移除的功能
- **Fixed** - 修复 bug
- **Security** - 安全漏洞修复

### GitHub Releases 作为替代方案

对于更简单的项目，GitHub Releases 可以替代 CHANGELOG 文件。GoReleaser 会根据 git commits 自动生成发布说明。

---

## 分发

**你必须提供多种安装路径**（二进制、容器、APT/Homebrew/… 包管理器、源码）。原因如下：

- 每种安装方式都会为不同用户群体减少阻力
- 用户会采用符合自己工作流的工具，而不是强迫他们改变工作流的工具
- 单一安装路径会在采用上形成隐性税负 - DevOps 工程师会跳过需要 npm 的工具，macOS 开发者会跳过没有 Homebrew 的工具
- 用户**想要**使用的工具传播速度，比用户**不得不**使用的工具更快

### Dockerfile 最佳实践

使用多阶段构建，并生成一个尽可能小的最终镜像：

```dockerfile
# Build stage
FROM golang:1.26-alpine AS builder
WORKDIR /app
COPY go.mod go.sum ./
RUN go mod download
COPY . .
RUN CGO_ENABLED=0 go build -ldflags="-s -w" -o /app/binary ./cmd/server

# Final stage
FROM gcr.io/distroless/static-debian12:nonroot
COPY --from=builder /app/binary /binary
ENTRYPOINT ["/binary"]
```
