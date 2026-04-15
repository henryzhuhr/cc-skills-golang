# 威胁建模指南

用于识别和优先处理 Go 应用程序中安全威胁的系统化方法。

## STRIDE 方法论

将 STRIDE 应用于系统数据流图中的每个元素。每种元素类型都易受特定威胁类别的影响：

### 每个元素的 STRIDE 矩阵

| DFD 元素 | S | T | R | I | D | E |
| ------------------------------------- | --- | --- | --- | --- | --- | --- |
| 外部实体（用户、API 客户端） | X | | X | | | |
| 进程（HTTP 处理器、gRPC 服务） | X | X | X | X | X | X |
| 数据存储（数据库、缓存、文件） | | X | X | X | X | |
| 数据流（HTTP、gRPC、消息队列） | | X | | X | X | |

### Go 特定的 STRIDE 分析

**欺骗（Spoofing）** — 攻击者能否冒充用户或服务？

```go
// 检查：每个端点是否都有认证保护？
// 检查：JWT 令牌是否已验证（算法、签发者、过期时间）？
// 检查：服务间调用是否配置了 mTLS？
r.Use(authMiddleware) // 每个路由组都必须有认证
```

**篡改（Tampering）** — 数据在传输或静态时是否可能被修改？

```go
// 检查：所有外部输入是否已验证？
// 检查：Webhook/回调验证是否使用了 HMAC？
mac := hmac.New(sha256.New, key)
mac.Write(payload)
expected := mac.Sum(nil)
if !hmac.Equal(signature, expected) {
    return errors.New("tampered payload")
}
```

**抵赖（Repudiation）** — 用户能否否认执行了某个操作？

```go
// 检查：所有与安全相关的操作是否都使用结构化数据记录日志？
logger.Info("action_performed",
    "user_id", userID,
    "action", "delete_account",
    "ip", r.RemoteAddr,
    "timestamp", time.Now().UTC(),
)
```

**信息泄露（Information Disclosure）** — 敏感数据是否可能泄露？

```go
// 检查：返回给客户端的错误消息是否足够通用？
// 检查：日志中是否不含 PII？
// 检查：是否配置了 TLS（无 InsecureSkipVerify）？
// 检查：生产环境中是否禁用了调试端点（pprof）？
```

**拒绝服务（Denial of Service）** — 服务是否可能被淹没？

```go
// 检查：HTTP 服务器是否设置了超时？
// 检查：是否限制了请求体大小？
// 检查：是否部署了速率限制？
server := &http.Server{
    ReadTimeout:    5 * time.Second,
    WriteTimeout:   10 * time.Second,
    MaxHeaderBytes: 1 << 20, // 1MB
}
```

**权限提升（Elevation of Privilege）** — 用户能否获得未经授权的访问？

```go
// 检查：每个请求是否都在服务器端检查了授权？
// 检查：对象引用是否已验证（无 IDOR）？
// 检查：管理员路由是否得到妥善保护？
if !user.HasPermission("admin:write") {
    http.Error(w, "Forbidden", http.StatusForbidden)
    return
}
```

---

## DREAD 风险评分

对每个已识别的威胁进行评分以确定修复优先级：

| 因素 | 1-3（低） | 4-6（中） | 7-10（高） |
| --- | --- | --- | --- |
| **D**amage（破坏性） | 轻微信息泄露 | 部分数据泄露 | 完全系统入侵、数据破坏 |
| **R**eproducibility（可复现性） | 依赖时序，难以复现 | 需要一定努力可复现 | 始终可复现，存在自动化工具 |
| **E**xploitability（可利用性） | 需要自定义攻击、高级技能 | 有基本可用工具 | 无需技能，存在公开利用工具 |
| **A**ffected users（受影响用户） | 单个用户 | 部分用户 | 所有用户 |
| **D**iscoverability（可发现性） | 需要内部知识 | 通过扫描发现 | 公开文档记录，显而易见 |

**评分** = (D + R + E + A + D) / 5。风险等级：**8-10 严重**，**6-7.9 高**，**4-5.9 中**，**1-3.9 低**。

