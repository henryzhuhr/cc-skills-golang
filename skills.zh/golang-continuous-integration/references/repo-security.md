# 仓库安全设置

创建 workflow 文件后，始终要提醒开发者配置这些 GitHub 仓库设置。这些不是可选项 - 它们是让 CI 流水线可信的安全基础。

先从 git remote 中确定项目的 GitHub URL（例如 `git remote -v`），然后为这些设置页面构建可点击链接。对于托管在 `https://github.com/{owner}/{repo}` 的项目，相关链接如下：

- 分支保护：`https://github.com/{owner}/{repo}/settings/branches`
- Actions 权限：`https://github.com/{owner}/{repo}/settings/actions`
- Secrets：`https://github.com/{owner}/{repo}/settings/secrets/actions`
- Environments：`https://github.com/{owner}/{repo}/settings/environments`

把这些链接提供给开发者，这样他们可以直接点击进入正确的设置页面。

## 分支保护规则

为 `main`（或默认分支）配置分支保护规则：

1. **要求先创建 pull request 才能合并** - 防止直接推送到 main
2. **要求审批**（至少 1 个）- 禁止在未经审查的情况下自我合并
3. **当推送新提交时撤销过期的 pull request 审批** - 防止先审批、后偷偷追加修改
4. **要求状态检查通过后才能合并** - 将所有 CI workflow job 名称添加为必需检查（例如 `Test (Go 1.24)`、`Test (Go stable)`、`Lint`）
5. **要求分支在合并前保持最新** - 防止合并那些尚未基于最新 main 测试过的过期 PR
6. **不要允许绕过上述设置** - 这同样适用于管理员

## Workflow 权限

在仓库级别将默认的 `GITHUB_TOKEN` 设为**只读**：

1. 进入 **Actions permissions**（上面的链接）
2. Workflow 权限必须遵循最小权限原则。在 **Workflow permissions** 下，选择 **"Read repository contents and packages permissions"**
3. 取消勾选 **"Allow GitHub Actions to create and approve pull requests"**（除非确实需要自动合并 - 那么只在该用途下勾选）

这意味着 workflow 默认没有写权限。每个需要提升权限的 workflow 都必须在 `permissions:` 块中显式声明。这样可以形成纵深防御：即使某个 workflow 被攻破，除非明确授权，否则它也不能向仓库写入内容。

## Fork Pull Request 限制

对于公开/开源仓库：

1. 在 **Actions permissions**（上面的链接）中，将 **"Fork pull request workflows from outside collaborators"** 设为 **"Require approval for all outside collaborators"**
2. 这可以阻止不受信任的 fork 运行会消耗 Actions 配额或访问 secrets 的 workflow
3. 永远不要对不可信代码使用 `pull_request_target` - 它会以 base repo 的写权限运行

## Secrets 和 Environments

- 永远不要把 secrets 写进 workflow 文件 - 请使用 **Secrets** 设置（上面的链接）
- 对于发布 workflow，创建一个带有必需审阅者的 **"release" environment**，在发布前增加人工审批关卡
- 定期轮换 `CODECOV_TOKEN` 和其他第三方 token

## 权限速查表

提醒开发者注意每种权限的安全含义：

| 权限 | 需要该权限的工作流 | 风险 |
| --- | --- | --- |
| `contents: read` | 所有工作流 | **Low** - 只读，默认安全 |
| `contents: write` | Release、auto-merge | **High** - 可以修改仓库内容、创建 releases |
| `packages: write` | Docker | **High** - 可以向 GHCR 推送容器镜像 |
| `pull-requests: write` | Auto-merge | **High** - 可以合并 PR、批准更改 |
| `attestations: write` | Docker | **Medium** - 可以创建 provenance/SBOM attestations |
| `id-token: write` | Docker | **Medium** - 用于签名 attestations 的 OIDC token |
| `security-events: write` | Security/SAST、Docker | **Medium** - 可以将 SARIF 上传到 Security 标签页 |

始终优先使用最小权限范围。如果某个 workflow 只需要 `contents: read`，就不要授予 `contents: write`。
