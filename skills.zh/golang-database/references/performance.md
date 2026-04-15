# 数据库性能

## 连接池容量规划

### 配置

```go
db, err := sqlx.Connect("postgres", dsn)
if err != nil {
    return fmt.Errorf("connecting to database: %w", err)
}

db.SetMaxOpenConns(25)                 // 总连接数（与数据库容量匹配）
db.SetMaxIdleConns(10)                 // 保持连接预热，减少握手开销
db.SetConnMaxLifetime(5 * time.Minute) // 回收连接（DNS 变更、服务器重启）
db.SetConnMaxIdleTime(1 * time.Minute) // 将空闲连接释放回池中
```

| 设置 | 太低 | 太高 |
| --- | --- | --- |
| `MaxOpenConns` | 请求排队等待连接 | 数据库过载、上下文切换增多 |
| `MaxIdleConns` | 冷连接、查询变慢 | 持有空闲连接浪费内存 |
| `ConnMaxLifetime` | 频繁重连开销 | 故障切换后连接过旧 |
| `ConnMaxIdleTime` | 与 `MaxIdleConns` 太低类似 | 空闲连接占用服务器内存 |

### 监控

在生产环境中检查连接池统计信息，检测是否耗尽：

```go
stats := db.Stats()
slog.Info("db pool",
    "open", stats.OpenConnections,
    "in_use", stats.InUse,
    "idle", stats.Idle,
    "wait_count", stats.WaitCount,        // 等待连接的总次数
    "wait_duration", stats.WaitDuration,  // 总等待时间
)
```

如果 `WaitCount` 持续上升，就增加 `MaxOpenConns` 或优化慢查询。

### Prometheus 指标

使用自定义 Prometheus collector 按需导出连接池指标（可自动扩展到多个连接池）：

```go
type DBCollector struct {
    pools map[string]*sqlx.DB
}

func NewDBCollector(pools map[string]*sqlx.DB) *DBCollector {
    return &DBCollector{pools: pools}
}

func (c *DBCollector) Describe(ch chan<- *prometheus.Desc) {
    ch <- prometheus.NewDesc("db_open_connections", "Number of open connections", []string{"pool"}, nil)
    ch <- prometheus.NewDesc("db_in_use_connections", "Connections currently in use", []string{"pool"}, nil)
    ch <- prometheus.NewDesc("db_idle_connections", "Idle connections in pool", []string{"pool"}, nil)
    ch <- prometheus.NewDesc("db_total_latency_seconds", "Total latency for a connection", []string{"pool"}, nil)
}

func (c *DBCollector) Collect(ch chan<- prometheus.Metric) {
    for poolName, db := range c.pools {
        stats := db.Stats()

        ch <- prometheus.MustNewConstMetric(
            prometheus.NewDesc("db_open_connections", "Number of open connections", []string{"pool"}, nil),
            prometheus.GaugeValue, float64(stats.OpenConnections), poolName)

        ch <- prometheus.MustNewConstMetric(
            prometheus.NewDesc("db_in_use_connections", "Connections currently in use", []string{"pool"}, nil),
            prometheus.GaugeValue, float64(stats.InUse), poolName)

        ch <- prometheus.MustNewConstMetric(
            prometheus.NewDesc("db_idle_connections", "Idle connections in pool", []string{"pool"}, nil),
            prometheus.GaugeValue, float64(stats.Idle), poolName)

        ch <- prometheus.MustNewConstMetric(
            prometheus.NewDesc("db_total_latency_seconds", "Total latency for a connection", []string{"pool"}, nil),
            prometheus.CounterValue, float64(stats.LatencyCount), poolName)
    }
}

func init() {
    pools := map[string]*sqlx.DB{
        "primary": mainDB,
        "replica": replicaDB,
    }
    prometheus.MustRegister(NewDBCollector(pools))
}
```

**collector 的优势：**

- 指标在 scrape 时按需收集（没有后台 goroutine）
- 始终返回当前状态（scrape 之间不会陈旧）
- 可自动扩展到多个连接池
- 内存占用更低（内存中没有指标状态）

**告警阈值：**

- 连接数接近 `MaxOpenConns` → 有请求排队风险
- `WaitCount` 持续上升 → 连接池已耗尽，应增加 `MaxOpenConns`
- 空闲连接过多 → 减少 `MaxIdleConns` 或缩短 `ConnMaxIdleTime`

## 批处理

避免两种极端：

- **一行一行处理** - 对 N 行产生 N 次往返，极慢
- **一次性巨型批次** - 锁表、消耗内存、可能超时并阻塞其他查询

### 理想区间：每批 100–1,000 行

