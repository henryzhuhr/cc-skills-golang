# 日志安全规则

记录敏感信息可能导致数据泄露和合规违规。

**规则：**

1. 绝不能在日志中记录 PII——过滤密码、令牌、电子邮件和个人数据。
2. 必须防止日志注入——在记录之前清理用户输入。
3. 错误消息不得向用户暴露内部细节——在服务器端记录详细信息，返回通用消息。

---

## 日志中的敏感数据 — Medium

**错误：**

```go
type User struct {
    ID       string
    Username string
    Password string
    Token    string
}

func logUserLogin(user *User) {
    log.Printf("User logged in: %+v\n", user)  // DON'T: Logs password, token
}
```

**正确：**

```go
import "log/slog"

func logUserLogin(logger *slog.Logger, user *User) {
    logger.Info("user_login",
        "user_id", user.ID,
        "username", user.Username,
        // Don't log: password, token
    )
}
```

---

## 日志注入 — Low

日志中的用户输入可能导致日志注入攻击。

**错误：**

```go
log.Printf("User logged in: %s\n", username)  // DON'T: No sanitization
```

**正确：**

```go
import "log/slog"

// Sanitize user input before logging
func sanitizeLogInput(input string) string {
    // Remove control characters
    var result strings.Builder
    for _, r := range input {
        if !unicode.IsControl(r) || r == '\n' || r == '\t' {
            result.WriteRune(r)
        }
    }
    return result.String()
}

func logUsername(logger *slog.Logger, username string) {
    sanitized := sanitizeLogInput(username)
    logger.Info("user_login", "username", sanitized)
}
```

---

## 错误消息中的信息泄露 — Medium

**错误：**

```go
func handleDatabaseError(err error) error {
    return fmt.Errorf("database error: %v", err)  // DON'T: Leaks internal details
}

func dbErrorToHTTP(err error) {
    http.Error(w, "Error: "+err.Error(), 500)  // DON'T
}
```

**正确：**

```go
func handleDatabaseError(logger *slog.Logger, err error) error {
    // Log detailed error for debugging
    logger.Error("database_error", "error", err.Error())
    // Return generic message to client
    return errors.New("database operation failed")
}

func dbErrorToHTTP(w http.ResponseWriter, logger *slog.Logger, err error) {
    logger.Error("database_error", "error", err.Error())
    http.Error(w, "Internal server error", http.StatusInternalServerError)
}
```

---

## 通用 Logger 安全 — Low

**错误：**

```go
import "log"
log.Println("User logged in:", user.ID, password)  // DON'T: Logs password
fmt.Printf("DEBUG: %+v\n", data)  // DON'T: Raw data
```

**正确：**

```go
import "log/slog"

handler := slog.NewJSONHandler(os.Stdout, &slog.HandlerOptions{
    Level:     slog.LevelInfo,
    AddSource: false,
})
logger := slog.New(handler)

logger.Info("user_login",
    "user_id", userID,
    "ip_address", request.RemoteIP,
)
```

---

## 日志安全清单

- [ ] 日志中不包含密码、令牌或密钥
- [ ] 生产日志中不包含 PII/PHI
- [ ] 记录之前清理用户输入
- [ ] 使用结构化日志（JSON）
- [ ] 实现日志级别策略
- [ ] 将访问日志与错误日志分开
- [ ] 日志文件权限受限（例如 600）
- [ ] 日志轮转防止磁盘耗尽
- [ ] 向客户端返回通用错误消息
- [ ] 详细错误仅在内部日志中

---

## CWE 参考

- **CWE-532**：将敏感信息插入日志文件
- **CWE-117**：日志的不当输出中和
- **CWE-209**：通过错误消息暴露信息
- **CWE-200**：敏感信息暴露
- **CWE-312**：敏感信息的明文存储
