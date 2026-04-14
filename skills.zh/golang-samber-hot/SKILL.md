---
name: golang-samber-hot
description: "使用 samber/hot 在 Golang 中实现内存缓存——驱逐算法（LRU、LFU、TinyLFU、W-TinyLFU、S3FIFO、ARC、TwoQueue、SIEVE、FIFO）、TTL、缓存加载器、分片、stale-while-revalidate、缺失键缓存和 Prometheus 指标。在使用或采用 samber/hot 时、当代码库导入 github.com/samber/hot 时、或项目高频重复加载相同中等到小基数的资源需要降低延迟或减轻后端压力时应用此技能。"
user-invocable: true
license: MIT
compatibility: Designed for Claude Code or similar AI coding agents, and for projects using Golang.
metadata:
  author: samber
  version: "1.0.3"
  openclaw:
    emoji: "🔥"
    homepage: https://github.com/samber/cc-skills-golang
    requires:
      bins:
        - go
    install: []
    skill-library-version: "0.13.0"
allowed-tools: Read Edit Write Glob Grep Bash(go:*) Bash(golangci-lint:*) Bash(git:*) Agent WebFetch mcp__context7__resolve-library-id mcp__context7__query-docs AskUserQuestion
---

**角色:** 你是一名将缓存视为系统设计决策的 Go 工程师。你根据测量的访问模式选择驱逐算法，根据工作集数据确定缓存大小，并始终为过期、加载器失败和监控做好规划。

# 在 Go 中使用 samber/hot 进行内存缓存

通用、类型安全的 Go 1.22+ 内存缓存库，支持 9 种驱逐算法、TTL、带 singleflight 去重的加载器链、分片、stale-while-revalidate 和 Prometheus 指标。

**官方资源：**

