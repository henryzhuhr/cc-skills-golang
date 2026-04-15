# 告警

> 关于多窗口 burn-rate SLO 告警和应用指标的 PromQL 模式，参见 [metrics.md](metrics.md)。

## 四大黄金信号

针对真正影响用户的内容告警。Google 的 SRE 书籍定义了四大黄金信号——每个 Go 服务都 SHOULD 具备覆盖这四类信号的告警：

| 信号 | 衡量内容 | 示例指标 | 告警触发条件 |
| --- | --- | --- | --- |
| **Latency** | 响应一个请求所需时间 | `http_request_duration_seconds` (Histogram) | P99 在 5 分钟内 > 2s |
| **Traffic** | 系统承载的请求量 | `http_requests_total` (Counter) | 10 分钟内零请求 |
| **Errors** | 失败请求的速率 | `http_requests_total{status=~"5.."}` (Counter) | 5 分钟内错误率 > 1% |
| **Saturation** | 系统有多接近满载 | `db_connections_active / db_connections_max` | 连接池 5 分钟内饱和度 > 90% |

## Awesome Prometheus Alerts

[awesome-prometheus-alerts](https://samber.github.io/awesome-prometheus-alerts/) 是一个精心整理的 Prometheus 告警规则集合，提供约 500 条可直接使用的规则。对每个数据库、消息代理或基础设施组件，不必都从零手写告警规则；把它作为起点更高效。

### 分类

| 分类 | 规则数 | 覆盖范围 |
| --- | --: | --- |
| **Basic Resource Monitoring** | ~107 | 主机指标、Docker 容器、硬件 |
| **Databases and Brokers** | ~233 | PostgreSQL、MySQL、Redis、MongoDB、Kafka、RabbitMQ 等 |
| **Reverse Proxies and Load Balancers** | ~45 | Nginx、Apache、HAProxy、Traefik |
| **Runtimes** | ~4 | PHP-FPM、JVM、Sidekiq |
| **Orchestrators** | ~74 | Kubernetes、Nomad、Consul、ArgoCD |
| **Network, Security, and Storage** | ~40 | Ceph、MinIO、SSL/TLS、DNS |

### 使用方式

1. **按技术栈浏览**——找到你的数据库、消息代理或基础设施组件
2. **复制告警规则**——每条规则都已经是可直接使用的 YAML 格式 Prometheus 告警规则
3. **调整阈值**——根据你的 SLO 和流量模式调整阈值（`> 0.01`、`> 100` 等）以及 `for:` duration
4. **加入 Prometheus 配置**——粘贴到你的 `prometheus/rules/` 目录中

### 集成示例

Prometheus 会从配置中引用的 YAML 文件加载告警规则。把 awesome-prometheus-alerts 中的规则复制出来后，将它们放入你的 rules 目录：

```yaml
# prometheus/rules/postgresql.yml
groups:
  - name: postgresql
    rules:
      # From awesome-prometheus-alerts — PostgreSQL section
      - alert: PostgresqlDown
        expr: pg_up == 0
        for: 0m
        labels:
          severity: critical
        annotations:
          summary: "PostgreSQL down (instance {{ $labels.instance }})"
          description: "PostgreSQL instance is down.\n  VALUE = {{ $value }}"

      - alert: PostgresqlTooManyConnections
        expr: sum by (instance, datname) (pg_stat_activity_count{datname!~"template.*|postgres"}) > pg_settings_max_connections * 0.8
        for: 2m
        labels:
          severity: warning
        annotations:
          summary: "PostgreSQL too many connections (> 80%) (instance {{ $labels.instance }})"
          description: "PostgreSQL has {{ $value }} connections on {{ $labels.datname }}."
```

```yaml
# prometheus.yml
rule_files:
  - "rules/*.yml"
```

### 新增依赖时的工作流

当你为 Go 服务新增某个基础设施依赖（数据库、缓存、消息代理、反向代理）时：

1. 先在 [awesome-prometheus-alerts](https://samber.github.io/awesome-prometheus-alerts/) 中查找该技术
2. 复制相关告警规则，并按你的环境调整阈值
3. 确认 exporter 已部署（如 `postgres_exporter`、`redis_exporter`）——这些告警依赖 exporter 提供的指标
4. 将规则加入你的 `prometheus/rules/` 目录

## Go Runtime 告警

Prometheus Go client 会自动暴露 runtime 指标。对这些指标设置告警，可以在资源泄漏或 GC 压力影响用户之前发现问题。

```yaml
# prometheus/rules/go-runtime.yml
groups:
  - name: go-runtime
    rules:
      # Goroutine leak — count growing steadily indicates a leak
      # Diagnose: GET /debug/pprof/goroutine?debug=1 to see goroutine stack traces
      - alert: GoroutineLeak
        expr: go_goroutines > 1000
        for: 10m
        labels:
          severity: warning
        annotations:
          summary: "High goroutine count (instance {{ $labels.instance }})"
          description: "Goroutine count is {{ $value }}, possible leak."

      # GC taking too long — P99 GC pause > 100ms degrades tail latency
      - alert: HighGCDuration
        expr: go_gc_duration_seconds{quantile="1"} > 0.1
        for: 5m
        labels:
          severity: warning
        annotations:
          summary: "High GC duration (instance {{ $labels.instance }})"
          description: "Max GC pause is {{ $value }}s. Check heap allocations."

      # Heap growing unbounded — likely a memory leak
      - alert: HighMemoryUsage
        expr: go_memstats_alloc_bytes / go_memstats_sys_bytes > 0.9
        for: 5m
        labels:
          severity: critical
        annotations:
          summary: "High memory usage (instance {{ $labels.instance }})"
          description: "Allocated heap is {{ $value | humanizePercentage }} of system memory."

      # Too many threads — usually caused by blocking syscalls or cgo
      - alert: HighThreadCount
        expr: go_threads > 500
        for: 5m
        labels:
          severity: warning
        annotations:
          summary: "High OS thread count (instance {{ $labels.instance }})"
          description: "Thread count is {{ $value }}. Check for blocking syscalls."
```

## 告警严重级别

使用两个严重级别，把“需要叫醒值班的人”和“明天再看也可以”的告警区分开：

| 严重级别 | 动作 | `for:` duration | 示例 |
| --- | --- | --- | --- |
| **critical** | 呼叫 on-call | 2-5 分钟 | 服务宕机、错误率 > 5%、存在数据丢失风险 |
| **warning** | 创建 ticket | 10-30 分钟 | P99 延迟高、连接池 > 80%、goroutine 泄漏 |

`for:` duration 控制某个条件必须持续为真多久，告警才会触发。较短的 duration 能更快发现事故，但更容易因瞬时尖峰产生误报。较长的 duration 可以降低噪音，但也会延迟响应。

**指南：**

- Critical 告警：`for: 2m` 到 `for: 5m`——快速检测，及时叫醒值班人员
- Warning 告警：`for: 10m` 到 `for: 30m`——确认趋势后再创建 ticket
- 对非二元告警 NEVER 设置 `for: 0m`——一次坏 scrape 就可能触发误报
- 二元告警（服务 up/down）可以使用 `for: 0m` 或 `for: 1m`

## 常见错误

```yaml
# Bad -- irate() is too volatile for alerts, reacts to a single scrape interval
# A brief spike or a single slow request triggers the alert
- alert: HighErrorRate
  expr: irate(http_requests_total{status=~"5.."}[5m]) > 0.01

# Good -- rate() smooths over the full window, reducing false positives
- alert: HighErrorRate
  expr: rate(http_requests_total{status=~"5.."}[5m]) / rate(http_requests_total[5m]) > 0.01
  for: 5m
```

```yaml
# Bad -- no "for:" duration, fires on a single bad scrape
- alert: HighLatency
  expr: histogram_quantile(0.99, rate(http_request_duration_seconds_bucket[5m])) > 2

# Good -- must be true for 5 minutes to fire
- alert: HighLatency
  expr: histogram_quantile(0.99, rate(http_request_duration_seconds_bucket[5m])) > 2
  for: 5m
```

```yaml
# Bad -- alerting on raw gauge without trend analysis (flaps constantly)
- alert: HighQueueDepth
  expr: myapp_queue_messages_pending > 1000

# Good -- alert on sustained growth trend
- alert: HighQueueDepth
  expr: myapp_queue_messages_pending > 1000
  for: 10m
```
