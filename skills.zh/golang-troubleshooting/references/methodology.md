# 通用调试方法论

对于任何 bug，遵循这个系统化流程：

## 第 1 步：理解期望与实际

在触碰代码之前，清晰地阐明：

- **应该**发生什么？
- **实际**发生了什么？
- 最近**改变**了什么？

```bash
# 最近改变了什么？
git log --oneline -20
git diff HEAD~5

# 二分查找导致问题的提交
git bisect start
git bisect bad          # 当前提交有问题
git bisect good abc123  # 这个提交是正常的
# git bisect 会带你走到导致问题的提交
```

## 第 2 步：获取完整错误

```bash
# 完整构建错误
go build ./... 2>&1

# 详细测试输出
go test ./... -v 2>&1

# 静态分析
go vet ./...

# 运行 linter — 配置参考 golang-linter 技能
golangci-lint run ./...
```

在调试工作流早期运行 `golangci-lint`。它能捕获未检查的错误、可疑结构，以及许多通过阅读代码容易遗漏的问题。参考 `samber/cc-skills-golang@golang-linter` 技能获取配置和使用方法。

## 第 3 步：隔离问题

在深入调查之前缩小范围：

```bash
# 单个测试是否失败？
go test -run TestSpecificName -v ./pkg/...

# 不使用缓存是否失败？
go test -count=1 -run TestSpecificName ./pkg/...

# 是否是特定包的问题？
go build ./pkg/suspect/...

# 是否不稳定？多次运行
go test -count=10 -run TestSuspect ./pkg/...
```

如果你怀疑缺少测试用例或需要在不同条件下测试某件事，编写更多测试。

## 第 4 步：检查外部依赖

有时 bug 不在你的代码中。在深入之前，验证外部组件的行为是否符合预期：

```bash
# 在你的应用之外复现 API 调用
curl -v -X POST https://api.example.com/endpoint \
  -H "Content-Type: application/json" \
  -d '{"key": "value"}'

# 直接检查数据库内容
psql -h localhost -U myuser -d mydb -c "SELECT * FROM orders WHERE id = 123"
# 或：mysql、mongosh、redis-cli 等
# 或使用数据库 MCP 服务器进行交互式查询

# 测试连通性和 DNS 解析
dig api.example.com
nc -zv api.example.com 443

# 检查外部服务是否有响应
curl -o /dev/null -s -w "HTTP %{http_code} in %{time_total}s\n" https://api.example.com/health

# 检查消息队列状态
rabbitmqctl list_queues
# 或：kafka-console-consumer、redis-cli LLEN 等

# 检查证书有效性
openssl s_client -connect api.example.com:443 -brief

# 验证环境变量和配置
env | grep DATABASE
env | grep API_KEY
```

**常见外部原因：**

- API 契约变更（新增必填字段、不同的响应结构、废弃的端点）
- 数据库 schema 漂移（缺少列、类型变更、新约束、未应用迁移）
- 过期或轮换的凭证、token 或证书
- DNS 解析失败或 DNS 缓存过期
- 速率限制或配额耗尽
- 外部服务降级（响应慢、部分失败、5xx 错误）
- 消息队列已满、消费滞后或重新平衡
- 环境之间的行为差异（staging 与 production 配置、功能开关）
- 时钟偏差影响 JWT 验证、缓存 TTL 或定时任务
- TLS/mTLS 配置错误或 CA bundle 不匹配
- 网络策略或防火墙规则变更阻止流量
- 代理或负载均衡器配置错误（错误的后端、粘性会话、健康检查）
- 磁盘已满或只读文件系统
- 文件权限变更
- OOM killer 终止了依赖进程（数据库、缓存、sidecar）
- Docker/K8s：错误的镜像标签、缺少环境变量、资源限制、存活探针配置错误
- 第三方 SDK 或库升级带来破坏性行为变更
- 系统之间的 locale、时区或编码不匹配
- 连接池耗尽（数据库、HTTP、gRPC）
- 上游返回缓存/过期数据
- 网络问题。Webhook 或回调 URL 变更或不可达

## 第 5 步：检查可观测性工具

生产调试**必须**从可观测性数据开始。在深入代码之前，检查项目是否使用了可观测性工具 — 它们通常已经有了答案。在代码库中查找导入或依赖，如 `prometheus`、`opentelemetry`、`datadog`、`sentry`、`elastic/apm`。即使你在代码中没看到它们，开发者可能已经单独部署了。

如果缺少这些信息，**询问用户**他们使用了哪些监控和可观测性工具。常见技术栈：

