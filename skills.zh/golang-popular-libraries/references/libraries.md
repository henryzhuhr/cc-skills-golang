# 按分类划分的 Go 库

## Web 框架

**Gin**（<https://github.com/gin-gonic/gin>）高性能 HTTP Web 框架，API 极简。性能比某些替代方案快达 40 倍。非常适合构建 REST API 和微服务。

**Echo**（<https://github.com/labstack/echo>）极简、可扩展的 Web 框架。干净的中间件系统，性能出色。适用于 REST API 和传统 Web 应用。

**Fiber**（<https://github.com/gofiber/fiber>）灵感来自 Express.js 的 Web 框架，基于 Fasthttp 构建。速度极快，Node.js 开发者迁移到 Go 时很容易上手。

**Chi**（<https://github.com/go-chi/chi>）轻量级、惯用的路由器，与 net/http 组合良好。依赖极少，非常适合小型项目。

## HTTP 客户端

**Resty**（<https://github.com/go-resty/resty>）简洁的 HTTP 和 REST 客户端。灵感来自 Ruby 的 rest-client。非常适合 API 调用，支持重试。

**Req**（<https://github.com/imroc/req>）简洁的 Go HTTP 客户端，具有"黑魔法"——更少的代码，更高的效率。为常见操作提供干净的 API。

## ORM 和数据库

**GORM**（<https://github.com/go-gorm/gorm>）功能完整的 ORM 库。对开发者友好，支持关联、钩子、自动迁移。最受欢迎的 Go ORM。

**SQLx**（<https://github.com/jmoiron/sqlx>）对 database/sql 的扩展，在保持功能强大的同时提供便利。类型安全、高性能的查询助手。

**Ent**（<https://github.com/ent/ent>）Go 的实体框架。代码生成、类型安全的 ORM，对复杂查询和图遍历提供出色支持。

**Sqlc**（<https://github.com/sqlc-dev/sqlc>）从 SQL 生成类型安全的 Go 代码。无运行时反射，编译器检查查询。

## 数据库驱动

**go-sql-driver/mysql**（<https://github.com/go-sql-driver/mysql>）Go database/sql 包的 MySQL 驱动。由 Go 团队维护，可靠且高性能。

**lib/pq**（<https://github.com/lib/pq>）纯 Go PostgreSQL 驱动。Go 中 PostgreSQL 的黄金标准。

**pgx**（<https://github.com/jackc/pgx>）具有高级功能的 PostgreSQL 驱动。比 lib/pq 更快，支持所有 PostgreSQL 类型。

**redis-go**（<https://github.com/redis/go-redis>）Go 的 Redis 客户端。支持集群、现代 Redis 特性，维护良好。

**mongo-go-driver**（<https://github.com/mongodb/mongo-go-driver>）官方 MongoDB Go 驱动。支持异步操作、事务处理（新版本中）。

## 测试

**Testify**（<https://github.com/stretchr/testify>）testing 包的神圣扩展。断言、模拟、套件测试。Go 测试必备。

**gomock**（<https://github.com/uber-go/mock>）Go 接口的模拟框架。广泛使用，与 testing 包集成良好。

**go-sqlmock**（<https://github.com/DATA-DOG/go-sqlmock>）用于测试数据库操作的 SQL 模拟驱动。无需真实数据库即可测试数据库代码。

**testcontainers-go**（<https://golang.testcontainers.org>）在 Docker 容器中使用真实依赖进行集成测试。快速启动数据库、消息队列等。

**httptest**（标准库）测试 HTTP 服务器/客户端。Go 内置，无需外部依赖。

## 命令行和配置

**Cobra**（<https://github.com/spf13/cobra>）现代 Go CLI 应用的命令行工具。强大的子命令系统、标志、自动生成的文档。CLI 的行业标准。

**Viper**（<https://github.com/spf13/viper>）带獠牙的 Go 配置工具。与 Cobra 配合使用，支持多种格式（JSON、YAML、TOML、环境变量）。

