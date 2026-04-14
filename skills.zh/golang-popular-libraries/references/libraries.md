<!-- markdownlint-disable ol-prefix -->

# 按类别分类的 Go 顶级库

## Web 框架

**Gin**（<https://github.com/gin-gonic/gin>）高性能 HTTP Web 框架，具有极简 API。比某些替代方案快达 40 倍。非常适合构建 REST API 和微服务。

**Echo**（<https://github.com/labstack/echo>）极简、可扩展的 Web 框架。干净的中间件系统，出色的性能。适用于 REST API 和传统 Web 应用。

**Fiber**（<https://github.com/gofiber/fiber>）受 Express.js 启发的 Web 框架，基于 Fasthttp 构建。非常快，对于从 Node.js 转向 Go 的开发者来说很容易上手。

**Chi**（<https://github.com/go-chi/chi>）轻量级、惯用的路由器，与 net/http 组合良好。依赖最少，非常适合小型项目。

## HTTP 客户端

**Resty**（<https://github.com/go-resty/resty>）简单 Go HTTP 和 REST 客户端。灵感来自 Ruby 的 rest-client。带有重试支持，非常适合 API 消费。

**Req**（<https://github.com/imroc/req>）简单的 Go HTTP 客户端，带有"黑魔法"——更少的代码，更高的效率。常见操作的简洁 API。

## ORM 与数据库

**GORM**（<https://github.com/go-gorm/gorm>）功能完整的 ORM 库。开发者友好，支持关联、钩子、自动迁移。最流行的 Go ORM。

**SQLx**（<https://github.com/jmoiron/sqlx>）database/sql 的扩展，在保持强大功能的同时提供便利。类型安全、高性能的查询工具。

**Ent**（<https://github.com/ent/ent>）Go 的实体框架。代码生成、类型安全的 ORM，对复杂查询和图遍历有出色支持。

**Sqlc**（<https://github.com/sqlc-dev/sqlc>）从 SQL 生成类型安全的 Go 代码。无运行时反射，编译器检查的查询。

## 数据库驱动

**go-sql-driver/mysql**（<https://github.com/go-sql-driver/mysql>）Go database/sql 包的 MySQL 驱动。由 Go 团队维护，可靠且高性能。

**lib/pq**（<https://github.com/lib/pq>）纯 Go PostgreSQL 驱动。Go 中 PostgreSQL 的黄金标准。

**pgx**（<https://github.com/jackc/pgx>）具有高级功能的 PostgreSQL 驱动。比 lib/pq 更快，支持所有 PostgreSQL 类型。

**redis-go**（<https://github.com/redis/go-redis>）Go 的 Redis 客户端。集群支持、现代 Redis 功能、维护良好。

**mongo-go-driver**（<https://github.com/mongodb/mongo-go-driver>）Go 的官方 MongoDB 驱动。支持异步操作、事务（在较新版本中）。

## 测试

**Testify**（<https://github.com/stretchr/testify>）testing 包的神圣扩展。断言、mock、套件测试。Go 测试必备。

**gomock**（<https://github.com/uber-go/mock>）Go 接口的 mock 框架。广泛使用，与 testing 包集成良好。

**go-sqlmock**（<https://github.com/DATA-DOG/go-sqlmock>）用于测试数据库操作的 SQL mock 驱动。无需真实数据库即可测试数据库代码。

**testcontainers-go**（<https://golang.testcontainers.org>）在 Docker 容器中使用真实依赖进行集成测试。启动数据库、消息队列等。

**httptest**（标准库）测试 HTTP 服务器/客户端。内置于 Go，无需外部依赖。

## 命令行和配置

**Cobra**（<https://github.com/spf13/cobra>）现代 Go CLI 应用的指挥官。强大的子命令系统、标志、自动生成的文档。CLI 的行业标准。

