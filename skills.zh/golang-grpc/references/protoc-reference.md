# Protobuf 与代码生成参考

## 目录结构

按领域组织 proto 文件，并使用版本化目录。始终使用 `Request`/`Response` 包装消息 - 像 `string` 这样的裸类型以后无法再添加字段。

```
proto/
├── user/v1/
│   ├── user.proto          # Messages
│   └── user_service.proto  # Service RPCs
├── order/v1/
│   ├── order.proto
│   └── order_service.proto
└── shared/v1/
    └── common.proto        # Pagination, timestamps, shared enums
```

## Proto 文件约定

```protobuf
syntax = "proto3";
package mycompany.user.v1;
option go_package = "github.com/mycompany/myservice/gen/user/v1;userv1";

service UserService {
  rpc GetUser(GetUserRequest) returns (GetUserResponse);
  rpc ListUsers(ListUsersRequest) returns (ListUsersResponse);
  rpc CreateUser(CreateUserRequest) returns (CreateUserResponse);
  rpc UpdateUser(UpdateUserRequest) returns (UpdateUserResponse);
  rpc DeleteUser(DeleteUserRequest) returns (DeleteUserResponse);
}

message GetUserRequest {
  string user_id = 1;
}

message GetUserResponse {
  User user = 1;
}

message ListUsersRequest {
  int32 page_size = 1;
  string page_token = 2;
}

message ListUsersResponse {
  repeated User users = 1;
  string next_page_token = 2;
}
```

### `go_package` 约定

- 格式：`"import/path;alias"` - alias 会成为 Go 包名
- 约定：版本后缀使用小写（例如 `userv1`、`orderv1`）
- 生成到 `gen/` 目录中，便于把生成代码与手写代码分开

## 使用 `protoc` 生成代码

```bash
# Basic generation
protoc --go_out=gen --go_opt=paths=source_relative \
       --go-grpc_out=gen --go-grpc_opt=paths=source_relative \
       proto/user/v1/*.proto

# With validation (using buf-validate)
protoc --go_out=gen --go_opt=paths=source_relative \
       --go-grpc_out=gen --go-grpc_opt=paths=source_relative \
       --validate_out="lang=go:gen" \
       proto/user/v1/*.proto

# Include external imports
protoc -I proto -I third_party \
       --go_out=gen --go_opt=paths=source_relative \
       --go-grpc_out=gen --go-grpc_opt=paths=source_relative \
       proto/user/v1/*.proto
```

### 常见 `protoc` 参数

| Flag                             | 作用                                  |
| -------------------------------- | ------------------------------------- |
| `--go_out=DIR`                   | 消息类型的输出目录                    |
| `--go-grpc_out=DIR`              | 服务 stub 的输出目录                  |
| `--go_opt=paths=source_relative` | 将输出放在与 proto 源文件相对的位置   |
| `-I DIR`                         | 为 proto 依赖添加导入路径             |
| `--descriptor_set_out=FILE`      | 输出二进制描述符（用于 reflection）   |

## 使用 `buf` 生成代码

`buf` 是比直接用 `protoc` 更现代的推荐方案。它负责依赖管理、proto lint 和从单一配置生成代码。

### `buf.gen.yaml`

```yaml
version: v2
plugins:
  - remote: buf.build/protocolbuffers/go
    out: gen
    opt: paths=source_relative
  - remote: buf.build/grpc/go
    out: gen
    opt: paths=source_relative
```

### `buf.yaml`

```yaml
version: v2
modules:
  - path: proto
lint:
  use:
    - STANDARD
breaking:
  use:
    - FILE
```

### 常见 `buf` 命令

```bash
buf generate              # Generate code from buf.gen.yaml
buf lint                  # Lint proto files
buf breaking --against '.git#branch=main'  # Check backward compatibility
buf dep update            # Update dependencies
buf build                 # Validate proto files compile
```

## 生成代码模式

生成完成后，按下面方式导入并使用生成代码：

```go
import (
    userv1 "github.com/mycompany/myservice/gen/user/v1"
)

// Server: implement the interface
type userServer struct {
    userv1.UnimplementedUserServiceServer
}

// Client: use the generated client
client := userv1.NewUserServiceClient(conn)
resp, err := client.GetUser(ctx, &userv1.GetUserRequest{UserId: "123"})
```

始终嵌入 `Unimplemented*Server`（不要嵌入 `Unsafe*Server`）- 当 proto 定义新增 RPC 时，它能提供向前兼容性。
