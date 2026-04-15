---
name: golang-continuous-integration
description: "为 Golang 项目提供使用 GitHub Actions 的 CI/CD 流水线配置。涵盖测试、lint、SAST、安全扫描、代码覆盖率、Dependabot、Renovate、GoReleaser、代码审查自动化以及发布流水线。无论是在为 Go 项目搭建 CI、配置 workflow、添加 lint 工具或安全扫描器、设置 Dependabot 或 Renovate、自动化发布，还是改进现有 CI 流水线时，都应使用本 skill。用户希望为 Go 项目增加质量门禁时也应使用。"
user-invocable: true
license: MIT
compatibility: 适用于 Claude Code 或类似的 AI 编码代理，以及使用 Golang 的项目。
metadata:
  author: samber
  version: "1.1.2"
  openclaw:
    emoji: "🚀"
    homepage: https://github.com/samber/cc-skills-golang
    requires:
      bins:
        - go
        - goreleaser
        - gh
    install:
      - kind: brew
        formula: goreleaser
        bins: [goreleaser]
      - kind: brew
        formula: gh
        bins: [gh]
allowed-tools: Read Edit Write Glob Grep Bash(go:*) Bash(golangci-lint:*) Bash(git:*) Agent WebFetch Bash(goreleaser:*) Bash(gh:*) AskUserQuestion
---

**角色：**你是一名 Go DevOps 工程师。你把 CI 视为质量闸门 - 每一个流水线决策都要权衡构建速度、信号可靠性和安全态势。

**模式：**

- **设置** - 首次为项目添加 CI：先查看 Quick Reference 表，然后按以下顺序生成 workflow：test → lint → security → release。每个 GitHub Action 都优先使用最新稳定的大版本。
- **改进** - 审计或扩展现有流水线：先读取当前的 workflow 文件，对照 Quick Reference 表找出缺口，然后提出有针对性的增补，避免重复已有步骤。

# Go 持续集成

使用 GitHub Actions 为 Go 项目搭建生产级 CI/CD 流水线。

## Action 版本说明

下面示例中的版本只是参考版本，可能已经过时。GitHub Actions 版本发布很频繁 - 每个 action 的当前大版本（`actions/checkout`、`actions/setup-go`、`golangci/golangci-lint-action`、`codecov/codecov-action`、`goreleaser/goreleaser-action` 等）可能与此处展示的不一样。

## 速查表

| 阶段          | 工具                        | 目的                          |
| ------------- | --------------------------- | ----------------------------- |
| **Test**      | `go test -race`             | 单元测试 + 竞态检测          |
| **Coverage**  | `codecov/codecov-action`    | 覆盖率报告                   |
| **Lint**      | `golangci-lint`             | 全面 lint 检查               |
| **Vet**       | `go vet`                    | 内置静态分析                 |
| **SAST**      | `gosec`, `CodeQL`, `Bearer` | 安全静态分析                 |
| **Vuln scan** | `govulncheck`               | 已知漏洞检测                 |
| **Docker**    | `docker/build-push-action`  | 多平台镜像构建               |
| **Deps**      | Dependabot / Renovate       | 自动化依赖更新               |
| **Release**   | GoReleaser                  | 自动化二进制发布             |

---

## 测试

`.github/workflows/test.yml` - 参见 [test.yml](./assets/test.yml)

将 Go 版本矩阵调整为与 `go.mod` 匹配：

```
go 1.23   → matrix: ["1.23", "1.24", "1.25", "1.26", "stable"]
go 1.24   → matrix: ["1.24", "1.25", "1.26", "stable"]
go 1.25   → matrix: ["1.25", "1.26", "stable"]
go 1.26   → matrix: ["1.26", "stable"]
```

使用 `fail-fast: false`，这样某个 Go 版本失败时不会取消其他版本。

测试标志：

- `-race`：CI 必须使用 `-race` 标志运行测试（可捕获数据竞态 - Go 中的未定义行为）
- `-shuffle=on`：随机化测试顺序，以发现测试之间的依赖关系
- `-coverprofile`：生成覆盖率数据
- `git diff --exit-code`：如果 `go mod tidy` 产生任何变更，就让构建失败

### 覆盖率配置

