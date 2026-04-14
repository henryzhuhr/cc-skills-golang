# 安全架构模式

Go 服务的纵深防御、零信任和认证模式。

## 纵深防御层次

多层安全控制确保某一层失效不会危及整个系统：

```
层 1: 边界——速率限制、DDoS 缓解、WAF
层 2: 网络——TLS/mTLS、网络分段
层 3: 应用——输入验证、认证、授权、安全编码
层 4: 数据——静态/传输加密、访问控制、备份
```

### 按层的 Go 实现

**第 1 层——速率限制中间件：**

```go
import "golang.org/x/time/rate"

// 全局速率限制器
func RateLimitMiddleware(rps float64, burst int) func(http.Handler) http.Handler {
    limiter := rate.NewLimiter(rate.Limit(rps), burst)
    return func(next http.Handler) http.Handler {
        return http.HandlerFunc(func(w http.ResponseWriter, r *http.Request) {
            if !limiter.Allow() {
                http.Error(w, "Too Many Requests", http.StatusTooManyRequests)
                return
            }
            next.ServeHTTP(w, r)
        })
    }
}
```

**每客户端速率限制** 防止单一滥用者耗尽全局限制：

```go
type ClientRateLimiter struct {
    mu      sync.Mutex
    clients map[string]*rate.Limiter
    rps     rate.Limit
    burst   int
}

func (crl *ClientRateLimiter) GetLimiter(clientIP string) *rate.Limiter {
    crl.mu.Lock()
    defer crl.mu.Unlock()
    if limiter, exists := crl.clients[clientIP]; exists {
        return limiter
    }
    limiter := rate.NewLimiter(crl.rps, crl.burst)
    crl.clients[clientIP] = limiter
    return limiter
}
```

**第 2 层——服务间 mTLS：**

```go
func mTLSConfig(caCertFile, clientCertFile, clientKeyFile string) (*tls.Config, error) {
    caCertPool := x509.NewCertPool()
    caCert, err := os.ReadFile(caCertFile)
    if err != nil { return nil, err }
    caCertPool.AppendCertsFromPEM(caCert)

    cert, err := tls.LoadX509KeyPair(clientCertFile, clientKeyFile)
    if err != nil { return nil, err }

    return &tls.Config{
        Certificates: []tls.Certificate{cert},
        RootCAs:      caCertPool,
        MinVersion:   tls.VersionTLS12,
    }, nil
}
```

**第 3 层——请求体大小限制：**

```go
func MaxBodySize(maxBytes int64) func(http.Handler) http.Handler {
    return func(next http.Handler) http.Handler {
        return http.HandlerFunc(func(w http.ResponseWriter, r *http.Request) {
            r.Body = http.MaxBytesReader(w, r.Body, maxBytes)
            next.ServeHTTP(w, r)
        })
    }
}
```

**第 4 层——静态加密（AES-GCM）：**

使用 `crypto/aes` 配合 GCM 模式进行认证加密。完整 `EncryptAESGCM`/`DecryptAESGCM` 实现、算法选择指南和密钥轮换的信封加密，参考 [加密安全](./cryptography.md)。

---

## 零信任原则

| 原则 | 实现 |
| --- | --- |
| 显式验证 | 认证和授权每个请求——不因网络位置而隐式信任 |
| 最小权限 | 授予最小权限；使用短生命周期令牌（15 分钟访问，7 天刷新） |
| 假设已泄露 | 服务分段、加密所有通信、记录所有访问以检测异常 |

```go
// 零信任中间件：每次请求都验证身份+权限
func ZeroTrustMiddleware(next http.Handler) http.Handler {
    return http.HandlerFunc(func(w http.ResponseWriter, r *http.Request) {
        // 1. 验证令牌
        claims, err := validateJWT(r.Header.Get("Authorization"))
        if err != nil {
            http.Error(w, "Unauthorized", http.StatusUnauthorized)
            return
        }
        // 2. 验证此特定资源的权限
        if !hasPermission(claims.Subject, r.Method, r.URL.Path) {
            http.Error(w, "Forbidden", http.StatusForbidden)
            return
        }
        // 3. 审计日志
        logger.Info("access_granted",
            "user", claims.Subject,
            "method", r.Method,
            "path", r.URL.Path,
            "ip", r.RemoteAddr,
        )
        ctx := context.WithValue(r.Context(), userClaimsKey, claims)
        next.ServeHTTP(w, r.WithContext(ctx))
    })
}
```

---

## 认证模式选择

| 用例 | 推荐模式 | Go 实现 |
| --- | --- | --- |
| Web 应用 | OAuth 2.0 + PKCE 配合 OIDC | `golang.org/x/oauth2` |
| API 认证 | 短有效期 JWT + 刷新令牌 | `github.com/golang-jwt/jwt/v5` |
| 服务间 | 配合证书轮换的 mTLS | `crypto/tls` 配合 `tls.LoadX509KeyPair` |
| CLI/自动化 | 配合 IP 白名单的 API 密钥 | 配合 `net.ParseIP` 的自定义中间件 |
| 高安全 | FIDO2/WebAuthn 硬件密钥 | `github.com/go-webauthn/webauthn` |

### JWT 验证——完整示例

JWT 验证必须固定签名算法以防止算法混淆攻击（攻击者将 RS256 切换为 HS256 并用公钥签名）：