**Viper**（<https://github.com/spf13/viper>）带獠牙的 Go 配置。与 Cobra 配合使用，支持多种格式（JSON、YAML、TOML、环境变量）。

**urfave/cli**（<https://github.com/urfave/cli>）用于构建命令行应用的简单、快速、有趣的包。Cobra 的替代方案。

**Koanf**（<https://github.com/knadh/koanf>）轻量级、可扩展的配置读取库。支持 JSON、YAML、TOML、环境变量、命令行。

**env**（来自 <https://github.com/caarlos0/env>）将环境变量解析为带默认值的 Go 结构体。简单、类型安全、无需结构体标签。

## 日志

**Zap**（<https://github.com/uber-go/zap>）快速、结构化、分级的日志。Uber 的生产日志记录器，热路径中零分配。

**Zerolog**（<https://github.com/rs/zerolog>）零分配 JSON 日志。非常快，简单的 API，分级日志。

**Logrus**（<https://github.com/sirupsen/logrus>）Go 的结构化日志。成熟、广泛使用、插件架构。注意：已被结构化日志取代。

## 验证

**validator**（<https://github.com/go-playground/validator>）Go 结构体验证。基于标签的、广泛的验证器、跨字段验证。

**ozzo-validation**（<https://github.com/go-ozzo/ozzo-validation>）快速验证库。结构体验证的现代替代方案。

## JSON 处理

**jsoniter**（<https://github.com/json-iterator/go>）高性能 100% 兼容的 encoding/json 直接替代品。更快的 JSON 解析。

## 认证与授权

**Casbin**（<https://github.com/casbin/casbin>）支持 ACL、RBAC、ABAC 的授权库。基于策略的访问控制。

**JWT**（<https://github.com/golang-jwt/jwt>）Go 的 JSON Web Token 实现。功能完整、广泛使用。

## 缓存

**Ristretto**（<https://github.com/dgraph-io/ristretto>）高性能内存绑定 Go 缓存。

**BigCache**（<https://github.com/allegro/bigcache>）GB 级数据的高效键/值缓存。分片，针对高吞吐优化。

**go-cache**（<https://github.com/patrickmn/go-cache>）带过期的内存键值存储。线程安全，简单的 API。

## 限流

**Tollbooth**（<https://github.com/ulule/limiter>）限流 HTTP 中间件。简单、基于体积的限流，易于使用。

**golang.org/x/time/rate**（<https://golang.org/x/time/rate>）标准库限流器。令牌桶算法，维护良好。

## 并发与 Goroutines

**Watermill**（<https://github.com/ThreeDotsLabs/watermill>）Go 的事件驱动框架。消息流、事件溯源、CQRS 模式。

**ro**（<https://github.com/samber/ro>）Go 的响应式编程。带有数据流转换操作符的事件驱动流。

## 消息传递

**franz-go**（<https://github.com/twmb/franz-go>）Go 的 Kafka 客户端。现代、高性能、功能完整的客户端，拥有出色的文档和社区支持。

**amqp091-go**（<https://github.com/rabbitmq/amqp091-go>）Go 的官方 RabbitMQ 客户端。由 RabbitMQ 团队维护，支持 AMQP 0.9.1 协议。

**NATS.go**（<https://github.com/nats-io/nats.go>）NATS 消息系统的客户端。简单、安全、高性能的通信。

**Temporal Go SDK**（<https://github.com/temporalio/sdk-go>）用于构建可靠异步应用的持久化执行框架。工作流、活动和长时间运行的进程。

**DBOS**（<https://github.com/dbos-inc/dbos-transact-golang>）具有持久化执行的 Go 应用后端框架，基于 PostgreSQL 构建。

## 类型与数据结构

**gods**（<https://github.com/emirpasic/gods>）Go 数据结构——集合、列表、栈、映射、树、队列等

**bloom**（<https://github.com/bits-and-blooms/bloom>）布隆过滤器实现。内存高效的集合成员测试。

