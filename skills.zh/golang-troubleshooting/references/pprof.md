# pprof 参考

## 启用 pprof HTTP 服务器

Pprof 端点**必须**使用基本认证保护——**绝不**公开暴露。它们会泄漏敏感的运行时信息（goroutine 堆栈、内存内容），并可被滥用来对你的服务进行 DoS（CPU 剖析代价昂贵）。Pprof **应当**通过 `PPROF_ENABLED` 环境变量控制开关。

### 快速设置（开发环境）

```go
import _ "net/http/pprof"

func main() {
    go func() {
        log.Println(http.ListenAndServe("localhost:6060", nil))
    }()
    // ... 其余应用代码
}
```

### 安全设置（生产环境）

在生产环境中，使用基本认证保护端点：

```go
import "net/http/pprof"

func setupPprof(mux *http.ServeMux) {
    if os.Getenv("PPROF_ENABLED") != "true" {
        return
    }

    // 用基本认证保护 pprof 端点——绝不暴露未认证的访问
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

// basicAuth 用 HTTP Basic 认证包裹 http.Handler。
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

## 剖析类型

| 剖析类型 | 命令 | 显示内容 |
| --- | --- | --- |
| **CPU** | `go tool pprof profile` | CPU 时间消耗位置 |
| **Heap** | `go tool pprof heap` | 内存分配、存活对象 |
| **Goroutine** | `go tool pprof goroutine` | 所有 goroutine 的堆栈跟踪 |
| **Block** | `go tool pprof block` | 阻塞操作（需要 SetBlockProfileRate） |
| **Mutex** | `go tool pprof mutex` | 锁竞争（需要 SetMutexProfileFraction） |
| **Alloc** | `go tool pprof -alloc_space heap` | 累计分配（不是当前堆） |

## 捕获剖析

```bash
# CPU 剖析应当捕获至少 30 秒以获得有意义的数据（默认 30s）。
# 确保 HTTP 服务器的请求超时超过捕获时长。
curl http://localhost:6060/debug/pprof/profile?seconds=30 > cpu.prof

# Heap 快照
curl http://localhost:6060/debug/pprof/heap > heap.prof

# Goroutine 转储（人类可读）
curl http://localhost:6060/debug/pprof/goroutine?debug=2 > goroutines.txt

# Goroutine 剖析（用于 pprof 分析）
curl http://localhost:6060/debug/pprof/goroutine > goroutine.prof

# Mutex 竞争
curl http://localhost:6060/debug/pprof/mutex > mutex.prof

# Block 剖析
curl http://localhost:6060/debug/pprof/block > block.prof
```

## 分析与解读剖析

→ 参见 `samber/cc-skills-golang@golang-benchmark` skill（pprof.md）了解如何解读剖析：`top`、`list`、`peek`、常见剖析模式（flat vs cum、GC 消耗、内存泄漏）以及编译器诊断。另参见 compiler-analysis.md 了解逃逸分析和内联决策。

**快速入门：**

```bash
go tool pprof cpu.prof          # 交互式分析
go tool pprof -http=:8080 cpu.prof  # 图形化火焰图
go tool pprof -base heap1.prof heap2.prof  # 比较 heap 快照
```

## 远程剖析（生产环境）

对于生产服务器，将 `localhost:6060` 替换为你的服务器地址并使用基本认证凭据。

**安全性：** pprof 开销极小。CPU 剖析默认捕获 30 秒。Heap 剖析是快照。

---

→ 参见 `samber/cc-skills-golang@golang-observability` skill 了解使用 Pyroscope 进行持续剖析。→ 参见 `samber/cc-skills-golang@golang-benchmark` skill 了解调查会话设置和基于 Prometheus 的性能追踪。
