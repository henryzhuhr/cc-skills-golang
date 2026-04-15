# HTTP Middlewares

所有 samber/slog HTTP 中间件共享一致的模式和配置结构。

## 共享配置字段

每个中间件都提供一个 `Config` 结构体，包含以下通用字段：

| 字段 | 类型 | 默认值 | 用途 |
| --- | --- | --- | --- |
| `DefaultLevel` | `slog.Level` | `slog.LevelInfo` | 2xx/3xx 响应的日志级别 |
| `ClientErrorLevel` | `slog.Level` | `slog.LevelWarn` | 4xx 响应的日志级别 |
| `ServerErrorLevel` | `slog.Level` | `slog.LevelError` | 5xx 响应的日志级别 |
| `WithUserAgent` | `bool` | `false` | 包含 `User-Agent` 请求头 |
| `WithRequestID` | `bool` | `false` | 包含请求 ID |
| `WithRequestBody` | `bool` | `false` | 包含请求体（有限制） |
| `WithResponseBody` | `bool` | `false` | 包含响应体（有限制） |
| `WithRequestHeader` | `bool` | `false` | 包含请求头 |
| `WithResponseHeader` | `bool` | `false` | 包含响应头 |
| `WithSpanID` | `bool` | `false` | 包含 OpenTelemetry span ID |
| `WithTraceID` | `bool` | `false` | 包含 OpenTelemetry trace ID |
| `WithClientIP` | `bool` | `false` | 包含客户端 IP 地址 |
| `Filters` | `[]Filter` | `nil` | 请求过滤函数 |

**全局配置变量**（在创建中间件前设置）：

- `RequestBodyMaxSize` / `ResponseBodyMaxSize` —— 默认各 64KB
- `HiddenRequestHeaders` / `HiddenResponseHeaders` —— 需要脱敏的请求头
- `TraceIDKey` / `SpanIDKey` —— OpenTelemetry 的上下文键名

## 默认日志字段

所有中间件默认输出以下字段：`method`、`path`、`status`、`latency`、`request-length`、`response-length`。

## Gin —— `slog-gin`

```go
import sloggin "github.com/samber/slog-gin"

// 简单用法
router := gin.New()
router.Use(sloggin.New(logger))

// 带配置
router.Use(sloggin.NewWithConfig(logger, sloggin.Config{
    DefaultLevel:     slog.LevelInfo,
    ClientErrorLevel: slog.LevelWarn,
    ServerErrorLevel: slog.LevelError,
    WithRequestBody:  true,
    WithUserAgent:    true,
    Filters: []sloggin.Filter{
        sloggin.IgnorePath("/health", "/metrics"),
        sloggin.IgnorePathPrefix("/static"),
    },
}))

// 每个请求自定义属性
router.GET("/api/users", func(c *gin.Context) {
    sloggin.AddCustomAttributes(c, slog.String("user_id", userID))
    c.JSON(200, users)
})
```

## Echo —— `slog-echo`

```go
import slogecho "github.com/samber/slog-echo"

e := echo.New()
e.Use(slogecho.New(logger))

// 带配置
e.Use(slogecho.NewWithConfig(logger, slogecho.Config{
    DefaultLevel:     slog.LevelInfo,
    ClientErrorLevel: slog.LevelWarn,
    ServerErrorLevel: slog.LevelError,
    WithRequestBody:  true,
    Filters: []slogecho.Filter{
        slogecho.IgnoreStatus(404),
        slogecho.IgnorePath("/health"),
    },
}))

// 自定义属性
e.GET("/api/users", func(c echo.Context) error {
    slogecho.AddCustomAttributes(c, slog.String("user_id", userID))
    return c.JSON(200, users)
})
```

## Fiber —— `slog-fiber`

```go
import slogfiber "github.com/samber/slog-fiber"

app := fiber.New()
app.Use(slogfiber.New(logger))

// 带配置
app.Use(slogfiber.NewWithConfig(logger, slogfiber.Config{
    DefaultLevel:     slog.LevelInfo,
    ClientErrorLevel: slog.LevelWarn,
    ServerErrorLevel: slog.LevelError,
    WithRequestBody:  true,
    Filters: []slogfiber.Filter{
        slogfiber.IgnorePath("/health"),
        slogfiber.IgnoreStatus(404),
    },
}))

// 自定义属性
app.Get("/api/users", func(c fiber.Ctx) error {
    slogfiber.AddCustomAttributes(c, slog.String("user_id", userID))
    return c.JSON(users)
})
```

**注意：** Fiber 使用 `fasthttp` 而非 `net/http`。请求/响应类型不同。

## Chi —— `slog-chi`

```go
import slogchi "github.com/samber/slog-chi"

router := chi.NewRouter()
router.Use(slogchi.New(logger))

// 带配置
router.Use(slogchi.NewWithConfig(logger, slogchi.Config{
    DefaultLevel:     slog.LevelInfo,
    ClientErrorLevel: slog.LevelWarn,
    ServerErrorLevel: slog.LevelError,
    WithRequestBody:  true,
    Filters: []slogchi.Filter{
        slogchi.IgnorePath("/health", "/ready"),
        slogchi.IgnoreStatus(401, 404),
    },
}))

// 自定义属性
router.Get("/api/users", func(w http.ResponseWriter, r *http.Request) {
    slogchi.AddCustomAttributes(r, slog.String("user_id", userID))
    json.NewEncoder(w).Encode(users)
})
```

## net/http —— `slog-http`

```go
import sloghttp "github.com/samber/slog-http"

mux := http.NewServeMux()
handler := sloghttp.New(logger)(mux)
http.ListenAndServe(":8080", handler)
```

## Filters

所有中间件支持相同的过滤函数：

```go
sloggin.IgnorePath("/health", "/metrics")     // 精确路径匹配
sloggin.IgnorePathPrefix("/static", "/assets") // 路径前缀
sloggin.IgnoreStatus(401, 404)                 // 跳过特定状态码

// 自定义过滤器
sloggin.Accept(func(c *gin.Context) bool {
    return c.Request.Method != "OPTIONS"       // 跳过 CORS 预检
})
```

## 日志分组

使用 `WithGroup("http")` 包装日志记录器，将所有中间件属性命名在 `http` 组下：

```go
router.Use(sloggin.New(logger.WithGroup("http")))
// 输出：{"http": {"method": "GET", "path": "/api", "status": 200, ...}}
```
