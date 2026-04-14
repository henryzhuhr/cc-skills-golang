# 密钥管理安全规则

源代码中的硬编码密钥、凭证和敏感数据是重大安全漏洞。

**规则：**

1. 密钥必须从环境变量或密钥管理器加载。
2. 绝不允许将密钥提交到 VCS。
3. `.gitignore` 必须排除密钥文件（`.env`、`*.key`、`*.pem`）。

---

## 硬编码密钥和凭证——Critical

**错误：**

```go
const (
    AWS_ACCESS_KEY    = "AKIAIOSFODNN7EXAMPLE"  // 不要
    AWS_SECRET_KEY    = "wJalrXUtnFEMI/K7MDENG"  // 不要
    DATABASE_PASSWORD = "SuperSecret123!"         // 不要
    JWT_SECRET        = "my-super-secret-jwt-key" // 不要
)

var config = Config{
    APIKey:  "abc123-xyz789-secret-key", // 不要
    Secret:  "my-super-secret-value",    // 不要
    DatabaseURL: "user:passw0rd!@localhost:5432/db", // 不要
}
```

**正确：**

```go
import "os"

type Config struct {
    AWSAccessKey     string
    AWSSecretKey     string
    DatabasePassword string
    JWTSecret        string
}

func LoadConfig() (*Config, error) {
    cfg := &Config{
        AWSAccessKey:     os.Getenv("AWS_ACCESS_KEY_ID"),
        AWSSecretKey:     os.Getenv("AWS_SECRET_ACCESS_KEY"),
        DatabasePassword: os.Getenv("DATABASE_PASSWORD"),
        JWTSecret:        os.Getenv("JWT_SECRET"),
    }

    if cfg.JWTSecret == "" {
        return nil, errors.New("JWT_SECRET is required")
    }
    return cfg, nil
}
```

---

## 硬编码数据库密码——Critical

**错误：**

```go
// MySQL
dsn := "user:Password123!@tcp(localhost:3306)/dbname" // 不要

// PostgreSQL
dsn := "user=postgres password=P@ssw0rd! dbname=mydb host=localhost" // 不要
```

**正确：**

```go
// MySQL
func connectMySQL() (*sql.DB, error) {
    user := os.Getenv("DB_USER")
    password := os.Getenv("DB_PASSWORD")
    if password == "" {
        return nil, errors.New("DB_PASSWORD required")
    }
    dsn := fmt.Sprintf("%s:%s@tcp(%s:%s)/%s",
        user, password,
        getEnvWithDefault("DB_HOST", "localhost"),
        getEnvWithDefault("DB_PORT", "3306"),
        getEnvWithDefault("DB_NAME", "mydb"))
    return sql.Open("mysql", dsn)
}

// PostgreSQL
func connectPostgres() (*sql.DB, error) {
    connStr := os.Getenv("DATABASE_URL")
    if connStr == "" {
        return nil, errors.New("DATABASE_URL required")
    }
    return sql.Open("postgres", connStr)
}
```

---

## 密钥存储最佳实践

### 环境变量

```go
type EnvSecretLoader struct{}

func (l *EnvSecretLoader) Load(required []string) (map[string]string, error) {
    secrets := make(map[string]string)
    missing := []string{}
    for _, name := range required {
        value := os.Getenv(name)
        if value == "" {
            missing = append(missing, name)
            continue
        }
        secrets[name] = value
    }
    if len(missing) > 0 {
        return nil, fmt.Errorf("missing: %v", missing)
    }
    return secrets, nil
}
```

### 密钥管理器

```go
type SecretManager interface {
    GetSecret(name string) (string, error)
}

// AWS Secrets Manager
type AWSSecretsManager struct {
    client *secretsmanager.Client
}

func (m *AWSSecretsManager) GetSecret(name string) (string, error) {
    result, err := m.client.GetSecretValue(context.TODO(), &secretsmanager.GetSecretValueInput{
        SecretId: aws.String(name),
    })
    if err != nil {
        return "", err
    }
    if result.SecretString != nil {
        return *result.SecretString, nil
    }
    return string(result.SecretBinary), nil
}
```

### .gitignore 模式

```
# 密钥
.env
.env.local
.env.*.local
*.key
*.pem
*.p12
*.pfx
secrets/
credentials/
```

---

## 密钥检测模式

| 模式 | 示例 |
| --------------- | ------------------------------- |
| API 密钥 | `Key = "sk_live_..."` |
| 密码 | `password = "..."` |
| 令牌 | `token = "..."` |
| 私钥 | `BEGIN PRIVATE KEY` |
| AWS 凭证 | `AWS_ACCESS_KEY_ID = "AKIA..."` |
| JWT 密钥 | `jwtSecret = "..."` |

---

## CWE 参考

- **CWE-798**：使用硬编码凭证
- **CWE-312**：敏感信息的明文存储
- **CWE-532**：将敏感信息插入日志文件
- **CWE-359**：个人隐私信息暴露
