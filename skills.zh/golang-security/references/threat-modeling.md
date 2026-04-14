# 威胁建模指南

识别和优先处理 Go 应用中安全威胁的系统化方法论。

## STRIDE 方法论

对系统数据流图中的每个元素应用 STRIDE。每种元素类型都易受特定威胁类别的影响：

### 每个元素的 STRIDE 矩阵

| DFD 元素 | S | T | R | I | D | E |
| ------------------------------------- | --- | --- | --- | --- | --- | --- |
| 外部实体（用户、API 客户端） | X | | X | | | |
| 进程（HTTP 处理程序、gRPC 服务） | X | X | X | X | X | X |
| 数据存储（数据库、缓存、文件） | | X | X | X | X | |
| 数据流（HTTP、gRPC、消息队列） | | X | | X | X | |

### Go 特定的 STRIDE 分析

**Spoofing 欺骗**——攻击者能否冒充用户或服务？

```go
// 检查：每个端点是否都在认证之后？
// 检查：JWT 令牌是否已验证（算法、签发者、有效期）？
// 检查：服务间调用是否配置了 mTLS？
r.Use(authMiddleware) // 每个路由组都必须有认证
```

**Tampering 篡改**——数据能否在传输中或静态时被修改？

```go
// 检查：所有外部输入是否都已验证？
// 检查：Webhook/回调验证是否使用了 HMAC？
mac := hmac.New(sha256.New, key)
mac.Write(payload)
expected := mac.Sum(nil)
if !hmac.Equal(signature, expected) {
    return errors.New("tampered payload")
}
```

**Repudiation 抵赖**——用户能否否认执行过某操作？

```go
// 检查：所有与安全相关的操作是否都使用结构化数据记录日志？
logger.Info("action_performed",
    "user_id", userID,
    "action", "delete_account",
    "ip", r.RemoteAddr,
    "timestamp", time.Now().UTC(),
)
```

**Information Disclosure 信息泄露**——敏感数据是否会泄露？

```go
// 检查：错误消息对客户端是否通用？
// 检查：日志是否不含 PII？
// 检查：是否配置了 TLS（无 InsecureSkipVerify）？
// 检查：生产环境中调试端点（pprof）是否已禁用？
```

**Denial of Service 拒绝服务**——服务是否会被压垮？

```go
// 检查：HTTP 服务器是否设置了超时？
// 检查：请求体大小是否有限制？
// 检查：是否有速率限制？
server := &http.Server{
    ReadTimeout:    5 * time.Second,
    WriteTimeout:   10 * time.Second,
    MaxHeaderBytes: 1 << 20, // 1MB
}
```

**Elevation of Privilege 权限提升**——用户能否获得未授权访问？

```go
// 检查：每个请求是否都在服务端检查了授权？
// 检查：对象引用是否已验证（无 IDOR）？
// 检查：管理路由是否得到适当保护？
if !user.HasPermission("admin:write") {
    http.Error(w, "Forbidden", http.StatusForbidden)
    return
}
```

---

## DREAD 风险评分

对每个已识别威胁进行评分以确定修复优先级：

| 因素 | 1-3（低） | 4-6（中） | 7-10（高） |
| --- | --- | --- | --- |
| **D**amage 损害 | 少量信息泄露 | 部分数据泄露 | 完全系统妥协、数据破坏 |
| **R**eproducibility 可复现性 | 依赖时序，难以复现 | 需要一定努力可复现 | 始终可复现，存在自动化工具 |
| **E**xploitability 可利用性 | 需要自定义利用、高级技能 | 有基本工具可用 | 无需技能，存在公开利用工具 |
| **A**ffected users 受影响用户 | 单个用户 | 用户子集 | 所有用户 |
| **D**iscoverability 可发现性 | 需要内部知识 | 通过扫描发现 | 公开记录、显而易见 |

**得分** = (D + R + E + A + D) / 5。风险级别：**8-10 严重**、**6-7.9 高危**、**4-5.9 中危**、**1-3.9 低危**。