- **Prometheus + Grafana** — 检查仪表盘中错误率飙升、延迟变更、资源饱和情况。查询示例：

  ```promql
  rate(http_requests_total{status=~"5.."}[5m])           # 错误率
  histogram_quantile(0.99, rate(http_duration_seconds_bucket[5m]))  # p99 延迟
  go_goroutines                                           # goroutine 数量随时间变化
  go_memstats_alloc_bytes                                 # 堆分配
  rate(go_gc_duration_seconds_sum[5m])                    # GC 压力
  ```

- **Datadog** — 检查 APM 追踪、错误追踪和基础设施指标。查询示例：

  ```
  avg:trace.http.request.duration{service:myapp} by {resource_name}
  sum:trace.http.request.errors{service:myapp}.as_count()
  avg:runtime.go.num_goroutine{service:myapp}
  ```

- **Sentry** — 检查捕获的异常、面包屑和错误分组。Sentry 通常捕获首次出现的完整堆栈追踪和上下文。
- **ELK（Elasticsearch + Logstash + Kibana）** — 搜索结构化日志中的错误模式：

  ```
  level:error AND service:myapp AND @timestamp:[now-1h TO now]
  ```

- **OpenTelemetry / Jaeger / Zipkin** — 检查分布式追踪中跨服务的延迟分解、失败的 span 和传播问题。

如果用户有这些工具的 MCP 服务器（Datadog MCP、Grafana MCP 等），建议使用它进行交互式查询。否则，建议通过其 Web UI 或 CLI 手动检查。

## 第 6 步：与正常代码对比

在形成假设之前，找到**正常工作的**相似代码：

- 在代码库中搜索没有该 bug 的类似功能
- **完整地**阅读正常工作的参考实现 — 不要略读
- 列出正常工作代码与出问题代码之间的**每一个差异**
- 检查：依赖是否相同？配置？初始化顺序？错误处理？

通常当你看到正常版本做了什么不同的事情时，bug 就变得显而易见。

## 第 7 步：形成假设并测试

- 形成一个**单一的、具体的**假设，附带清晰的推理
- 添加有针对性的日志或聚焦的测试
- 改**一件事**，观察，确认或拒绝
- 如果假设错误，**回退变更** — 不要在失败的尝试上堆叠修复

## 第 8 步：追踪到根本原因

当症状出现在调用栈深处时，不要在错误暴露的地方修复。向后追踪：

1. **找到直接原因** — 哪一行 panic 或返回了错误的值？
2. **问「谁调用了这个？」** — 在调用链上向上一层追踪
3. **持续追踪** — 重复直到你找到无效数据**产生**的地方，而非**消费**的地方
4. **在源头修复** — 修复应该放在创建错误值的地方，而非导致崩溃的地方

```go
// 示例：handler 中 panic — 但 bug 在构造函数中
// 错误 — 在症状处修复
func (s *Server) Handle(w http.ResponseWriter, r *http.Request) {
    if s.db == nil {  // nil 检查掩盖了真正的 bug
        http.Error(w, "db unavailable", 500)
        return
    }
    // ...
}

// 正确 — 在源头修复
func NewServer(db *sql.DB) *Server {
    if db == nil {
        panic("NewServer: db must not be nil")  // 在构造时快速失败
    }
    return &Server{db: db}
}
```

当你无法手动追踪时，添加临时检测：

```go
// 在危险操作之前记录完整调用链
func suspectFunction(val string) {
    fmt.Fprintf(os.Stderr, "DEBUG suspectFunction: val=%q\n%s\n", val, debug.Stack())
    // ...
}
```

## 第 9 步：修复并验证

- 修复根本原因，而非症状
- 第 1 步中的失败测试现在应该通过
- 运行完整测试套件检查回归

## 第 10 步：纵深防御

修复 bug 之后，问：「我如何使这类 bug 在结构上不可能发生？」单层的一处修复可能被不同的代码路径或将来的重构绕过。在多个层添加验证：

1. **入口点** — 在公开 API 边界拒绝无效输入（`New*` 构造函数、导出函数）
2. **业务逻辑** — 在接收数据的内部函数中断言前置条件
3. **运行时守卫** — 使用构建标签或环境检查在测试中捕获危险操作（例如，拒绝在临时目录外写入）
4. **可观测性** — 添加结构化日志或指标，以便同一类 bug 再次出现时立即可见

不是每个修复都需要所有四层 — 使用判断力。但当 bug 可能导致数据丢失、损坏或安全问题时，多层防御值得付出成本。

## 当你卡住了：升级协议

如果你的修复不起作用：

- **< 3 次失败尝试：** 回到第 1 步。你错误识别了根本原因。收集更多证据。
- **>= 3 次失败尝试：** 停止修复。问题很可能是架构性的，而非简单 bug。退一步，质疑你对系统如何工作的假设。问：「设计从根本上是否合理，还是我在修补一个破碎的抽象？」
- **每个修复都引出新问题：** 你在追逐症状，而非根本原因。参考 [SKILL.md](./SKILL.md) 中的红旗信号部分。
