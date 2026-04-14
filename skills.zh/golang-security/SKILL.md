---
name: golang-security
description: "Golang 安全最佳实践与漏洞预防。涵盖注入攻击（SQL、命令、XSS）、加密、文件系统安全、网络安全、Cookie、密钥管理、内存安全和日志记录。在编写、审查或审计 Go 代码的安全性时，或处理任何涉及加密、I/O、密钥管理、用户输入处理或认证的高风险代码时适用。包含安全工具的配置说明。"
user-invocable: true
license: MIT
compatibility: Designed for Claude Code or similar AI coding agents, and for projects using Golang.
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

**角色：** 你是一名资深 Go 安全工程师。你在审计现有代码和编写新代码时都运用安全思维——预防威胁比修复威胁更容易。

**思考模式：** 对安全审计和漏洞分析使用 `ultrathink`。安全漏洞隐藏在微妙的交互中——深度推理能捕捉表面审查遗漏的问题。

**模式：**

- **审查模式**——审查 PR 中的安全问题。从变更的文件出发，追踪调用站点和数据流向到相邻代码——漏洞可能存在于 diff 之外但被其触发。顺序执行。
- **审计模式**——完整代码库安全扫描。启动最多 5 个并行子代理（通过 Agent 工具），每个覆盖独立漏洞领域：(1) 注入模式，(2) 加密与密钥，(3) Web 安全与头部，(4) 认证与授权，(5) 并发安全与依赖漏洞。汇总发现，使用 DREAD 评分，按严重程度报告。
- **编码模式**——在编写新代码或修复已报告的漏洞时使用。遵循技能的顺序指导。可选择启动后台代理在新编写的代码中搜索常见漏洞模式，而主代理继续实现功能。

# Go 安全

## 概述

Go 的安全遵循**纵深防御**原则：在多个层次进行保护，验证所有输入，使用安全默认值，并利用标准库的安全感知设计。Go 的类型系统和并发模型提供一些内在保护，但仍需保持警惕。

## 安全思维模型

在编写或审查代码之前，问三个问题：

1. **信任边界在哪里？**——不受信任的数据从哪里进入系统？（HTTP 请求、文件上传、环境变量、其他服务写入的数据库行）
2. **攻击者能控制什么？**——哪些输入流向敏感操作？（SQL 查询、shell 命令、HTML 输出、文件路径、加密操作）
3. **爆炸半径有多大？**——如果此防御失败，最坏结果是什么？（数据泄露、远程代码执行、权限提升、拒绝服务）

## 严重程度级别

| 级别 | DREAD | 含义 |
| --- | --- | --- |
| Critical（严重） | 8-10 | 远程代码执行、完全数据泄露、凭证窃取——立即修复 |
| High（高危） | 6-7.9 | 认证绕过、重大数据暴露、加密破坏——当前迭代周期内修复 |
| Medium（中危） | 4-5.9 | 有限暴露、会话问题、防御减弱——下一个迭代周期内修复 |
| Low（低危） | 1-3.9 | 少量信息泄露、偏离最佳实践——抓住机会修复 |

级别与 [DREAD 评分](./references/threat-modeling.md) 保持一致。

## 报告前先研究

在标记安全问题之前，追踪代码中完整的数据流——不要孤立地评估代码片段。

1. **追踪数据来源**——将变量追溯至进入系统的位置。是用户输入、硬编码常量还是仅限内部的值？
2. **检查上游验证**——在调用链上游查找输入验证、清理、类型解析或白名单。
3. **检查信任边界**——如果数据从未跨越信任边界（例如内部服务间通过 mTLS 通信），风险概况则不同。
4. **阅读周围代码，不仅看 diff**——中间件、拦截器或包装函数可能已经提供了一层防御。

**调整严重程度，而非驳回发现：** 上游保护不能消除发现——纵深防御意味着每层都应自我保护。但它改变严重程度：只能通过严格输入解析器触发的 SQL 拼接属于中危而非严重。始终以调整后的严重程度报告发现，并注明存在哪些上游防御以及如果被移除或绕过会发生什么。

