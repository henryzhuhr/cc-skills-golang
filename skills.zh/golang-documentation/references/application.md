# 应用文档

→ 关于 CLI 应用模式和框架，参见 `samber/cc-skills-golang@golang-cli` skill。

## CLI 帮助文本

对于 CLI 应用，`--help` 输出就是主要文档。CLI 工具必须拥有足够完整的 `--help` 文本：

```go
// Use cobra or similar framework for structured help text
var rootCmd = &cobra.Command{
    Use:   "mytool",
    Short: "A brief description of mytool",
    Long: `A longer description that explains the tool in detail.

mytool helps you do X, Y, and Z. It connects to your
database and performs analysis on the data.

Environment variables:
  MYTOOL_DB_URL    Database connection string (required)
  MYTOOL_LOG_LEVEL Log level: debug, info, warn, error (default: info)
  MYTOOL_TIMEOUT   Request timeout (default: 30s)`,
    Example: `  # Basic usage
  mytool analyze --input data.csv

  # With custom configuration
  mytool analyze --input data.csv --output report.json --format json

  # Using environment variables
  export MYTOOL_DB_URL="postgres://localhost/mydb"
  mytool serve`,
}
```

---

## 配置文档

应当记录配置。把所有配置来源写在 README 或单独的 `docs/configuration.md` 中：

````markdown
## Configuration

Configuration is loaded in this order (later sources override earlier ones):

1. Default values
2. Configuration file (`~/.config/mytool/config.yaml`)
3. Environment variables
4. Command-line flags

### Environment Variables

| Variable           | Description                | Default | Required |
| ------------------ | -------------------------- | ------- | -------- |
| `MYTOOL_DB_URL`    | Database connection string | —       | Yes      |
| `MYTOOL_LOG_LEVEL` | Log verbosity              | `info`  | No       |
| `MYTOOL_PORT`      | HTTP server port           | `8080`  | No       |
| `MYTOOL_TIMEOUT`   | Request timeout            | `30s`   | No       |

### Configuration File

```yaml
# ~/.config/mytool/config.yaml
database:
  url: postgres://localhost/mydb
  max_connections: 25
server:
  port: 8080
  read_timeout: 30s
logging:
  level: info
  format: json
```
````

---

## 架构与设计决策

对于复杂应用，应在 `docs/architecture/` 中记录架构决策：

```
docs/
  architecture/
    0001-use-postgres-as-primary-store.md
    0002-event-driven-architecture.md
    0003-jwt-for-authentication.md
    README.md
```

每份设计文档都遵循统一格式：

```markdown
# Use PostgreSQL as Primary Store

## Context

We need a persistent data store that supports...

## Design

We use PostgreSQL because...

## Consequences

- Positive: ACID transactions, rich query language...
- Negative: Operational overhead, connection management...
```

---

## API 文档

### REST API - OpenAPI / Swagger

使用 [swaggo/swag](https://github.com/swaggo/swag) 从 Go 注解自动生成 OpenAPI 文档：

```go
// @Summary Get user by ID
// @Description Returns a single user
// @Tags users
// @Accept json
// @Produce json
// @Param id path int true "User ID"
// @Success 200 {object} User
// @Failure 404 {object} ErrorResponse
// @Failure 500 {object} ErrorResponse
// @Router /users/{id} [get]
func GetUser(w http.ResponseWriter, r *http.Request) {
```

生成规范文件：

```bash
go install github.com/swaggo/swag/cmd/swag@latest
swag init -g cmd/server/main.go -o docs/swagger
```

这会生成 `docs/swagger/swagger.json` 和 `docs/swagger/swagger.yaml`。可以用 Swagger UI 或 Redoc 展示。

### 事件驱动 - AsyncAPI

对于基于消息的 API（Kafka、NATS、RabbitMQ），使用 [AsyncAPI](https://www.asyncapi.com/)：

```yaml
asyncapi: "2.6.0"
info:
  title: Order Events
  version: "1.0.0"
channels:
  orders/created:
    publish:
      message:
        payload:
          type: object
          properties:
            orderId:
              type: string
            amount:
              type: number
```

### gRPC - Protobuf

Protobuf 文件既是代码契约，也是文档。请给 message 和 RPC 添加注释：

```protobuf
syntax = "proto3";

// UserService manages user accounts.
service UserService {
  // GetUser retrieves a user by their unique identifier.
  // Returns NOT_FOUND if the user does not exist.
  rpc GetUser(GetUserRequest) returns (User);

  // CreateUser registers a new user account.
  // Returns ALREADY_EXISTS if the email is taken.
  rpc CreateUser(CreateUserRequest) returns (User);
}

// User represents a registered user account.
message User {
  // Unique identifier for the user (UUID v4).
  string id = 1;
  // User's display name (1-100 characters).
  string name = 2;
  // User's email address (must be unique across all users).
  string email = 3;
}
```

使用 [buf](https://buf.build/) 做 lint 和 breaking change 检测：

```bash
buf lint
buf breaking --against '.git#branch=main'
```

如果项目同时需要 REST 和 gRPC，可使用 [grpc-gateway](https://github.com/grpc-ecosystem/grpc-gateway) 基于同一个 protobuf 定义同时提供两者。

### 何时使用哪种格式

| API 风格 | 格式 | 自动生成 |
| --- | --- | --- |
| 带 Go handler 的 REST/HTTP | OpenAPI 3.x | swaggo/swag 从注解生成 |
| 带框架的 REST/HTTP | OpenAPI 3.x | 框架特定方案（例如 huma） |
| gRPC 服务 | Protobuf | proto 文件就是单一事实来源 |
| gRPC + REST gateway | Protobuf + OpenAPI | grpc-gateway 生成 OpenAPI |
| 消息队列 / 事件 | AsyncAPI | 手写或代码生成 |
| GraphQL | SDL schema | Schema 就是文档 |
