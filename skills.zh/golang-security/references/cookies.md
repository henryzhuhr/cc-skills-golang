# Cookie 安全规则

Cookie 安全对于防止会话劫持和 XSS 利用至关重要。

**规则：**

1. Cookie 必须为会话和认证 Cookie 设置 `HttpOnly`。
2. Cookie 在生产环境（仅 HTTPS）中必须设置 `Secure`。
3. `SameSite` 应为 `Lax` 或 `Strict`——仅在需要跨站访问时使用 `None`。

---

## 缺少 HttpOnly 标志 — Medium

没有 HttpOnly 标志，Cookie 可通过 JavaScript 访问。

**错误：**

```go
cookie := &http.Cookie{
    Name:  "session",
    Value: sessionID,
    // DON'T: Missing HttpOnly, Secure flags
}
```

**正确：**

```go
cookie := &http.Cookie{
    Name:     "session",
    Value:    sessionID,
    HttpOnly: true,   // Prevents JavaScript access
    Secure:   true,   // Only sends over HTTPS
    SameSite: http.SameSiteStrictMode,
    Path:     "/",
    MaxAge:   3600,
}
```

---

## 不安全的 Cookie 配置（缺少 Secure 标志） — Medium

没有 Secure 标志，Cookie 会通过未加密的 HTTP 发送。

**错误：**

```go
http.SetCookie(w, &http.Cookie{
    Name:  "auth_token",
    Value: token,
    // Missing Secure, HttpOnly flags
})
```

**正确：**

```go
http.SetCookie(w, &http.Cookie{
    Name:     "auth_token",
    Value:    token,
    Secure:   true,   // HTTPS only
    HttpOnly: true,   // No JavaScript access
    SameSite: http.SameSiteLaxMode,
    Path:     "/",
    MaxAge:   86400,
    Domain:   "",  // Default: send to exact host only
})
```

---

## SameSite Cookie保护 — Medium

SameSite 属性防止 CSRF 攻击。

**错误：**

```go
cookie := &http.Cookie{
    Name:     "session",
    Value:    token,
    Secure:   true,
    HttpOnly: true,
    // DON'T: Missing SameSite
}
```

**正确：**

```go
// Strict for high-security operations
authCookie := &http.Cookie{
    Name:     "auth",
    Value:    token,
    Secure:   true,
    HttpOnly: true,
    SameSite: http.SameSiteStrictMode,
}

// Lax for most applications
sessionCookie := &http.Cookie{
    Name:     "session",
    Value:    token,
    Secure:   true,
    HttpOnly: true,
    SameSite: http.SameSiteLaxMode,
}

// None for cross-site cookies (requires Secure: true)
crossSiteCookie := &http.Cookie{
    Name:     "analytics",
    Value:    trackingID,
    Secure:   true,
    HttpOnly: true,
    SameSite: http.SameSiteNoneMode,
}
```

---

## Cookie 前缀示例 — Low

现代 Cookie 前缀在浏览器中强制执行 Cookie 行为。

```go
// __Secure- prefix: Requires Secure flag
secureCookie := &http.Cookie{
    Name:     "__Secure-Session",
    Value:    token,
    Secure:   true,   // Required for __Secure-
    HttpOnly: true,
}

// __Host- prefix: Requires Secure, no Domain, origin-bound path
hostCookie := &http.Cookie{
    Name:     "__Host-CSRF",
    Value:    csrfToken,
    Secure:   true,    // Required
    HttpOnly: true,
    Domain:   "",      // Must be empty
    Path:     "/",     // Required
}
```

---

## Gorilla Sessions Cookie 安全 — High

**错误：**

```go
import "github.com/gorilla/sessions"
store := sessions.NewCookieStore([]byte("secret-key")) // DON'T: Hardcoded key
```

**正确：**

```go
import "github.com/gorilla/sessions"

store := sessions.NewCookieStore(
    []byte(os.Getenv("SESSION_AUTH_KEY")),   // Use env var
    []byte(os.Getenv("SESSION_ENC_KEY")),   // Separate encryption key
)

store.Options = &sessions.Options{
    Path:     "/",
    MaxAge:   86400 * 30,
    HttpOnly: true,
    Secure:   true,
    SameSite: http.SameSiteStrictMode,
}
```

---

## Cookie 最佳实践清单

- [ ] 为所有认证 Cookie 设置 `HttpOnly: true`
- [ ] 为 HTTPS 上的所有 Cookie 设置 `Secure: true`
- [ ] 设置适当的 `SameSite` 值（Strict/Lax/None）
- [ ] 使用较短的 `MaxAge` 过期时间
- [ ] 除非必要，避免设置 Cookie 的 `Domain`
- [ ] 在每个请求上验证 Cookie 值
- [ ] 使用加密签名的 Cookie
- [ ] 定期轮换 Cookie 密钥
- [ ] 注销时清除 Cookie
- [ ] 使用双重提交 Cookie 模式进行 CSRF 保护

---

## CWE 参考

- **CWE-1004**：敏感 Cookie 缺少 'HttpOnly' 标志
- **CWE-614**：HTTPS 会话中的敏感 Cookie 缺少 'Secure' 属性
- **CWE-352**：跨站请求伪造（CSRF）
- **CWE-285**：不当授权
- **CWE-565**：依赖未验证的 Cookie
