# Context 值与跨服务追踪

## 正确使用 context 值

Context values 用于携带跨 API 边界传播的请求范围元数据 - 不是函数参数、配置项或可选参数。适合放进去的内容包括：trace ID、span ID、request ID、已认证的用户信息、correlation ID。

始终使用未导出类型作为 key，避免不同包之间的冲突：

```go
// ✓ 正确 - 未导出 key 类型可避免冲突
type contextKey string

const (
    traceIDKey   contextKey = "trace_id"
    requestIDKey contextKey = "request_id"
)

func WithTraceID(ctx context.Context, traceID string) context.Context {
    return context.WithValue(ctx, traceIDKey, traceID)
}

func TraceIDFromContext(ctx context.Context) (string, bool) {
    traceID, ok := ctx.Value(traceIDKey).(string)
    return traceID, ok
}
```

```go
// ✗ 不佳 - 字符串 key 会在不同包之间冲突
ctx = context.WithValue(ctx, "trace_id", traceID) // 其他包可能会使用相同的 key
```

## 哪些该放进 context values，哪些该作为函数参数

| 数据 | 是否作为 context value | 原因 |
| --- | --- | --- |
| trace_id, span_id, request_id | 是 | 用于可观测性的请求范围元数据 |
| 已认证的用户/租户 | 是 | 请求范围内，且会跨 API 边界传播 |
| 数据库连接 | 否 | 基础设施依赖，应显式传递 |
| 功能开关 | 否 | 配置项，应显式传递或注入 |
| 函数参数（user ID、order data） | 否 | 业务逻辑参数，应作为参数传递 |
| Logger | 视情况而定 | 如果已用请求范围字段（如 trace_id）增强则可以，否则应显式传递 |

## 服务之间的 Trace 传播

在微服务架构中，`context.Context` 是 trace 传播的载体。当 Service A 调用 Service B 时，trace_id 和 span_id 会通过 context values 传递，并注入到出站 HTTP headers 中（通常通过 OpenTelemetry 完成）。这样就能在整个请求路径上形成一条连贯的 trace。

```go
// 中间件将入站请求 headers 中的 trace_id 注入到 context
func TracingMiddleware(next http.Handler) http.Handler {
    return http.HandlerFunc(func(w http.ResponseWriter, r *http.Request) {
        traceID := r.Header.Get("X-Trace-ID")
        if traceID == "" {
            traceID = generateTraceID()
        }

        ctx := WithTraceID(r.Context(), traceID)
        next.ServeHTTP(w, r.WithContext(ctx))
    })
}

// 发起出站 HTTP 调用时，将 context 中的 trace_id 注入 headers
func (c *HTTPClient) Do(ctx context.Context, method, url string, body io.Reader) (*http.Response, error) {
    req, err := http.NewRequestWithContext(ctx, method, url, body)
    if err != nil {
        return nil, fmt.Errorf("creating request: %w", err)
    }

    // 将 trace_id 传播给下游服务
    if traceID, ok := TraceIDFromContext(ctx); ok {
        req.Header.Set("X-Trace-ID", traceID)
    }

    return c.client.Do(req)
}
```

使用 OpenTelemetry 时，这种传播会通过 `otel` SDK 和 `propagation.TraceContext` 自动完成，但原理是一样的：context 携带 trace 状态，而且必须贯穿每一层传播。
