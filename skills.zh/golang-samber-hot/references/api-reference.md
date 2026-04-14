# API 参考

## 构造函数

```go
hot.NewHotCache[K comparable, V any](algorithm hot.EvictionAlgorithm, capacity int) *HotCacheBuilder[K, V]
```

**算法常量：**

| 常量           | 算法                               |
| -------------- | ---------------------------------- |
| `hot.LRU`      | 最近最少使用                       |
| `hot.LFU`      | 最不经常使用                       |
| `hot.TinyLFU`  | 带频率衰减的 TinyLFU               |
| `hot.WTinyLFU` | 加权 TinyLFU（推荐默认）           |
| `hot.S3FIFO`   | 分段小尺寸 FIFO                    |
| `hot.ARC`      | 自适应替换缓存                     |
| `hot.TwoQueue` | 双队列                             |
| `hot.SIEVE`    | SIEVE 驱逐                         |
| `hot.FIFO`     | 先进先出                           |

## Builder 方法

在 `NewHotCache()` 返回的 builder 上调用这些方法，然后用 `.Build()`  finalize。

| 方法 | 描述 |
| --- | --- |
| `WithTTL(ttl time.Duration)` | 所有条目的默认过期时间 |
| `WithJitter(lambda float64, upperBound time.Duration)` | 将 TTL 随机化 +/-lambda（上限为 upperBound），防止惊群效应 |
| `WithJanitor()` | 启动后台 goroutine 驱逐过期条目。与 `WithoutLocking()` 互斥 |
| `WithLoaders(loaders ...Loader[K, V])` | cache miss 时的 loader 函数链。顺序执行；后续 loader 仅接收未映射的键 |
| `WithRevalidation(stale time.Duration, loaders ...Loader[K, V])` | 启用 stale-while-revalidate。TTL 后条目变为 stale 并触发异步刷新。在 `stale` 持续时间后硬过期 |
| `WithRevalidationErrorPolicy(policy)` | `hot.KeepOnError`（保留 stale 值）或 `hot.DropOnError`（刷新失败时丢弃） |
| `WithMissingCache(algorithm, capacity)` | 专用缺失键缓存（独立驱逐） |
| `WithMissingSharedCache()` | 将缺失的键存储在主缓存中 |
| `WithSharding(shards uint64, hasher Hasher[K])` | 拆分为 N 个分片以减少锁竞争。使用 2 的幂 |
| `WithCopyOnRead(fn func(V) V)` | 检索时克隆值，防止外部修改 |
| `WithCopyOnWrite(fn func(V) V)` | 存储时克隆值，捕获快照 |
| `WithPrometheusMetrics(cacheName string)` | 启用 Prometheus 指标收集 |
| `WithEvictionCallback(fn func(K, V))` | 驱逐时的同步回调 |
| `WithoutLocking()` | 禁用互斥锁。仅限单 goroutine 访问。与 `WithJanitor()` 互斥 |
| `WithWarmUp(fn func() (map[K]V, []K, error))` | 构建时预填充缓存。返回值 + 缺失键 + 错误 |
| `WithWarmUpWithTimeout(timeout, fn)` | 与 WarmUp 相同，带超时保护 |
| `Build()` | finalize 并返回 `*HotCache[K, V]` |

## 读操作

| 方法 | 签名 | 行为 |
| --- | --- | --- |
| `Get` | `(key K) (V, bool, error)` | 值、是否找到、加载器错误。miss 时触发加载器 |
| `GetWithLoaders` | `(key K, loaders ...Loader[K, V]) (V, bool, error)` | 每次调用的 loader 覆盖 |
| `GetMany` | `(keys []K) (map[K]V, []K, error)` | 批量获取。返回找到的 map + 缺失键 + 错误 |
| `GetManyWithLoaders` | `(keys []K, loaders ...Loader[K, V]) (map[K]V, []K, error)` | 带 loader 覆盖的批量获取 |
| `MustGet` | `(key K) (V, bool)` | 加载器错误时 panic |
| `MustGetWithLoaders` | `(key K, loaders ...Loader[K, V]) (V, bool)` | 加载器错误时 panic |
| `MustGetMany` | `(keys []K) (map[K]V, []K)` | 错误时 panic |
| `MustGetManyWithLoaders` | `(keys []K, loaders ...Loader[K, V]) (map[K]V, []K)` | 错误时 panic |
| `Peek` | `(key K) (V, bool)` | 无副作用读取：不触发加载器，忽略过期 |
| `PeekMany` | `(keys []K) (map[K]V, []K)` | 批量 peek |
| `Has` | `(key K) bool` | 键存在性检查，不触发加载器 |
| `HasMany` | `(keys []K) map[K]bool` | 批量存在性检查 |
| `Keys` | `() []K` | 所有键和值（不包括缺失条目） |
| `Values` | `() []V` | 所有值 |
| `All` | `() map[K]V` | 键值快照 |
| `Range` | `(fn func(K, V) bool)` | 迭代。返回 false 停止 |
| `Len` | `() int` | 总项数 |
| `Capacity` | `() (int, int)` | 主容量、缺失缓存容量 |
| `Algorithm` | `() (string, string)` | 主算法名称、缺失算法名称 |

## 写操作

| 方法 | 签名 | 描述 |
| --- | --- | --- |
| `Set` | `(key K, value V)` | 使用默认 TTL 设置 |
| `SetWithTTL` | `(key K, value V, ttl time.Duration)` | 使用自定义 TTL 设置 |
| `SetMany` | `(items map[K]V)` | 批量设置，默认 TTL |
| `SetManyWithTTL` | `(items map[K]V, ttl time.Duration)` | 批量设置，自定义 TTL |
| `SetMissing` | `(key K)` | 标记键为不存在。需要 `WithMissingCache()` 或 `WithMissingSharedCache()` |
| `SetMissingWithTTL` | `(key K, ttl time.Duration)` | 标记缺失，自定义 TTL |
| `SetMissingMany` | `(keys []K)` | 批量标记为缺失 |
| `SetMissingManyWithTTL` | `(keys []K, ttl time.Duration)` | 批量标记缺失，自定义 TTL |

## 维护操作

| 方法 | 签名 | 描述 |
| --- | --- | --- |
| `Delete` | `(key K) bool` | 删除单个键。如果存在返回 true |
| `DeleteMany` | `(keys []K) map[K]bool` | 批量删除。返回存在性 map |
| `Purge` | `()` | 清除所有条目 |
| `WarmUp` | `(fn func() (map[K]V, []K, error)) error` | 运行时预填充缓存 |
| `Janitor` | `()` | 启动后台过期清理 |
| `StopJanitor` | `()` | 停止后台清理 goroutine |

## Loader 类型

```go
type Loader[K comparable, V any] func(keys []K) (found map[K]V, err error)
```

**链语义：**

- Loader 按提供顺序依次执行
- 每个 loader 仅接收之前 loader **未映射的键**
- 后续 loader 对同一键的值**覆盖**之前的值
- 任何 loader 错误都会停止链并返回 `(nil, err)`
- 内置 singleflight 去重：对同一键的并发 `Get()` 调用共享一次 loader 调用

## Hasher 类型（用于分片）

```go
type Hasher[K any] func(key K) uint64
```

## Prometheus 集成

`*HotCache` 实现了 `prometheus.Collector`。注册它以暴露指标：

```go
cache := hot.NewHotCache[string, *User](hot.WTinyLFU, 10_000).
    WithPrometheusMetrics("user_cache").
    Build()

prometheus.MustRegister(cache)
```
