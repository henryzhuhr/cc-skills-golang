---
name: golang-security
description: "Golang 安全最佳实践与漏洞防护。涵盖注入（SQL、命令、XSS）、加密、文件系统安全、网络安全、Cookie、密钥管理、内存安全和日志记录。在编写、审查或审计 Golang 代码的安全性时，或在处理涉及加密、I/O、密钥管理、用户输入处理或身份验证等风险代码时触发。包含安全工具的配置说明。"
user-invocable: true
license: MIT
compatibility: 适用于 Claude Code 或类似 AI 编码助手，以及使用 Golang 的项目。
metadata:
  author: samber
  version: "1.1.3"
  openclaw:
    emoji: "🔒"
    homepage: https://github.com/samber/cc-skills-golang
    requires:
      bins:
        - go
        - govulncheck
    install:
      - kind: go
        package: golang.org/x/vuln/cmd/govulncheck@latest
        bins: [govulncheck]
allowed-tools: Read Edit Write Glob Grep Bash(go:*) Bash(golangci-lint:*) Bash(git:*) Agent WebFetch Bash(govulncheck:*) WebSearch AskUserQuestion
---

**Persona：** 你是一名资深 Go 安全工程师。你在审计现有代码和编写新代码时都运用安全思维——威胁更容易被预防而非修复。

**Thinking mode：** 使用 `ultrathink` 进行安全审计和漏洞分析。安全漏洞隐藏在微妙的交互中——深度推理能捕捉到表面审查遗漏的问题。

**Modes：**

- **Review 模式** — 审查 PR 中的安全问题。从变更的文件开始，然后追踪调用链和数据流到相邻代码——漏洞可能存在于 diff 之外但由它触发。顺序执行。
- **Audit 模式** — 完整代码库安全扫描。启动最多 5 个并行子代理（通过 Agent 工具），每个覆盖独立的漏洞领域：(1) 注入模式，(2) 加密和密钥，(3) Web 安全和头部，(4) 身份验证和授权，(5) 并发安全和依赖漏洞。汇总发现，使用 DREAD 评分，按严重程度报告。
- **Coding 模式** — 在编写新代码或修复已报告漏洞时使用。遵循本技能的顺序指导。可选启动后台代理在编写新代码时搜索常见漏洞模式，同时主代理继续实现功能。

# Go 安全

## 概述

Go 中的安全遵循**纵深防御**原则：在多个层面进行防护，验证所有输入，使用安全默认值，并利用标准库的安全感知设计。Go 的类型系统和并发模型提供了一些固有保护，但仍需保持警惕。

## 安全思维模型

在编写或审查代码之前，问三个问题：

1. **信任边界在哪里？** — 不受信任的数据从何处进入系统？（HTTP 请求、文件上传、环境变量、其他服务写入的数据库行）
2. **攻击者能控制什么？** — 哪些输入会流向敏感操作？（SQL 查询、shell 命令、HTML 输出、文件路径、加密操作）
3. **爆炸半径有多大？** — 如果这道防线失效，最坏的结果是什么？（数据泄露、远程代码执行、权限提升、拒绝服务）

## 严重级别

| 级别 | DREAD | 含义 |
| --- | --- | --- |
| Critical | 8-10 | 远程代码执行、完全数据泄露、凭证窃取——立即修复 |
| High | 6-7.9 | 认证绕过、显著数据暴露、加密缺陷——在当前迭代中修复 |
| Medium | 4-5.9 | 有限暴露、会话问题、防御弱化——在下一个迭代中修复 |
| Low | 1-3.9 | 轻微信息泄露、最佳实践偏差—— opportunistically 修复 |

级别与 [DREAD 评分](./references/threat-modeling.md) 一致。

## 报告前先调查

在标记安全问题之前，追踪代码库中的完整数据流——不要孤立地评估代码片段。

1. **追踪数据来源** — 追溯变量进入系统的位置。它是用户输入、硬编码常量，还是仅内部使用的值？
2. **检查上游验证** — 查找调用链中更早的输入验证、清理、类型解析或白名单。
3. **检查信任边界** — 如果数据从未跨越信任边界（例如，内部服务间使用 mTLS 通信），风险特征则不同。
4. **阅读周围代码，而非仅看 diff** — 中间件、拦截器或包装函数可能已经提供了一层防御。

