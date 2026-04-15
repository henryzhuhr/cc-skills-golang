# 生产模式

## Stale-While-Revalidate

立即返回 stale 数据，同时在后台刷新。两个时间阈值：

1. **TTL** —— 超过此时间后，条目变为"stale"并通过加载器触发异步后台刷新
2. **Stale 持续时间** —— 超过 TTL + stale 后，条目硬过期并被移除

```go
refreshLoader := func(keys []string) (map[string]*Config, error) {
    return fetchConfigsFromDB(keys)
}

cache := hot.NewHotCache[string, *Config](hot.WTinyLFU, 1_000).
    WithTTL(5 * time.Minute).                              // 5 分钟后变为 stale
    WithRevalidation(1 * time.Minute, refreshLoader).       // 总计 6 分钟后硬过期
    WithRevalidationErrorPolicy(hot.KeepOnError).           // 刷新失败时保留 stale 值
    WithJitter(0.1, 30*time.Second).                        // 分散过期时间
    WithJanitor().
    Build()
defer cache.StopJanitor()
```

**在此配置下 T=0 设置的条目的时间线：**

- T=0 到 T=5min：新鲜 —— 直接返回
- T=5min 到 T=6min：stale —— 立即返回，触发后台刷新
- T>6min：过期 —— 移除，下次 `Get()` 阻塞等待加载器

**错误策略：**

- `hot.KeepOnError` —— 如果后台刷新失败，保留 stale 值直到硬过期
- `hot.DropOnError` —— 如果刷新失败，立即删除该条目

当 stale 数据比没有数据更好时使用 `KeepOnError`（配置缓存、商品目录）。当正确性比可用性更重要时使用 `DropOnError`。

## 分片

将缓存拆分为 N 个独立段以减少高并发下的锁竞争：

```go
cache := hot.NewHotCache[string, *User](hot.WTinyLFU, 100_000).
    WithTTL(5 * time.Minute).
    WithSharding(16, func(key string) uint64 {
        h := fnv.New64a()
        h.Write([]byte(key))
        return h.Sum64()
    }).
    WithJanitor().
    Build()
defer cache.StopJanitor()
```

**大小建议：**

- 使用 2 的幂（4、8、16、32）以获得最佳的哈希分布
- 经验法则：分片数 ~= CPU 核心数，适用于高竞争工作负载
- 每个分片获得 `capacity / shards` 个项
- 过度分片（>64 个分片）会增加开销而没有收益

## 缺失键缓存（负缓存）

防止对源中不存在的键重复调用加载器：

### 专用缺失缓存（推荐）

独立的淘汰算法和容量 —— 提供细粒度控制：

```go
cache := hot.NewHotCache[string, *User](hot.WTinyLFU, 100_000).
    WithTTL(1 * time.Hour).
    WithMissingCache(hot.LFU, 10_000).  // 缺失键的独立 LFU 缓存
    WithLoaders(userLoader).
    WithJanitor().
    Build()
defer cache.StopJanitor()
```

### 共享缺失缓存

缺失条目存储在主缓存中 —— 更简单但占用主缓存容量：

```go
cache := hot.NewHotCache[string, *User](hot.WTinyLFU, 100_000).
    WithTTL(1 * time.Hour).
    WithMissingSharedCache().
    WithLoaders(userLoader).
    WithJanitor().
    Build()
defer cache.StopJanitor()
```

### 手动缺失键标记

```go
// 标记单个键为缺失
cache.SetMissing("nonexistent-user")
cache.SetMissingWithTTL("temp-missing", 5*time.Minute)

// 批量标记缺失
cache.SetMissingMany([]string{"user:404", "user:405"})
```

**重要提示：** `Keys()`、`Values()`、`All()` 排除缺失条目 —— 它们只返回真实值。

## 加载器链

多个加载器按顺序执行，适用于 L1/L2 缓存模式：