### 示例：登录处理程序中的 SQL 注入

| 因素 | 得分 | 理由 |
| --------------- | ----- | ------------------------------------------ |
| Damage 损害 | 9 | 完整数据库访问、凭证窃取 |
| Reproducibility 可复现性 | 9 | 一致可复现，存在自动化工具（sqlmap） |
| Exploitability 可利用性 | 8 | 有详尽文档的攻击，工具易用 |
| Affected Users 受影响用户 | 10 | 所有拥有账户的用户 |
| Discoverability 可发现性 | 7 | 自动扫描器轻松检测 |

**DREAD 得分：8.6——严重。需要立即修复。**

---

## 信任边界分析

映射不受信任的数据进入 Go 应用的位置：

```
                        ┌─────────────────────────────────────┐
                        │           信任边界                   │
                        │                                      │
Internet ──→ [LB/WAF] ──→ [Go HTTP 服务器]                    │
                        │        │                             │
                        │   [中间件]                            │
                        │   - 认证（JWT/session）               │
                        │   - 速率限制                          │
                        │   - 输入验证                          │
                        │   - 安全头部                          │
                        │        │                             │
                        │   [服务层] ──→ [缓存]                │
                        │        │                             │
                        │   [数据库]（参数化查询）              │
                        │                                      │
                        └──────────┬──────────────────────────┘
                                   │
                          外部 API（mTLS）
```

每条跨越信任边界的箭头都需要：

1. **认证**——谁在发出这个请求？
2. **输入验证**——数据是否格式正确且在范围内？
3. **授权**——此调用者是否被允许对此资源执行此操作？

---

## Go 的 OWASP Top 10 映射

| 排名 | 漏洞 | STRIDE | Go 防御 |
| --- | --- | --- | --- |
| A01 | 访问控制破坏 | E | 服务端授权中间件、RBAC、IDOR 检查 |
| A02 | 加密失败 | I | `crypto/aes` GCM、`crypto/rand`、TLS 1.2+ |
| A03 | 注入 | T, E | `database/sql` 占位符、`exec.Command` 独立参数、`html/template` |
| A04 | 不安全设计 | All | 使用 STRIDE 进行威胁建模、纵深防御 |
| A05 | 安全配置错误 | I, E | 服务器超时、TLS 配置、无 `InsecureSkipVerify`、无暴露的 pprof |
| A06 | 易受攻击的组件 | All | `govulncheck`、Dependabot/Renovate、`go.sum` 验证 |
| A07 | 认证失败 | S, E | Argon2id/bcrypt、JWT 验证（算法固定）、MFA |
| A08 | 软件/数据完整性 | T | 模块校验和（`go.sum`）、签名发布、CI 验证 |
| A09 | 日志记录失败 | R | 结构化日志（`log/slog`）、审计轨迹、无 PII |
| A10 | SSRF | I, T | URL 白名单、阻止内部 IP 和元数据端点 |

---

## 执行威胁建模

1. **范围**——识别系统边界、要保护的资产和威胁参与者
2. **绘图**——绘制包含信任边界的数据流图（外部实体、进程、数据存储、数据流）
3. **STRIDE**——使用上述矩阵对每个 DFD 元素应用 STRIDE
4. **评分**——使用 DREAD 对每个威胁评级
5. **优先级**——优先修复严重/高危；用明确理由记录接受的风险
6. **验证**——运行 `gosec ./...`、`govulncheck ./...`、`go test -race ./...` 验证缓解措施
7. **迭代**——系统变更时更新模型（新端点、新数据流、新集成）

---

## 漏洞严重程度矩阵

在没有 DREAD 数据时使用——交叉引用影响与可利用性：

| 影响 \ 可利用性 | 容易 | 中等 | 困难 |
| ----------------------- | -------- | -------- | --------- |
| 严重 | Critical | Critical | High |
| 高 | Critical | High | Medium |
| 中 | High | Medium | Low |
| 低 | Medium | Low | Low |