```go
import "github.com/golang-jwt/jwt/v5"

func validateJWT(authHeader string) (*jwt.RegisteredClaims, error) {
    tokenString := strings.TrimPrefix(authHeader, "Bearer ")
    token, err := jwt.ParseWithClaims(tokenString, &jwt.RegisteredClaims{},
        func(token *jwt.Token) (interface{}, error) {
            // 固定签名算法——防止算法混淆
            if _, ok := token.Method.(*jwt.SigningMethodRSA); !ok {
                return nil, fmt.Errorf("unexpected signing method: %v", token.Header["alg"])
            }
            return publicKey, nil
        },
        jwt.WithIssuer("your-issuer"),
        jwt.WithAudience("your-audience"),
        jwt.WithExpirationRequired(),
    )
    if err != nil { return nil, err }
    claims, ok := token.Claims.(*jwt.RegisteredClaims)
    if !ok { return nil, errors.New("invalid claims") }
    return claims, nil
}
```

### 密码哈希——Argon2id

Argon2id 是推荐的密码哈希算法（内存密集，抵御 GPU 攻击）。算法对比（bcrypt、scrypt、PBKDF2）参考 [加密安全](./cryptography.md)。

```go
import "golang.org/x/crypto/argon2"

type PasswordConfig struct {
    Time    uint32 // 迭代次数
    Memory  uint32 // KB
    Threads uint8
    KeyLen  uint32
    SaltLen uint32
}

// OWASP 推荐参数
var DefaultConfig = PasswordConfig{
    Time: 3, Memory: 64 * 1024, Threads: 4, KeyLen: 32, SaltLen: 16,
}

func HashPassword(password string, cfg PasswordConfig) (string, error) {
    salt := make([]byte, cfg.SaltLen)
    if _, err := rand.Read(salt); err != nil { return "", err }
    hash := argon2.IDKey([]byte(password), salt, cfg.Time, cfg.Memory, cfg.Threads, cfg.KeyLen)
    // 编码盐+哈希用于存储
    return fmt.Sprintf("$argon2id$v=%d$m=%d,t=%d,p=%d$%s$%s",
        argon2.Version, cfg.Memory, cfg.Time, cfg.Threads,
        base64.RawStdEncoding.EncodeToString(salt),
        base64.RawStdEncoding.EncodeToString(hash),
    ), nil
}
```

---

## HTTP 安全头部

通过中间件在每个响应上设置：

```go
func SecurityHeadersMiddleware(next http.Handler) http.Handler {
    return http.HandlerFunc(func(w http.ResponseWriter, r *http.Request) {
        w.Header().Set("Content-Security-Policy", "default-src 'self'; script-src 'self'")
        w.Header().Set("X-Frame-Options", "DENY")
        w.Header().Set("X-Content-Type-Options", "nosniff")
        w.Header().Set("Strict-Transport-Security", "max-age=31536000; includeSubDomains")
        w.Header().Set("Referrer-Policy", "strict-origin-when-cross-origin")
        w.Header().Set("Permissions-Policy", "geolocation=(), microphone=(), camera=()")
        next.ServeHTTP(w, r)
    })
}
```

| 头部 | 用途 | 推荐值 |
| --- | --- | --- |
| Content-Security-Policy | 通过限制资源来源防止 XSS | `default-src 'self'; script-src 'self'` |
| X-Frame-Options | 防止通过框架进行点击劫持 | `DENY` |
| X-Content-Type-Options | 防止 MIME 类型嗅探 | `nosniff` |
| Strict-Transport-Security | 强制 HTTPS，防止协议降级 | `max-age=31536000; includeSubDomains` |
| Referrer-Policy | 控制 Referrer 头部泄露 | `strict-origin-when-cross-origin` |
| Permissions-Policy | 限制浏览器功能（摄像头、麦克风、定位） | `geolocation=(), microphone=(), camera=()` |

---

## 安全反模式

| 反模式 | 为何失败 | Go 修复 |
| --- | --- | --- |
| 通过隐蔽实现安全 | 隐藏的管理 URL 可通过模糊测试、日志或源代码发现 | 所有端点都需认证+授权 |
| 信任客户端头部 | `X-Forwarded-For`、`X-Is-Admin`——客户端可伪造任何头部 | 服务端身份验证；仅信任已知负载均衡器的代理头部 |
| 客户端授权 | JavaScript 检查可被任何 HTTP 客户端轻易绕过 | 每个受保护处理程序都进行服务端 `if !user.HasRole("admin")` 检查 |
| 各环境共享密钥 | 预发环境被攻破→生产环境沦陷 | 通过密钥管理器使用每个环境的独立密钥 |
| 捕获并忽略加密错误 | `_, _ = encrypt(data)` 静默地以未加密数据继续 | 始终检查错误返回——失败时关闭，绝不开放 |
| 自行实现加密 | 自定义加密未经密码学家分析 | 使用 `crypto/aes` GCM、`golang.org/x/crypto/argon2` |
| 冗长的错误响应 | 堆栈跟踪和数据库错误向攻击者暴露内部信息 | 向客户端返回通用错误（`http.Error(w, "Internal error", 500)`），在服务端记录详细日志 |

```go
// 反模式：信任客户端提供的身份
func badHandler(w http.ResponseWriter, r *http.Request) {
    if r.Header.Get("X-Is-Admin") == "true" { // 攻击者设置此头部
        adminPanel(w, r)
    }
}

// 正确：服务端身份验证
func goodHandler(w http.ResponseWriter, r *http.Request) {
    claims := r.Context().Value(userClaimsKey).(*jwt.RegisteredClaims)
    if !hasRole(claims.Subject, "admin") {
        http.Error(w, "Forbidden", http.StatusForbidden)
        return
    }
    adminPanel(w, r)
}
```