### 示例：登录处理器中的 SQL 注入

| 因素 | 评分 | 理由 |
| --------------- | ----- | ------------------------------------------ |
| 破坏性 | 9 | 完全数据库访问、凭据窃取 |
| 可复现性 | 9 | 一致可复现，存在自动化工具（sqlmap） |
| 可利用性 | 8 | 攻击方法有据可查，工具简单易用 |
| 受影响用户 | 10 | 所有拥有账户的用户 |
| 可发现性 | 7 | 自动扫描器可轻松检测 |

**DREAD 评分：8.6 — 严重。需要立即修复。**

---

## 信任边界分析

映射不受信任数据进入 Go 应用程序的位置：

```
                        ┌─────────────────────────────────────┐
                        │           信任边界                    │
                        │                                      │
Internet ──→ [LB/WAF] ──→ [Go HTTP Server]                   │
                        │        │                             │
                        │   [Middleware]                        │
                        │   - 认证 (JWT/session)               │
                        │   - 速率限制                          │
                        │   - 输入验证                          │
                        │   - 安全头                           │
                        │        │                             │
                        │   [Service Layer] ──→ [Cache]        │
                        │        │                             │
                        │   [Database] (参数化查询)             │
                        │                                      │
                        └──────────┬──────────────────────────┘
                                   │
                          外部 API (mTLS)
```

每条跨越信任边界的箭头都需要：

1. **认证** — 谁在发出这个请求？
2. **输入验证** — 数据是否格式正确且在边界内？
3. **授权** — 此调用者是否被允许对此资源执行此操作？

---

## Go 的 OWASP Top 10 映射

| 排名 | 漏洞 | STRIDE | Go 防御 |
| --- | --- | --- | --- |
| A01 | 访问控制失效 | E | 服务器端授权中间件、RBAC、IDOR 检查 |
| A02 | 加密失败 | I | `crypto/aes` GCM、`crypto/rand`、TLS 1.2+ |
| A03 | 注入 | T, E | `database/sql` 占位符、`exec.Command` 分离参数、`html/template` |
| A04 | 不安全设计 | All | 使用 STRIDE 进行威胁建模、纵深防御 |
| A05 | 安全配置错误 | I, E | 服务器超时、TLS 配置、无 `InsecureSkipVerify`、不暴露 pprof |
| A06 | 易受攻击的组件 | All | `govulncheck`、Dependabot/Renovate、`go.sum` 验证 |
| A07 | 身份验证失败 | S, E | Argon2id/bcrypt、JWT 验证（算法锁定）、MFA |
| A08 | 软件/数据完整性 | T | 模块校验和（`go.sum`）、签名发布、CI 验证 |
| A09 | 日志记录失败 | R | 结构化日志（`log/slog`）、审计追踪、无 PII |
| A10 | SSRF | I, T | URL 白名单、阻止内部 IP 和元数据端点 |

---

## 进行威胁建模

1. **范围** — 确定系统边界、要保护的资产和威胁参与者
2. **图表** — 绘制包含信任边界的数据流图（外部实体、进程、数据存储、数据流）
3. **STRIDE** — 使用上述矩阵将 STRIDE 应用于每个 DFD 元素
4. **评分** — 使用 DREAD 对每个威胁进行评级
5. **优先级** — 首先修复严重/高风险项；用明确的理由记录已接受的风险
6. **验证** — 运行 `gosec ./...`、`govulncheck ./...`、`go test -race ./...` 以验证缓解措施
7. **迭代** — 当系统发生变化时更新模型（新端点、新数据流、新集成）

---

## 漏洞严重性矩阵

在没有 DREAD 数据时使用——交叉引用影响和可利用性：

| 影响 \ 可利用性 | 容易 | 中等 | 困难 |
| ----------------------- | -------- | -------- | --------- |
| 严重 | 严重 | 严重 | 高 |
| 高 | 严重 | 高 | 中 |
| 中 | 高 | 中 | 低 |
| 低 | 中 | 低 | 低 |