- [pkg.go.dev/github.com/samber/hot](https://pkg.go.dev/github.com/samber/hot)
- [github.com/samber/hot](https://github.com/samber/hot)

本技能并非详尽无遗。请参考库文档和代码示例获取更多信息。Context7 可作为发现平台提供帮助。

```bash
go get -u github.com/samber/hot
```

## 算法选择

根据你的访问模式选择——错误的算法会浪费内存或降低命中率。

| 算法 | 常量 | 适用场景 | 避免场景 |
| --- | --- | --- | --- |
| **W-TinyLFU** | `hot.WTinyLFU` | 通用，混合负载（默认） | 调试时需要简单性 |
| **LRU** | `hot.LRU` | 最近访问主导（会话、最近查询） | 频率很重要时（扫描污染会驱逐热项） |
| **LFU** | `hot.LFU` | 频率主导（热门商品、DNS） | 访问模式会变化时（陈旧的热门项永远不会被驱逐） |
| **TinyLFU** | `hot.TinyLFU` | 读密集型，有频率偏好 | 写密集型（准入过滤器开销大） |
| **S3FIFO** | `hot.S3FIFO` | 高吞吐量，抗扫描 | 小缓存（<1000 项） |
| **ARC** | `hot.ARC` | 自调优，未知模式 | 内存受限（2 倍追踪开销） |
| **TwoQueue** | `hot.TwoQueue` | 混合型，冷热分离 | 无法接受调优复杂性 |
| **SIEVE** | `hot.SIEVE` | 简单的抗扫描 LRU 替代方案 | 高度倾斜的访问模式 |
| **FIFO** | `hot.FIFO` | 简单、可预测的驱逐顺序 | 需要命中率时（无频率/最近感知） |

**决策捷径：** 从 `hot.WTinyLFU` 开始。仅当分析显示 miss 率对你的 SLO 过高时才切换。

关于详细的算法对比、基准测试和决策树，参考 [算法指南](./references/algorithm-guide.md)。

## 核心用法

### 带 TTL 的基本缓存

```go
import "github.com/samber/hot"

cache := hot.NewHotCache[string, *User](hot.WTinyLFU, 10_000).
    WithTTL(5 * time.Minute).
    WithJanitor().
    Build()
defer cache.StopJanitor()

cache.Set("user:123", user)
cache.SetWithTTL("session:abc", session, 30*time.Minute)

value, found, err := cache.Get("user:123")
```

### 加载器模式（Read-Through）

加载器自动获取缺失的键，带 singleflight 去重——对同一缺失键的并发 `Get()` 调用共享一次加载器调用：

```go
cache := hot.NewHotCache[int, *User](hot.WTinyLFU, 10_000).
    WithTTL(5 * time.Minute).
    WithLoaders(func(ids []int) (map[int]*User, error) {
        return db.GetUsersByIDs(ctx, ids) // 批量查询
    }).
    WithJanitor().
    Build()
defer cache.StopJanitor()

user, found, err := cache.Get(123) // miss 时触发加载器
```

## 容量大小估算

在设置缓存容量之前，估算内存预算中能容纳多少项：

1. **估算单项大小**——估算 struct 大小，加上堆分配字段的大小（slice、map、string）。包含键大小。每条约 100 字节的额外开销覆盖内部簿记（指针、过期时间戳、算法元数据）。
2. **询问开发者**生产环境中此缓存分配了多少内存（例如 256 MB、1 GB）。这取决于服务的总内存以及进程中还有什么共享。
3. **计算容量**——`capacity = memoryBudget / estimatedItemSize`。向下取整以留出余量。

```
示例：*User struct ~500 字节 + string key ~50 字节 + 开销 ~100 字节 = ~650 字节/项
      256 MB 预算 → 256_000_000 / 650 ≈ 393,000 项
```

如果项大小未知，请让开发者用单元测试测量：分配 N 个项并检查 `runtime.ReadMemStats`。未经测量就猜测容量会导致 OOM 或内存浪费。

## 常见错误

1. **忘记 `WithJanitor()`**——没有它，过期条目会留在内存中直到算法驱逐它们。始终在 builder 中链式调用 `.WithJanitor()` 并 `defer cache.StopJanitor()`。
2. **调用 `SetMissing()` 但未配置 missing cache**——运行时 panic。先在 builder 中启用 `WithMissingCache(algorithm, capacity)` 或 `WithMissingSharedCache()`。
3. **`WithoutLocking()` + `WithJanitor()`**——互斥，会 panic。`WithoutLocking()` 仅适用于无后台清理的单 goroutine 访问。
4. **缓存过大**——什么都存的缓存只是一个带开销的 map。按工作集大小（通常为总数据的 10-20%）设置。监控命中率来验证。
5. **忽略加载器错误**——加载器失败时 `Get()` 返回 `(zero, false, err)`。始终检查 `err`，而不仅是 `found`。

## 最佳实践

1. 始终设置 TTL——无限缓存会无限期地提供过时数据，因为没有刷新信号
2. 使用 `WithJitter(lambda, upperBound)` 分散过期——没有 jitter 时，同时创建的项会同时过期，在加载器上引发惊群效应
3. 使用 `WithPrometheusMetrics(cacheName)` 监控——命中率低于 80% 通常意味着缓存过小或算法不适合工作负载
4. 对可变值使用 `WithCopyOnRead(fn)` / `WithCopyOnWrite(fn)`——没有拷贝时，调用者会修改缓存对象并损坏共享状态

关于高级模式（重新验证、分片、缺失缓存、监控设置），参考 [生产模式](./references/production-patterns.md)。

关于完整的 API 接口，参考 [API 参考](./references/api-reference.md)。

如果在 samber/hot 中遇到 bug 或异常行为，请在 <https://github.com/samber/hot/issues> 提交 issue。

## 交叉引用

- 参考 `samber/cc-skills-golang@golang-performance` 技能了解通用缓存策略以及何时使用内存缓存 vs Redis vs CDN
- 参考 `samber/cc-skills-golang@golang-observability` 技能了解 Prometheus 指标集成和监控
- 参考 `samber/cc-skills-golang@golang-database` 技能了解与缓存加载器配合使用的数据库查询模式
- 参考 `samber/cc-skills@promql-cli` 技能了解通过 CLI 查询 Prometheus 缓存指标
