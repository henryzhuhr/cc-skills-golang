# 安全审查清单

严重程度：Critical（严重）、High（高危）、Medium（中危）、Low（低危）

## 输入处理

- [ ] **High** 所有用户输入在系统边界处验证——内部代码信任该边界
- [ ] **High** 输入使用白名单而非黑名单——黑名单总有遗漏
- [ ] **High** 输出时清理（HTML、SQL、shell）——依赖上下文的转义
- [ ] **Medium** 强制执行长度限制——防止缓冲区滥用和 DoS

## 数据库

- [ ] **Critical** SQL 查询使用参数化占位符——保持数据与代码分离
- [ ] **Critical** ORM/库防止 SQL 注入
- [ ] **Critical** 不使用用户输入直接构造 SQL

## 代码执行

- [ ] **Critical** 不使用带 shell 参数的 `exec.Command()`——元字符允许注入
- [ ] **Critical** 不对不受信任的输入使用 eval 或反射——任意代码执行风险
- [ ] **Critical** 不反序列化不受信任的数据——可能触发任意构造函数

## 加密

- [ ] **High** 使用 `crypto/rand` 进行安全关键的随机性——`math/rand` 可预测
- [ ] **High** 使用经过验证的算法（AES-GCM、Argon2id、bcrypt）——自定义加密未经分析
- [ ] **Critical** 正确的密钥管理——硬编码密钥通过 VCS、日志和备份泄露
- [ ] **Medium** 使用 HMAC 进行消息认证——防止篡改

## Web 安全

- [ ] **High** 正确配置 TLS 1.2+——旧版本有已知攻击
- [ ] **Medium** 设置安全头部（HSTS、CSP、X-Frame-Options）——防止框架嵌入、嗅探、降级
- [ ] **Medium** 对状态变更请求进行 CSRF 保护——防止跨站操作伪造
- [ ] **Medium** 验证开放重定向——攻击者使用你的域名重定向到钓鱼网站
- [ ] **High** 通过 `html/template` 自动转义防止 XSS

## 认证/授权

- [ ] **High** 密码使用 Argon2id（首选）或 bcrypt 哈希——故意缓慢以抵抗暴力破解
- [ ] **High** 会话使用 `crypto/rand` 生成的安全令牌
- [ ] **High** 每个特权操作都检查授权——不仅登录时检查
- [ ] **High** JWT 令牌验证（算法、声明、有效期）——未签名的 JWT 绕过认证
- [ ] **High** 过期/无效会话在服务端失效

## 错误处理

- [ ] **Medium** 向用户显示通用错误消息——详细错误帮助攻击者映射你的系统
- [ ] **Medium** 详细错误仅记录在服务端
- [ ] **Medium** 不向客户端泄露堆栈跟踪
- [ ] **Medium** 不暴露数据库错误——揭示 schema 和查询结构

## 依赖安全

- [ ] **High** `govulncheck` 通过——捕获依赖树中的已知 CVE
- [ ] **High** 定期更新依赖——未修补的依赖是第一攻击向量
- [ ] **Medium** 审查第三方库的安全状况

## HTTP 安全头部

- [ ] **Medium** 设置 `Content-Security-Policy`——限制资源来源防止 XSS
- [ ] **Medium** `X-Frame-Options: DENY`——防止通过 iframe 嵌入进行点击劫持
- [ ] **Medium** `X-Content-Type-Options: nosniff`——防止 MIME 类型嗅探攻击
- [ ] **Medium** `Strict-Transport-Security` 配合 `includeSubDomains`——强制 HTTPS，防止降级
- [ ] **Low** 设置 `Referrer-Policy`——控制 Referrer 头部向外部站点的泄露
- [ ] **Low** 设置 `Permissions-Policy`——限制浏览器功能（摄像头、麦克风、定位）

## 速率限制与 DoS 防护

- [ ] **Medium** HTTP 服务器配置 `ReadTimeout`、`WriteTimeout`、`IdleTimeout`——防止 Slowloris
- [ ] **Medium** 使用 `http.MaxBytesReader` 限制请求体大小——防止内存耗尽
- [ ] **Medium** 认证端点设置速率限制——防止暴力破解和凭证填充
- [ ] **Medium** 对昂贵操作（搜索、导出、文件上传）设置速率限制

## 并发

- [ ] **High** `-race` 检测器通过——竞态导致数据损坏，可能绕过认证检查
- [ ] **High** 共享状态正确同步
- [ ] **High** 全局变量无数据竞态