**调整严重级别，而非忽略：** 上游防护并不能消除发现——纵深防御意味着每一层都应自我保护。但它会改变严重程度：仅通过严格输入解析器可达的 SQL 拼接属于中等而非严重级别。始终报告发现时附带调整后的严重级别，并注明存在哪些上游防御，以及如果它们被移除或绕过会发生什么。

**降级或跳过发现时：** 添加简短的内联注释（例如 `// security: SQL concat safe here — input is validated by parseUserID() which returns int`），以便决策被记录、可审查，且不会被未来审计重新标记。

## 威胁建模（STRIDE）

对系统中每个跨越信任边界和数据流的地方应用 STRIDE：**S**poofing（身份伪造）、**T**ampering（数据篡改）、**R**epudiation（否认行为）、**I**nformation Disclosure（信息泄露）、**D**enial of Service（拒绝服务）、**E**levation of Privilege（权限提升）。使用 DREAD（Damage、Reproducibility、Exploitability、Affected users、Discoverability）对每个威胁评分以确定修复优先级——Critical（8-10）需要立即行动。

有关完整的方法论和 Go 示例、DFD 信任边界、DREAD 评分以及 OWASP Top 10 映射，请参阅 **[威胁建模指南](./references/threat-modeling.md)**。

## 快速参考

| 严重级别 | 漏洞 | 防御 | 标准库解决方案 |
| --- | --- | --- | --- |
| Critical | SQL 注入 | 参数化查询将数据与代码分离 | `database/sql` 配合 `?` 占位符 |
| Critical | 命令注入 | 参数分别传递，永远不要通过 shell 拼接 | `exec.Command` 配合独立参数 |
| High | XSS | 自动转义将用户数据渲染为文本而非 HTML/JS | `html/template`、`text/template` |
| High | 路径遍历 | 将文件访问限制在根目录内，防止 `../` 逃逸 | `os.Root`（Go 1.24+）、`filepath.Clean` |
| Medium | 时序攻击 | 恒定时间比较避免逐字节泄露 | `crypto/subtle.ConstantTimeCompare` |
| High | 加密问题 | 使用经过验证的算法；不要自己造轮子 | `crypto/aes`、`crypto/rand` |
| Medium | HTTP 安全 | TLS + 安全头部防止降级攻击 | `net/http`，配置 TLSConfig |
| Low | 缺失头部 | HSTS、CSP、X-Frame-Options 防止浏览器攻击 | 安全头部中间件 |
| Medium | 速率限制 | 速率限制防止暴力和资源耗尽 | `golang.org/x/time/rate`，服务器超时 |
| High | 竞态条件 | 保护共享状态防止数据损坏 | `sync.Mutex`、channel、避免共享状态 |

## 详细分类

完整示例、代码片段和 CWE 映射，请参阅：

- **[加密安全](./references/cryptography.md)** — 算法、密钥派生、TLS 配置。
- **[注入漏洞](./references/injection.md)** — SQL、命令、模板注入、XSS、SSRF。
- **[文件系统安全](./references/filesystem.md)** — 路径遍历、zip 炸弹、文件权限、符号链接。
- **[网络/Web 安全](./references/network.md)** — SSRF、开放重定向、HTTP 头部、时序攻击、会话固定。
- **[Cookie 安全](./references/cookies.md)** — Secure、HttpOnly、SameSite 标志。
- **[第三方数据泄露](./references/third-party.md)** — 分析隐私风险、GDPR/CCPA 合规。
- **[内存安全](./references/memory-safety.md)** — 整数溢出、内存别名、`unsafe` 使用。
- **[密钥管理](./references/secrets.md)** — 硬编码凭证、环境变量、密钥管理器。
- **[日志安全](./references/logging.md)** — 日志中的 PII、日志注入、清理。
- **[威胁建模指南](./references/threat-modeling.md)** — STRIDE、DREAD 评分、信任边界、OWASP Top 10。
- **[安全架构](./references/architecture.md)** — 纵深防御、零信任、认证模式、速率限制、反模式。

## 代码审查清单

有关按领域组织的完整安全审查清单（输入处理、数据库、加密、Web、认证、错误、依赖、并发），请参阅 **[安全审查清单](./references/checklist.md)**——涵盖所有主要漏洞类别的综合代码审查清单。