```go
redisLoader := func(keys []string) (map[string]*User, error) {
    return redis.MGet(ctx, keys...)
}

dbLoader := func(keys []string) (map[string]*User, error) {
    return db.GetUsersByIDs(ctx, keys)
}

cache := hot.NewHotCache[string, *User](hot.WTinyLFU, 10_000).
    WithTTL(5 * time.Minute).
    WithLoaders(redisLoader, dbLoader).  // 先 Redis，再对剩余键查询 DB
    WithJanitor().
    Build()
defer cache.StopJanitor()
```

**链式行为：**

- 首先使用所有缺失键调用 `redisLoader`
- `dbLoader` 仅对 `redisLoader` 未找到的键调用
- 如果两者都返回同一个键，`dbLoader` 的值胜出（后者覆盖前者）
- 任何错误都会停止链 —— 来自早期加载器的部分结果将被丢弃

## 读时拷贝 / 写时拷贝

当缓存值是可变的（指针、切片、map）时必须使用：

```go
cache := hot.NewHotCache[string, *User](hot.WTinyLFU, 10_000).
    WithTTL(5 * time.Minute).
    WithCopyOnRead(func(u *User) *User {
        copy := *u
        return &copy
    }).
    WithCopyOnWrite(func(u *User) *User {
        copy := *u
        return &copy
    }).
    WithJanitor().
    Build()
defer cache.StopJanitor()
```

- **CopyOnRead** —— 检索时克隆：调用者获得独立副本，修改不影响缓存
- **CopyOnWrite** —— 存储时克隆：缓存持有快照，对外部原始值的修改不会破坏缓存值
- 当调用者并发读写时同时使用两者。当修改方向已知时只使用一个。

## Prometheus 监控

### 设置

```go
cache := hot.NewHotCache[string, *User](hot.WTinyLFU, 10_000).
    WithTTL(5 * time.Minute).
    WithPrometheusMetrics("user_cache").
    WithJanitor().
    Build()
defer cache.StopJanitor()

prometheus.MustRegister(cache)
```

### 关键 PromQL 查询

```promql
# 命中率（目标：>80%）
rate(hot_cache_hit_count{cache="user_cache"}[5m]) /
rate(hot_cache_get_count{cache="user_cache"}[5m])

# 淘汰率（高 = 缓存太小或 TTL 太短）
rate(hot_cache_eviction_count{cache="user_cache"}[5m])

# 缓存大小 vs 容量
hot_cache_len{cache="user_cache"} / hot_cache_capacity{cache="user_cache"}
```

**需要考虑的告警：**

- 命中率在 >5 分钟内降至 70% 以下 —— 缓存可能过小
- 淘汰率激增 —— 工作集超过容量
- 缓存大小接近容量 —— 考虑增加容量或审查 TTL

## 启动时预热

在提供服务流量之前预填充缓存：

```go
cache := hot.NewHotCache[string, *User](hot.WTinyLFU, 10_000).
    WithTTL(1 * time.Hour).
    WithWarmUp(func() (map[string]*User, []string, error) {
        users, err := db.GetFrequentUsers(ctx)
        if err != nil {
            return nil, nil, err
        }
        missingKeys := []string{"deleted-user-1", "deleted-user-2"}
        return users, missingKeys, nil  // 值 + 已知缺失键 + 错误
    }).
    WithJanitor().
    Build()
defer cache.StopJanitor()
```

使用 `WithWarmUpWithTimeout(30*time.Second, fn)` 来限制启动时间。

## 优雅关闭

始终在退出前停止 janitor goroutine：

```go
cache := hot.NewHotCache[string, *User](hot.WTinyLFU, 10_000).
    WithTTL(5 * time.Minute).
    WithJanitor().
    Build()
defer cache.StopJanitor()  // 清理后台 goroutine
```

在具有优雅关闭编排的应用中，在关闭阶段调用 `cache.StopJanitor()`，与其他资源清理一起执行。