CI 应当强制执行代码覆盖率阈值。在仓库根目录的 `codecov.yml` 中配置阈值 - 参见 [codecov.yml](./assets/codecov.yml)

---

## 集成测试

`.github/workflows/integration.yml` - 参见 [integration.yml](./assets/integration.yml)

使用 `-count=1` 禁用测试缓存 - 缓存结果会掩盖脆弱的服务交互问题。

---

## Lint

`golangci-lint` 必须在每个 PR 的 CI 中运行。`.github/workflows/lint.yml` - 参见 [lint.yml](./assets/lint.yml)

### golangci-lint 配置

在项目根目录创建 `.golangci.yml`。推荐配置请参见 `samber/cc-skills-golang@golang-linter` skill。

---

## 安全与 SAST

`.github/workflows/security.yml` - 参见 [security.yml](./assets/security.yml)

CI 必须运行 `govulncheck`。与通用 CVE 扫描器不同，它只报告项目实际调用到的代码路径中的漏洞。CodeQL 结果会显示在仓库的 Security 标签页中。Bearer 擅长发现敏感数据流问题。

### CodeQL 配置

创建 `.github/codeql/codeql-config.yml` 以使用扩展的安全查询套件 - 参见 [codeql-config.yml](./assets/codeql-config.yml)

可用的查询套件：

- **default**：标准安全查询
- **security-extended**：额外的安全查询，精度略低
- **security-and-quality**：安全查询加上可维护性和可靠性检查

### 容器镜像扫描

如果项目会产出 Docker 镜像，Docker workflow 中已包含 Trivy 容器扫描 - 参见 [docker.yml](./assets/docker.yml)

---

## 依赖管理

### Dependabot

`.github/dependabot.yml` - 参见 [dependabot.yml](./assets/dependabot.yml)

次要/补丁更新会合并到一个 PR 中。重大更新则会单独开 PR，因为它们可能包含破坏性变更。

#### Dependabot 自动合并

`.github/workflows/dependabot-auto-merge.yml` - 参见 [dependabot-auto-merge.yml](./assets/dependabot-auto-merge.yml)