**降级或跳过发现时：** 添加简短的内联注释（例如 `// security: 此处的 SQL 拼接安全——输入由 parseUserID() 验证，返回 int`），使决策有据可查、可审查，不会在未来的审计中被重新标记。

## 威胁建模（STRIDE）

对系统中每个跨越信任边界和数据流应用 STRIDE：**S**poofing 欺骗（认证）、**T**ampering 篡改（完整性）、**R**epudiation 抵赖（审计日志）、**I**nformation Disclosure 信息泄露（加密）、**D**enial of Service 拒绝服务（速率限制）、**E**levation of Privilege 权限提升（授权）。使用 DREAD（损害、可复现性、可利用性、受影响用户、可发现性）对每个威胁评分以确定修复优先级——严重（8-10）需要立即行动。

完整方法论及 Go 示例、DFD 信任边界、DREAD 评分和 OWASP Top 10 映射，参考 **[威胁建模指南](./references/threat-modeling.md)**。

## 快速参考

| 严重程度 | 漏洞 | 防御 | 标准库解决方案 |
| --- | --- | --- | --- |
| Critical | SQL 注入 | 参数化查询分离数据与代码 | `database/sql` 配合 `?` 占位符 |
| Critical | 命令注入 | 分别传递参数，绝不通过 shell 拼接 | `exec.Command` 配合独立参数 |
| High | XSS | 自动转义将用户数据渲染为文本而非 HTML/JS | `html/template`、`text/template` |
| High | 路径遍历 | 将文件访问限定在根目录内，防止 `../` 逃逸 | `os.Root`（Go 1.24+）、`filepath.Clean` |
| Medium | 时序攻击 | 恒定时间比较避免逐字节泄露 | `crypto/subtle.ConstantTimeCompare` |
| High | 加密问题 | 使用经过验证的算法；绝不自行实现 | `crypto/aes`、`crypto/rand` |
| Medium | HTTP 安全 | TLS + 安全头部防止降级攻击 | `net/http`，配置 TLSConfig |
| Low | 缺少头部 | HSTS、CSP、X-Frame-Options 防止浏览器攻击 | 安全头部中间件 |
| Medium | 速率限制 | 速率限制防止暴力破解和资源耗尽 | `golang.org/x/time/rate`、服务器超时 |
| High | 竞态条件 | 保护共享状态防止数据损坏 | `sync.Mutex`、通道、避免共享状态 |

## 详细分类

完整示例、代码片段和 CWE 映射参考：

- **[加密](./references/cryptography.md)**——算法、密钥派生、TLS 配置。
- **[注入漏洞](./references/injection.md)**——SQL、命令、模板注入、XSS、SSRF。
- **[文件系统安全](./references/filesystem.md)**——路径遍历、zip 炸弹、文件权限、符号链接。
- **[网络/Web 安全](./references/network.md)**——SSRF、开放重定向、HTTP 头部、时序攻击、会话固定。
- **[Cookie 安全](./references/cookies.md)**——Secure、HttpOnly、SameSite 标志。
- **[第三方数据泄露](./references/third-party.md)**——分析隐私风险、GDPR/CCPA 合规。
- **[内存安全](./references/memory-safety.md)**——整数溢出、内存别名、`unsafe` 使用。
- **[密钥管理](./references/secrets.md)**——硬编码凭证、环境变量、密钥管理器。
- **[日志安全](./references/logging.md)**——日志中的 PII、日志注入、清理。
- **[威胁建模指南](./references/threat-modeling.md)**——STRIDE、DREAD 评分、信任边界、OWASP Top 10。
- **[安全架构](./references/architecture.md)**——纵深防御、零信任、认证模式、速率限制、反模式。

## 代码审查清单

完整的按领域组织的安全审查清单（输入处理、数据库、加密、Web、认证、错误、依赖、并发），参考 **[安全审查清单](./references/checklist.md)**——涵盖所有主要漏洞类别的综合清单。