**hyperloglog**（<https://github.com/clarkduvall/hyperloglog>）Go 的 HyperLogLog 实现。大型数据集的内存高效基数估计。

**Carbon**（<https://github.com/uniplaces/carbon>）简单、语义化的时间库。时间解析、格式化、操作。

**google/uuid**（<https://github.com/google/uuid>）生成和解析 UUID。Google 官方库，符合 RFC 4122。

## 数据库模式迁移

**golang-migrate**（<https://github.com/golang-migrate/migrate>）数据库迁移工具。支持多个数据库、模式的版本控制。

**goose**（<https://github.com/pressly/goose>）数据库迁移工具。SQL 或 Go 迁移，支持多个数据库。

## WebSockets

**gorilla/websocket**（<https://github.com/gorilla/websocket>）Go 的 WebSocket 包。成熟、广泛使用，Gorilla 工具包的一部分。

## gRPC

**grpc-go**（<https://github.com/grpc/grpc-go>）gRPC 的 Go 语言实现。Google 的基于 HTTP/2 的 RPC 框架。

## GraphQL

**gqlgen**（<https://github.com/99designs/gqlgen>）基于 Go generate 的 graphql 服务器库。类型安全、schema-first、代码生成。

**graphql-go**（<https://github.com/graphql-go/graphql>）Go 的 GraphQL 实现。查询执行、schema 解析。

## 文件监控

**fsnotify**（<https://github.com/fsnotify/fsnotify>）Go 的跨平台文件系统监控。高效监控文件变更。

## 重试逻辑

**avast/retry-go**（<https://github.com/avast/retry-go)）Go 的重试机制，带指数退避。简单、可配置。

## 错误处理

**pkg/errors**（<https://github.com/pkg/errors>）Go 的错误处理原语。栈跟踪、错误包装、原因链。

**oops**（<https://github.com/samber/oops>）带栈跟踪、提示和上下文的错误处理库。丰富的错误包装和类型安全的错误链。

## 指标与监控

**prometheus/client_golang**（<https://github.com/prometheus/client_golang>）Go 的 Prometheus 插桩库。指标、直方图、计数器、仪表。

**opentelemetry-go**（<https://github.com/open-telemetry/opentelemetry-go>）OpenTelemetry Go API 和 SDK。分布式追踪、指标、日志。

## API 文档

**swag**（<https://github.com/swaggo/swag>）从 Go 代码注解自动生成 OpenAPI/Swagger 规范。解析处理函数上基于注释的注解（`@Summary`、`@Param`、`@Success`、`@Router` 等）以生成 `swagger.json`/`swagger.yaml`。与 Gin（`gin-swagger`）、Echo（`echo-swagger`）、Fiber（`fiber-swagger`）、Chi 和 net/http 集成。支持 Swagger 2.0 和 OpenAPI 3.x 输出。

## 依赖注入

**do**（<https://github.com/samber/do>）Go 的依赖注入库。简单、运行时 DI，带服务定位器模式和健康检查。

**Wire**（<https://github.com/google/wire>）Go 的代码生成依赖注入。编译时依赖注入，无反射。

**Dig**（<https://github.com/uber-go/dig>）Go 的依赖注入容器。运行时 DI，带生命周期管理。

**Fx**（<https://github.com/uber-go/fx>）Go 的应用框架。基于 Dig 构建，提供生命周期管理、依赖注入和可观测性。

## 函数式编程与工具

**lo**（<https://github.com/samber/lo>）基于泛型的 Go 辅助库。切片、map 和元组操作，函数式编程风格。

**mo**（<https://github.com/samber/mo>）Go 的 Monad 和函数式编程助手。Option、Either、Try 和其他函数式模式。

## Excel 与电子表格

**Excelize**（<https://github.com/qax-os/excelize>）用于读写 Excel 文件（XLSX）的 Go 库。支持格式化、图表和复杂的电子表格操作。