根据行大小和数据库负载调整。行越大，批次越小。

### 使用 sqlx 批量插入

```go
func insertUsersBatch(ctx context.Context, db *sqlx.DB, users []User) error {
    const batchSize = 500
    for i := 0; i < len(users); i += batchSize {
        end := min(i+batchSize, len(users))
        batch := users[i:end]

        _, err := db.NamedExecContext(ctx, `INSERT INTO users (name, email) VALUES (:name, :email)`, batch)
        if err != nil {
            return fmt.Errorf("inserting users batch %d-%d: %w", i, end, err)
        }
    }
    return nil
}
```

### 使用 pgx 的批量插入（PostgreSQL COPY 协议）

在 PostgreSQL 上追求最高吞吐量时，使用 `pgx.CopyFrom`，它使用二进制 COPY 协议 - 比多行 `INSERT` 快得多：

```go
rows := make([][]any, len(users))
for i, u := range users {
    rows[i] = []any{u.Name, u.Email}
}
_, err := pool.CopyFrom(ctx,
    pgx.Identifier{"users"},
    []string{"name", "email"},
    pgx.CopyFromRows(rows),
)
```

### 基于游标的分页（避免 OFFSET）

对于读取大数据集，请使用基于游标的分页，而不是 `OFFSET`。`OFFSET` 会重新扫描被跳过的行，分页越深越慢：

```go
// ✗ 差 — OFFSET 会重新扫描行，O(offset + limit)
SELECT * FROM events ORDER BY created_at LIMIT 100 OFFSET 10000

// ✓ 好 — 基于游标，深度无关，始终是 O(limit)
SELECT * FROM events WHERE created_at > $1 ORDER BY created_at LIMIT 100
```

## 索引策略

**绝不要自己创建或删除索引。** 索引变更会影响生产查询性能和写入吞吐量。始终先提示开发者，由他们自行决定。

### 使用 SQL MCP 检查现有索引

当可用 SQL MCP 工具时，在建议新索引前先查询数据库，检查现有索引：

```sql
-- PostgreSQL：列出表上的索引
SELECT indexname, indexdef
FROM pg_indexes
WHERE tablename = 'users';

-- 检查未使用的索引（扫描计数相对写入次数很低）
SELECT schemaname, relname, indexrelname, idx_scan, idx_tup_read
FROM pg_stat_user_indexes
WHERE idx_scan < 10
ORDER BY idx_scan;
```

### 什么时候建议添加索引

- 外键列（PostgreSQL 不会自动为外键建索引）
- 经常用于 `WHERE`、`JOIN` 或 `ORDER BY` 的列
- 多列查询的复合索引（左侧最前列选择性最高）
- 过滤查询的部分索引（`WHERE active = true`）

### 什么时候建议删除索引

- `idx_scan` 次数几乎为零的索引（没人使用）
- 重复索引（列和顺序完全相同）
- 写入密集表上的索引，它们会拖慢 `INSERT`/`UPDATE`/`DELETE`
- 过宽的复合索引，而更窄的索引就够用

始终把发现作为带数据的建议来呈现（扫描计数、表大小），不要自己执行 DDL。

## 查询性能提示

- **优化前先用 `EXPLAIN ANALYZE`** - 测量，不要猜
- **显式列出字段** - 避免 `SELECT *`，它会提取不必要的数据，并在模式变更时破坏结构体扫描
- **分页时使用 `LIMIT`**，并始终配合 `ORDER BY`
- **存在性检查优先使用 `EXISTS` 而不是 `COUNT`** - `EXISTS` 会在找到第一个匹配时停止
- **避免 N+1 查询** - 用 `JOIN` 或批量 `WHERE id IN (...)`，不要在循环里逐个查询
- **建议改进，不要执行改进** - 性能变更（索引、查询改写、配置）需要基于生产数据和工作负载模式的人类审查

批处理应使用每批 100–1,000 行 - 根据行大小和数据库负载调整。对于大数据集，基于游标的分页必须取代 `OFFSET` - 游标列必须根据真实索引选择（例如 `created_at`、`user_id`）。绝不要盲目创建索引 - 检查现有索引、用 `EXPLAIN ANALYZE` 度量，并把发现作为建议呈现。N+1 查询必须消除 - 使用 `JOIN` 或批量 `WHERE id IN (...)`。

→ 参见 `samber/cc-skills-golang@golang-observability` 技能，了解数据库指标和查询监控。→ 参见 `samber/cc-skills@promql-cli` 技能，了解如何通过 CLI 查询连接池指标（`db_open_connections`、`db_in_use_connections`、`db_idle_connections`）。