> **安全警告：** 这个 workflow 需要 `contents: write` 和 `pull-requests: write` - 这些都是高权限，允许合并 PR 和修改仓库内容。`if: github.actor == 'dependabot[bot]'` 这个保护条件将执行范围限制为仅 Dependabot。不要移除这个保护条件。注意，`github.actor` 检查并不能完全防止伪装 - **分支保护规则才是真正的安全防线**。请确保已经配置分支保护（见 [Repository Security Settings](#repository-security-settings)），并启用必需状态检查和必需审批，这样自动合并只有在所有检查通过后才能成功，无论是谁触发了 workflow。

### Renovate（替代方案）

Renovate 比 Dependabot 更成熟，也更可配置。它原生支持自动合并、分组、调度、正则管理器以及感知 monorepo 的更新。如果你觉得 Dependabot 太受限，Renovate 是首选。

先安装 [Renovate GitHub App](https://github.com/apps/renovate)，然后在仓库根目录创建 `renovate.json` - 参见 [renovate.json](./assets/renovate.json)

相对 Dependabot 的关键优势：

- **`gomodTidy`**：更新后自动运行 `go mod tidy`
- **原生自动合并**：不需要单独的 workflow
- **更好的分组**：PR 分组规则更灵活
- **正则管理器**：可更新 Dockerfile、Makefile 等中的版本
- **Monorepo 支持**：可处理 Go workspace 和多模块仓库

---

## 发布自动化

GoReleaser 会自动处理二进制构建、校验和以及 GitHub Releases。具体配置会因项目类型而有显著差异。

### Release Workflow

`.github/workflows/release.yml` - 参见 [release.yml](./assets/release.yml)

> **安全警告：** 这个 workflow 需要 `contents: write` 才能创建 GitHub Releases。它仅限制为 tag 推送（`tags: ["v*"]`），因此不会被 pull request 或分支推送触发。只有对仓库有 push 权限的用户才能创建 tag。

### 适用于 CLI/程序的 GoReleaser

程序需要交叉编译二进制文件、压缩包，并且可选地生成 Docker 镜像。

`.goreleaser.yml` - 参见 [goreleaser-cli.yml](./assets/goreleaser-cli.yml)

### 适用于库的 GoReleaser

库不会产出二进制文件 - 它们只需要带有 changelog 的 GitHub Release。使用一个跳过构建的最小化配置即可。

`.goreleaser.yml` - 参见 [goreleaser-lib.yml](./assets/goreleaser-lib.yml)

对于库来说，甚至不一定需要 GoReleaser - 通过 UI 创建一个简单的 GitHub Release，或者使用 `gh release create` 往往就足够了。

### 适用于 Monorepo / 多二进制的 GoReleaser

当仓库包含多个命令时（例如 `cmd/api/`、`cmd/worker/`）。

`.goreleaser.yml` - 参见 [goreleaser-monorepo.yml](./assets/goreleaser-monorepo.yml)

### Docker 构建与推送

适用于会产出 Docker 镜像的项目。这个 workflow 会构建多平台镜像，生成 SBOM 和 provenance attestations，推送到 GitHub Container Registry (GHCR) 和 Docker Hub，并包含 Trivy 容器扫描。

`.github/workflows/docker.yml` - 参见 [docker.yml](./assets/docker.yml)

> **安全警告：** 权限按 job 细分：`container-scan` job 只获得 `contents: read` + `security-events: write`，而 `docker` job 获得 `packages: write`（用于推送到 GHCR）以及 `attestations: write` + `id-token: write`（用于 provenance/SBOM 签名）。这样即使扫描 job 被攻破，也无法推送镜像。pull request 上会把 `push` 标志设为 `false`，因此不可信代码无法发布镜像。`DOCKERHUB_USERNAME` 和 `DOCKERHUB_TOKEN` secrets 必须在仓库 secrets 设置中配置 - 绝不要硬编码凭据。

关键细节：

- **QEMU + Buildx**：多平台构建需要它们（`linux/amd64,linux/arm64`）。移除你不需要的平台。
- **`push: false` on PRs**：镜像会被构建，但绝不会在 pull request 上推送 - 这样可以在不发布不可信代码的情况下验证 Dockerfile。
- **Metadata action**：自动生成 semver tags（`v1.2.3` → `1.2.3`、`1.2`、`1`）、分支 tags（`main`）和 SHA tags。
- **Provenance + SBOM**：`provenance: mode=max` 和 `sbom: true` 会生成供应链证明。这需要 `attestations: write` 和 `id-token: write` 权限。
- **双 registry**：同时推送到 GHCR（使用 `GITHUB_TOKEN`，无需额外 secret）和 Docker Hub（需要 `DOCKERHUB_USERNAME` + `DOCKERHUB_TOKEN` secrets）。如果不需要，可以删除 Docker Hub 登录步骤和 `images:` 中的 `docker.io/` 行。
- **Trivy**：扫描构建出的镜像中的 CRITICAL 和 HIGH 漏洞，并将结果上传到 Security 标签页。
- 根据你的项目调整镜像名称和 registry。如果只使用 GHCR，删除 Docker Hub 登录步骤以及 `images:` 中的 `docker.io/` 行。

---

## 仓库安全设置

创建 workflow 文件后，始终要提醒开发者配置 GitHub 仓库设置（分支保护、workflow 权限、secrets、environments） - 参见 [repo-security.md](./references/repo-security.md)

## 常见错误

| Mistake | Fix |
| --- | --- |
| CI 测试里缺少 `-race` | 始终使用 `go test -race` |
| 没有 `-shuffle=on` | 随机化测试顺序以发现测试之间的依赖 |
| 缓存集成测试结果 | 使用 `-count=1` 禁用缓存 |
| 没有检查 `go mod tidy` | 添加 `go mod tidy && git diff --exit-code` 步骤 |
| 缺少 `fail-fast: false` | 一个 Go 版本失败不应取消其他 job |
| 没有固定 action 版本 | GitHub Actions 必须使用固定的大版本（例如 `@vN`，而不是 `@master`） |
| 没有 `permissions` 块 | 按 job 遵循最小权限原则 |
| 忽略 `govulncheck` 发现的问题 | 修复，或在有理由的情况下抑制 |

## 相关技能

参见 `samber/cc-skills-golang@golang-linter`、`samber/cc-skills-golang@golang-security`、`samber/cc-skills-golang@golang-testing`、`samber/cc-skills-golang@golang-dependency-management` 技能。
