# 第三方数据泄露规则

第三方监控和分析服务可能无意中将敏感用户数据传输到外部系统。

**规则：**

1. 发送到第三方服务之前必须过滤 PII。
2. 错误跟踪不得接收原始用户数据——使用 `BeforeSend` 钩子进行脱敏。

---

## 概述

这些规则检测向第三方服务发送数据的 Go 代码。始终审查正在传输的数据并确保其符合隐私法规（GDPR、CCPA 等）。

---

## 常见的易受攻击服务

| 服务 | 风险 |
| ---------------- | ----------------------------------------------------- |
| Airbrake | 错误跟踪——可能发送敏感数据 |
| Bugsnag | 错误跟踪——敏感数据暴露 |
| Sentry | 错误跟踪——面包屑/事件中的敏感数据 |
| Rollbar | 错误跟踪——敏感数据泄露 |
| Honeybadger | 错误跟踪——敏感数据泄露 |
| New Relic | 监控——敏感数据暴露 |
| Datadog | 监控——遥测中的敏感数据 |
| OpenTelemetry | 可观测性——跟踪/指标中的敏感数据 |
| Google Analytics | 分析——PII 跟踪风险 |
| Algolia | 搜索 API——数据外泄风险 |
| Segment | 分析——PII 跟踪风险 |
| BigQuery | 分析——查询中的敏感数据 |
| ClickHouse | 数据库——查询中的敏感数据 |
| Elasticsearch | 搜索引擎——查询中的敏感数据 |

---

## 错误跟踪服务——Medium

**错误：**

```go
import "github.com/getsentry/sentry-go"

sentry.CaptureException(err) // 不要：捕获完整请求上下文
```

**正确：**

```go
sentry.Init(sentry.ClientOptions{
    Dsn: "https://xxx@sentry.io/123",
    RequestHeaders: []string{"Accept", "User-Agent"},
    BeforeSend: func(event *sentry.Event, hint *sentry.EventHint) *sentry.Event {
        // 移除敏感头部
        if event.Request != nil {
            delete(event.Request.Headers, "Authorization")
            delete(event.Request.Headers, "Cookie")
        }
        return event
    },
})
```

---

## 分析/监控服务——Medium

**错误：**

```go
analytics.Track("user_signed_up", analytics.Properties{
    "email":   user.Email,   // 不要：PII！
    "phone":   user.Phone,   // 不要：PII！
    "address": user.Address, // 不要：PII！
})
```

**正确：**

```go
analytics.Track("user_signed_up", analytics.Properties{
    "user_id":        user.ID,          // 可以：内部标识符
    "plan":           user.Plan,        // 可以：业务数据
    "country":        user.CountryCode, // 可以：非标识性
})

// 哈希化 PII 用于关联
func hashEmail(email string) string {
    h := sha256.New()
    h.Write([]byte(email))
    return hex.EncodeToString(h.Sum(nil))[:8]
}
```

---

## 数据过滤层

```go
type DataFilter struct {
    sensitiveFields []string
}

func NewDataFilter() *DataFilter {
    return &DataFilter{
        sensitiveFields: []string{
            "password", "token", "secret", "key", "email",
            "phone", "address", "ssn", "credit_card", "bank_account",
        },
    }
}

func (f *DataFilter) Filter(data map[string]interface{}) map[string]interface{} {
    result := make(map[string]interface{})
    for k, v := range data {
        keyLower := strings.ToLower(k)
        isSensitive := false
        for _, field := range f.sensitiveFields {
            if strings.Contains(keyLower, field) {
                isSensitive = true
                break
            }
        }
        if isSensitive {
            result[k] = "[REDACTED]"
        } else {
            result[k] = v
        }
    }
    return result
}
```

---

## 审查清单

集成任何第三方服务之前：

- [ ] 识别正在发送的数据
- [ ] 从传输数据中移除任何 PII/PHI
- [ ] 审查数据驻留要求
- [ ] 实施数据保留策略
- [ ] 设置数据导出日志/审计
- [ ] 配置错误处理以避免数据暴露
- [ ] 审查服务条款中的数据使用
- [ ] 实施用户同意管理
- [ ] 支持数据删除请求
- [ ] 进行定期的数据流审计

---

## CWE 参考

- **CWE-200**：敏感信息暴露
- **CWE-359**：个人隐私信息暴露
- **CWE-201**：通过发送数据暴露信息