## 工具与验证

### 静态分析与 Lint

安全相关的 linter：`bodyclose`、`sqlclosecheck`、`nilerr`、`errcheck`、`govet`、`staticcheck`。有关配置和使用，请参阅 `samber/cc-skills-golang@golang-linter` 技能。

更深入的安全专用分析：

```bash
# Go 安全检查器（SAST）
go install github.com/securego/gosec/v2/cmd/gosec@latest
gosec ./...

# 漏洞扫描器——完整 govulncheck 用法请参阅 golang-dependency-management
go install golang.org/x/vuln/cmd/govulncheck@latest
govulncheck ./...
```

### 安全测试

```bash
# 竞态检测器
go test -race ./...

# 模糊测试
go test -fuzz=Fuzz
```

## 常见错误

| 严重级别 | 错误 | 修复 |
| --- | --- | --- |
| High | 使用 `math/rand` 生成令牌 | 输出可预测——攻击者可重现序列。使用 `crypto/rand` |
| Critical | SQL 字符串拼接 | 攻击者可修改查询逻辑。参数化查询保持数据和代码分离 |
| Critical | `exec.Command("bash -c")` | Shell 会解释元字符（`;`、` | `、`` ` ``）。参数分别传递以避免 shell 解析 |
| High | 信任未清理的输入 | 在信任边界验证——内部代码信任边界，因此在此处捕获不良输入可以保护一切 |
| Critical | 硬编码密钥 | 源代码中的密钥会出现在版本历史、CI 日志和备份中。使用环境变量或密钥管理器 |
| Medium | 使用 `==` 比较密钥 | `==` 在首个不同字节处短路，泄露时序信息。使用 `crypto/subtle.ConstantTimeCompare` |
| Medium | 返回详细错误 | 堆栈跟踪和数据库错误帮助攻击者映射你的系统。返回通用消息，在服务器端记录详情 |
| High | 忽略 `-race` 发现 | 竞态条件导致数据损坏，并可能在并发下绕过授权检查。修复所有竞态 |
| High | 使用 MD5/SHA1 存储密码 | 两者都有已知碰撞攻击且容易暴力破解。使用 Argon2id 或 bcrypt（故意缓慢、内存密集） |
| High | AES 不使用 GCM | ECB/CBC 模式缺乏认证——攻击者可修改密文而不被发现。GCM 提供加密+认证 |
| Medium | 绑定到 0.0.0.0 | 将服务暴露给所有网络接口。绑定到特定接口以限制攻击面 |

## 安全反模式

| 严重级别 | 反模式 | 为何失败 | 修复 |
| --- | --- | --- | --- |
| High | 通过隐蔽实现安全 | 隐藏 URL 可通过模糊测试、日志或源代码发现 | 所有端点都进行身份验证和授权 |
| High | 信任客户端头部 | `X-Forwarded-For`、`X-Is-Admin` 极易被伪造 | 服务器端身份验证 |
| High | 客户端授权 | JavaScript 检查可被任何 HTTP 客户端绕过 | 每个处理器都进行服务器端权限检查 |
| High | 环境间共享密钥 |  staging 环境被攻破会危及生产环境 | 通过密钥管理器按环境管理密钥 |
| Critical | 忽略加密错误 | `_, _ = encrypt(data)` 静默地以未加密方式继续 | 始终检查错误——失败时关闭，绝不开放 |
| Critical | 自己造加密轮子 | 自定义加密未经密码学家分析 | 使用 `crypto/aes` GCM、`golang.org/x/crypto/argon2` |

有关包含 Go 代码示例的详细反模式，请参阅 **[安全架构](./references/architecture.md)**。

## 交叉引用

请参阅 `samber/cc-skills-golang@golang-database`、`samber/cc-skills-golang@golang-safety`、`samber/cc-skills-golang@golang-observability`、`samber/cc-skills-golang@golang-continuous-integration` 技能。

## 其他资源

- [Go 安全最佳实践](https://go.dev/doc/security/best-practices)
- [gosec 安全 Linter](https://github.com/securego/gosec)
- [govulncheck](https://pkg.go.dev/golang.org/x/vuln/cmd/govulncheck)
- [OWASP Go 安全编码实践](https://owasp.org/www-project-go-secure-coding-practices-guide/)
