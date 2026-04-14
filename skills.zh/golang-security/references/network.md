# 网络/Web 安全规则

网络和 Web 安全漏洞可导致数据泄露和未授权访问。

**规则：**

1. 重定向必须针对域名白名单进行验证。
2. HTTP 服务器必须配置 `ReadTimeout`、`WriteTimeout` 和 `IdleTimeout`。
3. Pprof 端点绝不允许公开暴露。
4. XML 解析器必须禁用 XXE——拒绝 `<!DOCTYPE` 和 `<!ENTITY` 声明。

---

## 开放重定向漏洞——Medium

重定向到未验证的 URL 可用于钓鱼。

**错误：**

```go
target := r.URL.Query().Get("url")
http.Redirect(w, r, target, http.StatusFound) // 不要
```

**正确：**

```go
target := r.URL.Query().Get("url")
u, _ := url.Parse(target)
// 仅允许 http/https
if u.Scheme != "http" && u.Scheme != "https" {
    return errors.New("invalid scheme")
}
// 阻止 javascript/data 方案
if strings.HasPrefix(target, "javascript:") || strings.HasPrefix(target, "data:") {
    return errors.New("blocked scheme")
}
// 检查白名单
if !isAllowedDomain(u.Host) {
    return errors.New("invalid domain")
}
http.Redirect(w, r, target, http.StatusFound)
```

---

## 绑定到所有接口——Medium

绑定到 0.0.0.0 将服务暴露到所有网络接口。

**错误：**

```go
listener, _ := net.Listen("tcp", "0.0.0.0:8080") // 不要：暴露所有接口
```

**正确：**

```go
// 仅绑定到 localhost
listener, _ := net.Listen("tcp", "127.0.0.1:8080")

// 或特定内部 IP
listener, _ := net.Listen("tcp", "10.0.1.5:8080")
```

---

## Slowloris 攻击漏洞——Medium

Slowloris 攻击耗尽连接池。

**错误：**

```go
server := &http.Server{
    Addr: ":8080",
    // 缺少 ReadTimeout、WriteTimeout、IdleTimeout
}
```

**正确：**

```go
server := &http.Server{
    Addr:         ":8080",
    ReadTimeout:  5 * time.Second,
    WriteTimeout: 10 * time.Second,
    IdleTimeout:  120 * time.Second,
    MaxHeaderBytes: 1 << 20, // 头部大小限制为 1MB
}
```

---

## 不安全的 HTTP 服务器配置——Medium

运行 HTTP 服务器时未进行适当的安全加固。

**错误：**

```go
http.ListenAndServe(":8080", handler) // 不要：无安全加固
```

**正确：**

```go
server := &http.Server{
    Addr:         ":443",
    ReadTimeout:  5 * time.Second,
    WriteTimeout: 10 * time.Second,
    IdleTimeout:  120 * time.Second,
    MaxHeaderBytes: 1 << 20,
}
server.ListenAndServeTLS("cert.pem", "key.pem")
```

---

## 可观察时序（时序攻击）——Medium

时序差异可泄露敏感信息。

**错误：**

```go
func checkPassword(input, secret string) bool {
    return input == secret // 不要：短路泄露长度
}
```

**正确：**

```go
import "crypto/subtle"

// 比较令牌、MAC 或哈希（相同长度的值）：
func checkToken(input, expected string) bool {
    return subtle.ConstantTimeCompare([]byte(input), []byte(expected)) == 1
}

// 密码比较，使用 Argon2id（首选）或 bcrypt——它们在内部处理哈希和恒定时间比较：
// argon2: hash := argon2.IDKey([]byte(password), salt, 3, 64*1024, 4, 32)
// bcrypt: err := bcrypt.CompareHashAndPassword([]byte(storedHash), []byte(password))

// HMAC 验证：
import "crypto/hmac"
func verifyHMAC(message, messageMAC, key []byte) bool {
    mac := hmac.New(sha256.New, key)
    mac.Write(message)
    expectedMAC := mac.Sum(nil)
    return hmac.Equal(messageMAC, expectedMAC) // 恒定时间
}
```

---

## 暴露的 pprof 性能分析端点——High

调试 pprof 端点暴露敏感的运行时信息。

**错误：**

```go
import _ "net/http/pprof" // 不要：自动注册 /debug/pprof
http.ListenAndServe(":8080", handler)
```

**正确：**

```go
// 选项 1：使用构建标签从生产构建中排除 pprof
// 文件：debug_pprof.go
//go:build !production

package main

import _ "net/http/pprof"

// 选项 2：在单独的仅限内部的监听器上提供 pprof
func startDebugServer() {
    debugMux := http.NewServeMux()
    debugMux.HandleFunc("/debug/pprof/", pprof.Index)
    debugMux.HandleFunc("/debug/pprof/cmdline", pprof.Cmdline)
    debugMux.HandleFunc("/debug/pprof/profile", pprof.Profile)
    debugMux.HandleFunc("/debug/pprof/symbol", pprof.Symbol)
    debugMux.HandleFunc("/debug/pprof/trace", pprof.Trace)
    go http.ListenAndServe("127.0.0.1:6060", debugMux) // 仅限 localhost
}
```

---

## XXE 漏洞——High

XML 解析器处理外部实体引用。

**错误：**

```go
decoder := xml.NewDecoder(bytes.NewReader(xmlData))
decoder.Decode(&person) // 不要：可能处理外部实体
```

**正确：**

```go
decoder := xml.NewDecoder(bytes.NewReader(xmlData))
decoder.Strict = true

// 阻止 DTD 声明
xmlStr := string(xmlData)
if strings.Contains(xmlStr, "<!DOCTYPE") || strings.Contains(xmlStr, "<!ENTITY") {
    return errors.New("XML contains DTD - potential XXE")
}
decoder.Decode(&person)
```

---

## 宽松的正则表达式验证——Low

弱的正则表达式验证可允许恶意输入。

**错误：**

```go
matched, _ := regexp.MatchString(`.+@.+\..+`, email) // 不要：过于宽松
```

**正确：**

```go
var emailRegex = regexp.MustCompile(`^[a-zA-Z0-9._%+-]+@[a-zA-Z0-9.-]+\.[a-zA-Z]{2,}$`)
if !emailRegex.MatchString(email) {
    return errors.New("invalid email")
}
// 同时阻止注入模式
```

---

## CWE 参考

- **CWE-601**：开放重定向
- **CWE-208**：可观察的时序差异
- **CWE-611**：XML 外部实体引用的限制不当
- **CWE-770**：无限制的资源分配
- **CWE-20**：输入验证不当
- **CWE-200**：敏感信息暴露