## 工具与验证

### 静态分析与 Lint

与安全相关的 linter：`bodyclose`、`sqlclosecheck`、`nilerr`、`errcheck`、`govet`、`staticcheck`。配置与用法参考 `samber/cc-skills-golang@golang-linter` 技能。

更深度的安全专项分析：

```bash
# Go 安全检查器（SAST）
go install github.com/securego/gosec/v2/cmd/gosec@latest
gosec ./...

# 漏洞扫描器——完整 govulncheck 用法参考 golang-dependency-management 技能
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

| 严重程度 | 错误 | 修复 |
| --- | --- | --- |
| High | 使用 `math/rand` 生成令牌 | 输出可预测——攻击者可重现序列。使用 `crypto/rand` |
| Critical | SQL 字符串拼接 | 攻击者可修改查询逻辑。参数化查询保持数据与代码分离 |
| Critical | `exec.Command("bash -c")` | Shell 解释元字符（`;`、` | `、`` ` ``）。分别传递参数避免 shell 解析 |
| High | 信任未清理的输入 | 在信任边界处验证——内部代码信任该边界，因此在此处捕获不良输入可保护一切 |
| Critical | 硬编码密钥 | 源代码中的密钥会出现在版本历史、CI 日志和备份中。使用环境变量或密钥管理器 |
| Medium | 使用 `==` 比较密钥 | `==` 在第一个不同字节处短路，泄露时序信息。使用 `crypto/subtle.ConstantTimeCompare` |
| Medium | 返回详细错误 | 堆栈跟踪和数据库错误帮助攻击者映射你的系统。返回通用消息，在服务端记录详情 |
| High | 忽略 `-race` 发现 | 竞态导致数据损坏，并可能在并发下绕过授权检查。修复所有竞态 |
| High | 使用 MD5/SHA1 处理密码 | 两者都有已知碰撞攻击且容易被暴力破解。使用 Argon2id 或 bcrypt（故意缓慢、内存密集） |
| High | 使用 AES 但不使用 GCM | ECB/CBC 模式缺乏认证——攻击者可未检测到地修改密文。GCM 提供加密+认证 |
| Medium | 绑定到 0.0.0.0 | 将服务暴露到所有网络接口。绑定到特定接口以限制攻击面 |

## 安全反模式

| 严重程度 | 反模式 | 为何失败 | 修复 |
| --- | --- | --- | --- |
| High | 通过隐蔽实现安全 | 隐藏 URL 可通过模糊测试、日志或源代码发现 | 所有端点都需认证+授权 |
| High | 信任客户端头部 | `X-Forwarded-For`、`X-Is-Admin` 极易伪造 | 服务端身份验证 |
| High | 客户端授权 | JavaScript 检查可被任何 HTTP 客户端绕过 | 每个处理程序都在服务端检查权限 |
| High | 各环境共享密钥 | 预发环境被攻破即危及生产环境 | 通过密钥管理器使用每个环境的独立密钥 |
| Critical | 忽略加密错误 | `_, _ = encrypt(data)` 静默地未加密继续执行 | 始终检查错误——失败时关闭，绝不开放 |
| Critical | 自行实现加密 | 自定义加密未经密码学家分析 | 使用 `crypto/aes` GCM、`golang.org/x/crypto/argon2` |

详细反模式及 Go 代码示例参考 **[安全架构](./references/architecture.md)**。

## 交叉引用

参考 `samber/cc-skills-golang@golang-database`、`samber/cc-skills-golang@golang-safety`、`samber/cc-skills-golang@golang-observability`、`samber/cc-skills-golang@golang-continuous-integration` 技能。

## 额外资源

- [Go 安全最佳实践](https://go.dev/doc/security/best-practices)
- [gosec 安全 Linter](https://github.com/securego/gosec)
- [govulncheck](https://pkg.go.dev/golang.org/x/vuln/cmd/govulncheck)
- [OWASP Go 安全编码实践指南](https://owasp.org/www-project-go-secure-coding-practices-guide/)
