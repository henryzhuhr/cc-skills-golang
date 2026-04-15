# 通用调试方法论

对于任何 bug，遵循这个系统化流程：

## 第 1 步：理解期望行为与实际行为

在触碰代码之前，清晰表述：

- **应该**发生什么？
- **实际**发生了什么？
- 最近**改变**了什么？

```bash
# 最近改变了什么？
git log --oneline -20
git diff HEAD~5

# 二分查找引入问题的提交
git bisect start
git bisect bad          # 当前提交有问题
git bisect good abc123  # 这个提交是正常的
# git bisect 会带你找到引入问题的提交
```

## 第 2 步：获取完整错误信息

```bash
# 完整构建错误
go build ./... 2>&1

# 详细测试输出
go test ./... -v 2>&1

# 静态分析
go vet ./...

# 运行 linter——参见 golang-linter skill 了解配置方法
golangci-lint run ./...
```

在调试流程早期就运行 `golangci-lint`。它能捕获未检查的错误、可疑构造以及其他许多阅读代码时容易遗漏的问题。参见 `samber/cc-skills-golang@golang-linter` skill 了解配置与使用方法。

## 第 3 步：隔离问题

在深入调查之前缩小范围：

```bash
# 是某个特定测试失败？
go test -run TestSpecificName -v ./pkg/...

# 不用缓存是否失败？
go test -count=1 -run TestSpecificName ./pkg/...

# 是特定包的问题？
go build ./pkg/suspect/...

# 问题不稳定？多次运行
go test -count=10 -run TestSuspect ./pkg/...
```

如果你怀疑缺少测试用例，或者需要在不同条件下测试，编写更多测试。

## 第 4 步：检查外部依赖

有时 bug 不在你的代码中。在深入之前，验证外部组件的行为是否符合预期：

```bash
# 在应用之外复现 API 调用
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

# 检查外部服务是否响应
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

**常见的外部原因：**

- API 契约变更（新增必填字段、响应结构变化、端点弃用）
- 数据库 schema 漂移（缺少列、类型变更、新增约束、未应用迁移）
- 凭据、令牌或证书过期或轮换
- DNS 解析失败或 DNS 缓存过期
- 限流或配额耗尽
- 外部服务降级（响应慢、部分失败、5xx 错误）
- 消息队列满、消费者滞后或再平衡
- 不同环境间行为差异（staging 与 production 配置、功能开关）
- 时钟偏差影响 JWT 验证、缓存 TTL 或定时任务
- TLS/mTLS 配置错误或 CA 证书包不匹配
- 网络策略或防火墙规则变更阻断流量
- 代理或负载均衡器配置错误（错误后端、粘性会话、健康检查）
- 磁盘已满或文件系统只读
- 文件权限变更
- OOM killer 终止了依赖进程（数据库、缓存、sidecar）
- Docker/K8s：错误的镜像标签、缺少环境变量、资源限制、存活探针配置错误
- 第三方 SDK 或库升级带来的行为变更
- 系统间区域设置、时区或编码不一致
- 连接池耗尽（数据库、HTTP、gRPC）
- 上游返回缓存/过期数据
- 网络问题。Webhook 或回调 URL 变更或不可达

## 第 5 步：检查可观测性工具

生产环境调试**必须**从可观测性数据开始。在深入代码之前，检查项目是否使用了可观测性工具——它们通常已经有答案了。在代码库中查找 `prometheus`、`opentelemetry`、`datadog`、`sentry`、`elastic/apm` 的导入或依赖。即使代码中看不到，开发者也可能单独部署了这些工具。

如果信息缺失，**询问用户**他们使用哪些监控和可观测性工具。常见技术栈：

- **Prometheus + Grafana**——检查仪表板中错误率飙升、延迟变化、资源饱和情况。查询示例：

  ```promql
  rate(http_requests_total{status=~"5.."}[5m])           # 错误率
  histogram_quantile(0.99, rate(http_duration_seconds_bucket[5m]))  # p99 延迟
  go_goroutines                                           # goroutine 数量随时间变化
  go_memstats_alloc_bytes                                 # 堆分配
  rate(go_gc_duration_seconds_sum[5m])                    # GC 压力
  ```

- **Datadog**——检查 APM 追踪、错误追踪和基础设施指标。查询示例：

  ```
  avg:trace.http.request.duration{service:myapp} by {resource_name}
  sum:trace.http.request.errors{service:myapp}.as_count()
  avg:runtime.go.num_goroutine{service:myapp}
  ```

- **Sentry**——检查捕获的异常、面包屑和错误分组。Sentry 通常能捕获首次发生的完整堆栈跟踪和上下文。
- **ELK（Elasticsearch + Logstash + Kibana）**——搜索结构化日志中的错误模式：

  ```
  level:error AND service:myapp AND @timestamp:[now-1h TO now]
  ```

- **OpenTelemetry / Jaeger / Zipkin**——检查分布式追踪，查看服务间延迟细分、失败的 span 和传播问题。

如果用户有这些工具的 MCP 服务器（Datadog MCP、Grafana MCP 等），建议用它进行交互式查询。否则，建议通过其 Web UI 或 CLI 手动检查。

## 第 6 步：与正常代码对比

在形成假设之前，找到**正常工作**的类似代码：

- 在代码库中搜索没有该 bug 的类似功能
- **完整**阅读正常工作的参考实现——不要略读
- 列出正常代码与问题代码之间的**每一个差异**
- 检查：依赖是否相同？配置？初始化顺序？错误处理？

通常，当你看到正常版本的不同之处时，bug 就变得显而易见了。

## 第 7 步：形成假设并测试

- 形成**单一的、具体的**假设，带有清晰的推理
- 添加有针对性的日志或聚焦的测试
- 每次只改**一件事**，观察，确认或驳回
- 如果假设错误，**撤销修改**——不要在失败的尝试上叠加修复

## 第 8 步：追踪到根本原因

当症状出现在调用栈深处时，不要在错误出现的地方修复。反向追踪：

1. **找到直接原因**——哪一行 panic 或返回了错误值？
2. **问"谁调用了它？"**——向调用链上游追踪一级
3. **持续追踪**——重复直到找到无效数据**产生**的地方，而不是**被消费**的地方
4. **在源头修复**——修复应该在坏值创建的地方，而不是在导致崩溃的地方

```go
// 示例：handler 中 panic——但 bug 在构造函数中
// ✗ 错误——治标不治本
func (s *Server) Handle(w http.ResponseWriter, r *http.Request) {
    if s.db == nil {  // nil 检查掩盖了真正的 bug
        http.Error(w, "db unavailable", 500)
        return
    }
    // ...
}

