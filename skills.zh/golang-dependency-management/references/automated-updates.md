# 自动化依赖更新

自动化 minor/patch 依赖更新可以减轻维护负担，并确保你及时获得安全修复。这需要一个可靠的 CI 流水线 - 任何自动合并之前，测试和 lint 都必须通过。

## Dependabot 与 Renovate

| 功能 | Dependabot | Renovate |
| --- | --- | --- |
| 平台 | 仅 GitHub | GitHub、GitLab、Bitbucket、自托管 |
| `go mod tidy` | 自动 | 需显式启用（`gomodTidy`） |
| 自动合并 | 需要单独 workflow | 原生支持 |
| 分组 | 基于模式 | 规则更灵活 |
| Monorepo 支持 | 基础 | 感知 Go workspace |
| 正则管理器 | 否 | 是（Dockerfile、Makefile 等） |

**Renovate 通常更成熟、可配置性也更强。** 如果项目只面向 GitHub，Dependabot 更容易上手。

## 自动合并策略

- **minor 和 patch 更新**：CI 通过后自动合并（测试 + lint + govulncheck）
- **major 更新**：创建 PR 供人工审查（可能包含破坏性变更）
- **安全更新**：无论版本提升类型如何，都自动合并

关于 workflow 配置文件（dependabot.yml、renovate.json、自动合并 workflow），参见 `samber/cc-skills-golang@golang-continuous-integration` skill。

## 更新验证

在提交依赖更新之前：

0. 根据变更日志中的新特性，考虑是否能顺手改进项目
1. 运行 `go test ./...` 和 `go build ./...`
2. 使用 `govulncheck ./...` 扫描
3. major 版本升级可能包含破坏性变更 - 包的 changelog 会记录这些变化
4. 在新版本带来更好代码结构或更清晰表达时，采纳新增 API 或模式
