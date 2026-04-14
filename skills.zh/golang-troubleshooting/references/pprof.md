# pprof 参考

## 启用 pprof HTTP 服务器

Pprof 端点**必须**用基本认证保护 — **绝不**公开暴露。它们泄漏敏感的运行时信息（goroutine 堆栈、内存内容），并且可被滥用于对你的服务进行 DoS 攻击（CPU 分析开销大）。Pprof **应该**通过 `PPROF_ENABLED` 环境变量开关。

### 快速设置（开发环境）

```go
import _ "net/http/pprof"

func main() {
    go func() {
        log.Println(http.ListenAndServe("localhost:6060", nil))
    }()
    // ... rest of app
}
```

### 安全设置（生产环境）

生产环境中，用基本认证保护端点：

```go
import "net/http/pprof"

func setupPprof(mux *http.ServeMux) {
    if os.Getenv("PPROF_ENABLED") != "true" {
        return
    }

    // 用基本认证保护 pprof 端点 — 绝不暴露无认证的
    auth := basicAuth(
        os.Getenv("PPROF_USERNAME"),
        os.Getenv("PPROF_PASSWORD"),
    )

    mux.Handle("/debug/pprof/", auth(http.HandlerFunc(pprof.Index)))
    mux.Handle("/debug/pprof/cmdline", auth(http.HandlerFunc(pprof.Cmdline)))
    mux.Handle("/debug/pprof/profile", auth(http.HandlerFunc(pprof.Profile)))
    mux.Handle("/debug/pprof/symbol", auth(http.HandlerFunc(pprof.Symbol)))
    mux.Handle("/debug/pprof/trace", auth(http.HandlerFunc(pprof.Trace)))

    slog.Info("pprof endpoints enabled (basic auth required)")
}

// basicAuth 用 HTTP Basic Authentication 包装 http.Handler。
func basicAuth(username, password string) func(http.Handler) http.Handler {
    return func(next http.Handler) http.Handler {
        return http.HandlerFunc(func(w http.ResponseWriter, r *http.Request) {
            u, p, ok := r.BasicAuth()
            if !ok || u != username || subtle.ConstantTimeCompare([]byte(p), []byte(password)) != 1 {
                w.Header().Set("WWW-Authenticate", `Basic realm="pprof"`)
                http.Error(w, "unauthorized", http.StatusUnauthorized)
                return
            }
            next.ServeHTTP(w, r)
        })
    }
}
```

## Profile 类型

| Profile | 命令 | 显示内容 |
| --- | --- | --- |
| **CPU** | `go tool pprof profile` | CPU 时间花在哪里 |
| **Heap** | `go tool pprof heap` | 内存分配、存活对象 |
| **Goroutine** | `go tool pprof goroutine` | 所有 goroutine 的堆栈追踪 |
| **Block** | `go tool pprof block` | 阻塞操作（需要 SetBlockProfileRate） |
| **Mutex** | `go tool pprof mutex` | 锁争用（需要 SetMutexProfileFraction） |
| **Alloc** | `go tool pprof -alloc_space heap` | 累计分配（非当前堆） |

## 捕获 Profile

```bash
# CPU profile 应至少捕获 30 秒以获取有意义的数据（默认 30 秒）。
# 确保 HTTP 服务器的请求超时超过捕获持续时间。
curl http://localhost:6060/debug/pprof/profile?seconds=30 > cpu.prof

# 堆快照
curl http://localhost:6060/debug/pprof/heap > heap.prof

# Goroutine dump（人类可读）
curl http://localhost:6060/debug/pprof/goroutine?debug=2 > goroutines.txt

# Goroutine profile（用于 pprof 分析）
curl http://localhost:6060/debug/pprof/goroutine > goroutine.prof

# Mutex 争用
curl http://localhost:6060/debug/pprof/mutex > mutex.prof

# Block profile
curl http://localhost:6060/debug/pprof/block > block.prof
```

## 分析与解读 Profile

→ 参考 `samber/cc-skills-golang@golang-benchmark` 技能（pprof.md）获取 profile 解读：`top`、`list`、`peek`、常见 profile 模式（flat vs cum、GC  churn、内存泄漏），以及编译器诊断。另参考 compiler-analysis.md 获取逃逸分析和内联决策。

**快速入门：**

```bash
go tool pprof cpu.prof          # 交互式分析
go tool pprof -http=:8080 cpu.prof  # 图形化火焰图
go tool pprof -base heap1.prof heap2.prof  # 比较堆快照
```

## 远程分析（生产环境）

对于生产服务器，将 `localhost:6060` 替换为你的服务器地址并使用基本认证凭据。

**安全性：** pprof 开销极小。CPU profile 默认捕获 30 秒。堆 profile 是快照。

---

→ 参考 `samber/cc-skills-golang@golang-observability` 技能获取使用 Pyroscope 的持续分析。→ 参考 `samber/cc-skills-golang@golang-benchmark` 技能获取调查会话设置和基于 Prometheus 的性能追踪。