// ✓ 正确——从源头修复
func NewServer(db *sql.DB) *Server {
    if db == nil {
        panic("NewServer: db must not be nil")  // 构造时快速失败
    }
    return &Server{db: db}
}
```

当你无法手动追踪时，添加临时的检测代码：

```go
// 在危险操作前记录完整调用链
func suspectFunction(val string) {
    fmt.Fprintf(os.Stderr, "DEBUG suspectFunction: val=%q\n%s\n", val, debug.Stack())
    // ...
}
```

## 第 9 步：修复与验证

- 修复根本原因，而非症状
- 第 1 步中的失败测试现在应该通过
- 运行完整测试套件检查回归

## 第 10 步：纵深防御

修复 bug 之后，问："如何让这类 bug 在结构上不可能发生？"单层的修复可能被不同代码路径或未来重构绕过。在多个层面添加验证：

1. **入口点**——在公共 API 边界拒绝无效输入（`New*` 构造函数、导出函数）
2. **业务逻辑**——在接收数据的内部函数中断言前置条件
3. **运行时守卫**——使用构建标签或环境检查在测试中捕获危险操作（例如拒绝在临时目录之外写入）
4. **可观测性**——添加结构化日志或指标，使同类 bug 再次出现时立即可见

不是每个修复都需要四个层面——根据判断决定。但当 bug 可能导致数据丢失、损坏或安全问题时，多层防御的成本是值得的。

## 卡住时：升级协议

如果修复不起作用：

- **失败尝试 < 3 次：** 回到第 1 步。你误判了根本原因。收集更多证据。
- **失败尝试 >= 3 次：** 停止修复。问题可能是架构性的，而非简单 bug。退后一步，质疑你对系统工作原理的假设。问："设计本身是否合理，还是我在修补一个破损的抽象？"
- **每个修复都引出新问题：** 你在追逐症状，而非根本原因。参见 [SKILL.md](./SKILL.md) 中的红旗信号部分。
