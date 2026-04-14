# 生产环境调试

## 生产调试检查清单

当因生产问题被呼叫时：

### 第 1 步：立即捕获（不要重启！）

在重启进程之前捕获所有 profile。使用 [pprof.md](./pprof.md) 中的 curl 命令，目标指向你的生产服务器地址。至少捕获：goroutine dump（`?debug=2`）、堆、CPU（30 秒）和 mutex profile。

### 第 2 步：系统指标

```bash
ps aux | grep myapp
lsof -p PID | wc -l       # 文件描述符
ss -s                       # socket 摘要
netstat -an | grep ESTABLISHED | wc -l
```

### 第 3 步：本地分析

下载捕获的 `.prof` 文件并使用 `go tool pprof` 分析（参考 [pprof.md](./pprof.md)）。

---

## 日志与可观测性

### 战略性日志放置

将日志放在**组件边界**，而非随机散布。目标是看到数据进入和离开每一层，这样你可以精确识别哪个组件损坏或丢弃了它：

```go
// 1. 函数入口/出口，附带关键参数
func ProcessOrder(ctx context.Context, orderID string) error {
    log.Printf("ProcessOrder: start orderID=%s", orderID)
    defer log.Printf("ProcessOrder: done orderID=%s", orderID)
    // ...
}

// 2. 外部调用前后
log.Printf("calling payment API for order %s", orderID)
resp, err := paymentClient.Charge(ctx, req)
log.Printf("payment API: status=%d err=%v", resp.StatusCode, err)

// 3. 决策点
if user.IsAdmin {
    log.Printf("admin path for user %s", user.ID)
}
```

### 结构化日志（Go 1.21+）

```go
import "log/slog"

slog.Info("processing request",
    "method", r.Method,
    "path", r.URL.Path,
    "user_id", userID,
)

slog.Error("database query failed",
    "err", err,
    "query", query,
    "duration_ms", elapsed.Milliseconds(),
)
```

### Request ID 追踪

```go
type ctxKey string

func WithRequestID(ctx context.Context, id string) context.Context {
    return context.WithValue(ctx, ctxKey("request_id"), id)
}

func RequestID(ctx context.Context) string {
    id, _ := ctx.Value(ctxKey("request_id")).(string)
    return id
}
```

---

## 网络与 HTTP 调试

### HTTP 客户端问题

```go
// 1. 始终设置超时 — 默认 http.Client 没有超时
client := &http.Client{
    Timeout: 30 * time.Second,
    Transport: &http.Transport{
        DialContext:          (&net.Dialer{Timeout: 5 * time.Second}).DialContext,
        TLSHandshakeTimeout: 5 * time.Second,
        IdleConnTimeout:     90 * time.Second,
        MaxIdleConns:        100,
        MaxIdleConnsPerHost: 10,
    },
}

// 2. 始终关闭响应体
resp, err := client.Do(req)
if err != nil {
    return err
}
defer resp.Body.Close()

// 3. 错误状态时读取 body（获取服务器的错误信息）
if resp.StatusCode >= 400 {
    body, _ := io.ReadAll(resp.Body)
    return fmt.Errorf("API error %d: %s", resp.StatusCode, body)
}

// 4. 转储完整请求/响应以进行调试
import "net/http/httputil"
dump, _ := httputil.DumpRequestOut(req, true)
log.Printf("request:\n%s", dump)
dump, _ = httputil.DumpResponse(resp, true)
log.Printf("response:\n%s", dump)
```