**urfave/cli**（<https://github.com/urfave/cli>）简洁、快速、有趣的构建命令行应用的包。Cobra 的替代方案。

**Koanf**（<https://github.com/knadh/koanf>）轻量级、可扩展的读取配置库。支持 JSON、YAML、TOML、环境变量、命令行。

**env**（来自 <https://github.com/caarlos0/env>）将环境变量解析为 Go 结构体，支持默认值。简洁、类型安全、无需结构体标签。

## 日志

**Zap**（<https://github.com/uber-go/zap>）快速、结构化、分级的日志。Uber 的生产级日志，热路径零分配。

**Zerolog**（<https://github.com/rs/zerolog>）零分配 JSON 日志。非常快，API 简洁，支持分级日志。

**Logrus**（<https://github.com/sirupsen/logrus>）Go 的结构化日志。成熟、广泛使用、插件架构。注意：已被结构化日志方案取代。

## 验证

**validator**（<https://github.com/go-playground/validator>）Go 结构体验证。基于标签、广泛的验证器、跨字段验证。

**ozzo-validation**（<https://github.com/go-ozzo/ozzo-validation>）快速验证库。结构体验证的现代替代方案。

## JSON 处理

**jsoniter**（<https://github.com/json-iterator/go>）高性能、100% 兼容的 encoding/json 替代。更快的 JSON 解析。

## 认证和授权

**Casbin**（<https://github.com/casbin/casbin>）支持 ACL、RBAC、ABAC 的授权库。基于策略的访问控制。

**JWT**（<https://github.com/golang-jwt/jwt>）Go 的 JSON Web Token 实现。功能完整、广泛使用。

## 缓存

**Ristretto**（<https://github.com/dgraph-io/ristretto>）高性能内存受限的 Go 缓存。

**BigCache**（<https://github.com/allegro/bigcache>）高效 GB 级键/值缓存。分片设计，针对高吞吐量优化。

**go-cache**（<https://github.com/patrickmn/go-cache>）带过期功能的内存键值存储。线程安全，API 简洁。

## 限流

**Tollbooth**（<https://github.com/ulule/limiter>）限流 HTTP 中间件。简单、基于频率的限流，易于使用。

**golang.org/x/time/rate**（<https://golang.org/x/time/rate>）标准库限流器。令牌桶算法，维护良好。

## 并发和 Goroutine

**Watermill**（<https://github.com/ThreeDotsLabs/watermill>）Go 的事件驱动框架。消息流、事件溯源、CQRS 模式。

**ro**（<https://github.com/samber/ro>）Go 的反应式编程。事件驱动流，带有数据流转换操作符。

## 消息

**franz-go**（<https://github.com/twmb/franz-go>）Go 的 Kafka 客户端。现代、高性能、功能完整的客户端，文档和社区支持出色。

**amqp091-go**（<https://github.com/rabbitmq/amqp091-go>）官方 RabbitMQ Go 客户端。由 RabbitMQ 团队维护，支持 AMQP 0.9.1 协议。

**NATS.go**（<https://github.com/nats-io/nats.go>）NATS 消息系统客户端。简洁、安全、高性能通信。

**Temporal Go SDK**（<https://github.com/temporalio/sdk-go>）用于构建可靠异步应用的持久执行框架。工作流、活动处理和长时间运行的进程。

**DBOS**（<https://github.com/dbos-inc/dbos-transact-golang>）Go 应用后端框架，具有持久执行能力，基于 PostgreSQL 构建。

## 类型和数据结构

**gods**（<https://github.com/emirpasic/gods>）Go 数据结构——集合、列表、栈、Map、树、队列等。

**bloom**（<https://github.com/bits-and-blooms/bloom>）布隆过滤器实现。内存高效的集合成员资格测试。

