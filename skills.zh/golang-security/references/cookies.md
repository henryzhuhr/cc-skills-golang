# Cookie 安全规则

Cookie 安全对防止会话劫持和 XSS 利用至关重要。

**规则：**

1. Cookie 必须为会话和认证 Cookie 设置 `HttpOnly`。
2. Cookie 在生产环境中必须设置 `Secure`（仅 HTTPS）。
3. `SameSite` 应为 `Lax` 或 `Strict`——仅在需要跨站访问时使用 `None`。

---

## 缺少 HttpOnly 标志——Medium

缺少 HttpOnly 标志时，Cookie 可通过 JavaScript 访问。

**错误：**

```go
cookie := &http.Cookie{
    Name:  "session",
    Value: sessionID,
    // 错误：缺少 HttpOnly、Secure 标志
}
```

**正确：**

```go
cookie := &http.Cookie{
    Name:     "session",
    Value:    sessionID,
    HttpOnly: true,   // 阻止 JavaScript 访问
    Secure:   true,   // 仅通过 HTTPS 发送
    SameSite: http.SameSiteStrictMode,
    Path:     "/",
    MaxAge:   3600,
}
```

---

## 不安全的 Cookie 配置（缺少 Secure 标志）——Medium

缺少 Secure 标志时，Cookie 会通过未加密的 HTTP 发送。

**错误：**

```go
http.SetCookie(w, &http.Cookie{
    Name:  "auth_token",
    Value: token,
    // 缺少 Secure、HttpOnly 标志
})
```

**正确：**

```go
http.SetCookie(w, &http.Cookie{
    Name:     "auth_token",
    Value:    token,
    Secure:   true,   // 仅 HTTPS
    HttpOnly: true,   // 禁止 JavaScript 访问
    SameSite: http.SameSiteLaxMode,
    Path:     "/",
    MaxAge:   86400,
    Domain:   "",  // 默认：仅发送到精确主机
})
```

---

## SameSite Cookie保护——Medium

SameSite 属性防止 CSRF 攻击。

**错误：**

```go
cookie := &http.Cookie{
    Name:     "session",
    Value:    token,
    Secure:   true,
    HttpOnly: true,
    // 错误：缺少 SameSite
}
```

**正确：**

```go
// 高安全操作使用 Strict
authCookie := &http.Cookie{
    Name:     "auth",
    Value:    token,
    Secure:   true,
    HttpOnly: true,
    SameSite: http.SameSiteStrictMode,
}

// 大多数应用使用 Lax
sessionCookie := &http.Cookie{
    Name:     "session",
    Value:    token,
    Secure:   true,
    HttpOnly: true,
    SameSite: http.SameSiteLaxMode,
}

// 跨站 Cookie 使用 None（要求 Secure: true）
crossSiteCookie := &http.Cookie{
    Name:     "analytics",
    Value:    trackingID,
    Secure:   true,
    HttpOnly: true,
    SameSite: http.SameSiteNoneMode,
}
```

---

## Cookie 前缀示例——Low

现代 Cookie 前缀在浏览器中强制执行 Cookie 行为。

```go
// __Secure- 前缀：要求 Secure 标志
secureCookie := &http.Cookie{
    Name:     "__Secure-Session",
    Value:    token,
    Secure:   true,   // __Secure- 要求
    HttpOnly: true,
}

// __Host- 前缀：要求 Secure、无 Domain、绑定到源路径
hostCookie := &http.Cookie{
    Name:     "__Host-CSRF",
    Value:    csrfToken,
    Secure:   true,    // 要求
    HttpOnly: true,
    Domain:   "",      // 必须为空
    Path:     "/",     // 要求
}
```

---

## Gorilla Sessions Cookie 安全——High

**错误：**

```go
import "github.com/gorilla/sessions"
store := sessions.NewCookieStore([]byte("secret-key")) // 错误：硬编码密钥
```

**正确：**

```go
import "github.com/gorilla/sessions"

store := sessions.NewCookieStore(
    []byte(os.Getenv("SESSION_AUTH_KEY")),   // 使用环境变量
    []byte(os.Getenv("SESSION_ENC_KEY")),   // 独立的加密密钥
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
- [ ] 为所有 HTTPS 上的 Cookie 设置 `Secure: true`
- [ ] 设置适当的 `SameSite` 值（Strict/Lax/None）
- [ ] 使用较短的 `MaxAge` 过期时间
- [ ] 除非必要，避免设置 Cookie 的 `Domain`
- [ ] 每次请求都验证 Cookie 值
- [ ] 使用密码学签名的 Cookie
- [ ] 定期轮换 Cookie 密钥
- [ ] 注销时清除 Cookie
- [ ] 使用双重提交 Cookie 模式进行 CSRF 保护

---

## CWE 参考

- **CWE-1004**：敏感 Cookie 缺少 'HttpOnly' 标志
- **CWE-614**：HTTPS 会话中的敏感 Cookie 缺少 'Secure' 属性
- **CWE-352**：跨站请求伪造（CSRF）
- **CWE-285**：授权不当
- **CWE-565**：依赖未经验证的 Cookie