**hyperloglog**（<https://github.com/clarkduvall/hyperloglog>）Go 的 HyperLogLog 实现。大数据集的高效基数估算。

**Carbon**（<https://github.com/uniplaces/carbon>）简洁的语义化时间库。时间解析、格式化、操作。

**google/uuid**（<https://github.com/google/uuid>）生成和解析 UUID。官方 Google 库，符合 RFC 4122。

## 数据库 Schema 迁移

**golang-migrate**（<https://github.com/golang-migrate/migrate>）数据库迁移工具。支持多种数据库，Schema 版本控制。

**goose**（<https://github.com/pressly/goose>）数据库迁移工具。支持 SQL 或 Go 迁移，支持多种数据库。

## WebSockets

**gorilla/websocket**（<https://github.com/gorilla/websocket>）Go 的 WebSocket 包。成熟、广泛使用，Gorilla 工具集的一部分。

## gRPC

**grpc-go**（<https://github.com/grpc/grpc-go>）gRPC 的 Go 语言实现。Google 的基于 HTTP/2 的 RPC 框架。

## GraphQL

**gqlgen**（<https://github.com/99designs/gqlgen>）基于 go generate 的 GraphQL 服务端库。类型安全、Schema 优先、代码生成。

**graphql-go**（<https://github.com/graphql-go/graphql>）Go 的 GraphQL 实现。查询执行、Schema 解析。

## 文件监控

**fsnotify**（<https://github.com/fsnotify/fsnotify>）跨平台文件系统监控。高效监控文件变更。

## 重试逻辑

**avast/retry-go**（<https://github.com/avast/retry-go>）Go 的重试机制，支持指数退避。简洁、可配置。

## 错误处理

**pkg/errors**（<https://github.com/pkg/errors>）Go 的错误处理原语。堆栈跟踪、错误包装、错误链。

**oops**（<https://github.com/samber/oops>）带有堆栈跟踪、提示和上下文的错误处理库。丰富的错误包装和类型安全的错误链。

## 指标和监控

**prometheus/client_golang**（<https://github.com/prometheus/client_golang>）Prometheus Go 埋点库。指标、直方图、计数器、仪表盘。

**opentelemetry-go**（<https://github.com/open-telemetry/opentelemetry-go>）OpenTelemetry Go API 和 SDK。分布式追踪、指标、日志。

## API 文档

**swag**（<https://github.com/swaggo/swag>）从 Go 代码注解自动生成 OpenAPI/Swagger 规范。解析处理函数上基于注释的注解（`@Summary`、`@Param`、`@Success`、`@Router` 等），生成 `swagger.json`/`swagger.yaml`。与 Gin（`gin-swagger`）、Echo（`echo-swagger`）、Fiber（`fiber-swagger`）、Chi 和 net/http 集成。支持 Swagger 2.0 和 OpenAPI 3.x 输出。

## 依赖注入

**do**（<https://github.com/samber/do>）Go 的依赖注入库。简洁的运行时 DI，支持服务定位器模式和健康检查。

**Wire**（<https://github.com/google/wire>）Go 的代码生成式依赖注入。编译时依赖注入，无反射。

**Dig**（<https://github.com/uber-go/dig>）Go 的依赖注入容器。运行时 DI，支持生命周期管理。

**Fx**（<https://github.com/uber-go/fx>）Go 的应用框架。基于 Dig 构建，提供生命周期管理、依赖注入和可观测性。

## 函数式编程和工具

**lo**（<https://github.com/samber/lo>）基于泛型的 Go 辅助库。切片、map 和元组操作，函数式编程风格。

**mo**（<https://github.com/samber/mo>）Go 的 Monad 和函数式编程辅助。Option、Either、Try 及其他函数式模式。

## Excel 和电子表格

**Excelize**（<https://github.com/qax-os/excelize>）用于读写 Excel 文件（XLSX）的 Go 库。支持格式化、图表和复杂的电子表格操作。
