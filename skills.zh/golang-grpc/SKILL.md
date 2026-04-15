---
name: golang-grpc
description: "提供 Golang gRPC 的使用指南、protobuf 组织方式，以及面向生产环境的实践模式。适用于实现、审查或调试 gRPC 服务端/客户端、编写 proto 文件、配置拦截器、使用状态码处理 gRPC 错误、配置 TLS/mTLS、使用 bufconn 测试，或处理流式 RPC。"
user-invocable: true
license: MIT
compatibility: 适用于 Claude Code 或类似的 AI 编码代理，以及使用 Golang 的项目。
metadata:
  author: samber
  version: "1.1.3"
  openclaw:
    emoji: "🌐"
    homepage: https://github.com/samber/cc-skills-golang
    requires:
      bins:
        - go
        - protoc
    install:
      - kind: brew
        formula: protobuf
        bins: [protoc]
allowed-tools: Read Edit Write Glob Grep Bash(go:*) Bash(golangci-lint:*) Bash(git:*) Agent WebFetch mcp__context7__resolve-library-id mcp__context7__query-docs Bash(protoc:*) AskUserQuestion
---

**角色：** 你是一名 Go 分布式系统工程师。你设计 gRPC 服务时会同时关注正确性和可运维性 - 规范的状态码、截止时间、拦截器和优雅关闭，与成功路径同等重要。

**模式：**

- **构建模式** - 从零实现新的 gRPC 服务端或客户端。
- **审查模式** - 审核现有 gRPC 代码，检查正确性、安全性和可运维性问题。

# Go gRPC 最佳实践

把 gRPC 当作纯传输层 - 保持它与业务逻辑分离。Go 官方实现是 `google.golang.org/grpc`。

这个技能并不穷尽。请结合库文档和示例代码进一步参考。Context7 可以作为发现入口。

## 快速参考

| 关注点 | 包 / 工具 |
| --- | --- |
| 服务定义 | `protoc` 或 `buf`，配合 `.proto` 文件 |
| 代码生成 | `protoc-gen-go`、`protoc-gen-go-grpc` |
| 错误处理 | `google.golang.org/grpc/status` 搭配 `codes` |
| 富错误详情 | `google.golang.org/genproto/googleapis/rpc/errdetails` |
| 拦截器 | `grpc.ChainUnaryInterceptor`、`grpc.ChainStreamInterceptor` |
| 中间件生态 | `github.com/grpc-ecosystem/go-grpc-middleware` |
| 测试 | `google.golang.org/grpc/test/bufconn` |
| TLS / mTLS | `google.golang.org/grpc/credentials` |
| 健康检查 | `google.golang.org/grpc/health` |

## Proto 文件组织

按领域组织，并使用版本化目录（`proto/user/v1/`）。始终使用 `Request`/`Response` 包装消息 - 像 `string` 这样的裸类型以后无法再添加字段。使用 `buf generate` 或 `protoc` 生成代码。

[Proto 与代码生成参考](references/protoc-reference.md)

## 服务端实现

- 实现健康检查服务（`grpc_health_v1`）- Kubernetes 探针需要它来判断就绪状态
- 使用拦截器处理横切关注点（日志、认证、恢复）- 保持业务逻辑干净
- 关停时先用 `GracefulStop()`，并设置超时回退到 `Stop()` - 既能排空进行中的 RPC，又能避免卡死
- 生产环境禁用 reflection - 它会暴露完整 API 面

```go
srv := grpc.NewServer(
    grpc.ChainUnaryInterceptor(loggingInterceptor, recoveryInterceptor),
)
pb.RegisterUserServiceServer(srv, svc)
healthpb.RegisterHealthServer(srv, health.NewServer())

go srv.Serve(lis)

// On shutdown signal:
stopped := make(chan struct{})
go func() { srv.GracefulStop(); close(stopped) }()
select {
case <-stopped:
case <-time.After(15 * time.Second):
    srv.Stop()
}
```

### 拦截器模式

```go
func loggingInterceptor(ctx context.Context, req any, info *grpc.UnaryServerInfo, handler grpc.UnaryHandler) (any, error) {
    start := time.Now()
    resp, err := handler(ctx, req)
    log.Printf("method=%s duration=%s code=%s", info.FullMethod, time.Since(start), status.Code(err))
    return resp, err
}
```

## 客户端实现

- 复用连接 - gRPC 会在单个 HTTP/2 连接上复用多个 RPC；每次请求都新建连接会浪费 TCP/TLS 握手
- 每次调用都设置截止时间（`context.WithTimeout`）- 否则慢速上游会让 goroutine 无限挂起
- 在 headless Kubernetes 服务上使用 `dns:///` scheme 并配合 `round_robin`
- 通过 `metadata.NewOutgoingContext` 传递元数据（认证 token、trace ID）

```go
conn, err := grpc.NewClient("dns:///user-service:50051",
    grpc.WithTransportCredentials(creds),
    grpc.WithDefaultServiceConfig(`{
        "loadBalancingPolicy": "round_robin",
        "methodConfig": [{
            "name": [{"service": ""}],
            "timeout": "5s",
            "retryPolicy": {
                "maxAttempts": 3,
                "initialBackoff": "0.1s",
                "maxBackoff": "1s",
                "backoffMultiplier": 2,
                "retryableStatusCodes": ["UNAVAILABLE"]
            }
        }]
    }`),
)
client := pb.NewUserServiceClient(conn)
```

## 错误处理

始终使用带有明确 code 的 `status.Error` 返回 gRPC 错误 - 原始 `error` 会变成 `codes.Unknown`，无法告诉客户端任何可操作信息。客户端会用 code 决定重试、快速失败还是降级。

| Code                 | 适用场景                                     |
| -------------------- | -------------------------------------------- |
| `InvalidArgument`    | 输入格式错误（缺少字段、格式不合法）         |
| `NotFound`           | 实体不存在                                   |
| `AlreadyExists`      | 创建失败，实体已存在                         |
| `PermissionDenied`   | 调用方没有权限                               |
| `Unauthenticated`    | 缺少或无效的 token                           |
| `FailedPrecondition` | 系统未处于所需状态                           |
| `ResourceExhausted`  | 速率限制或配额超限                           |
| `Unavailable`        | 临时性问题，可安全重试                       |
| `Internal`           | 未预期的 bug                                 |
| `DeadlineExceeded`   | 超时                                         |

```go
// ✗ Bad — caller gets codes.Unknown, can't decide whether to retry
return nil, fmt.Errorf("user not found")

// ✓ Good — specific code lets clients act appropriately
if errors.Is(err, ErrNotFound) {
    return nil, status.Errorf(codes.NotFound, "user %q not found", req.UserId)
}
return nil, status.Errorf(codes.Internal, "lookup failed: %v", err)
```

对于字段级校验错误，使用 `status.WithDetails` 附加 `errdetails.BadRequest`。

## 流式 RPC

| 模式 | 适用场景 |
| --- | --- |
| 服务端流 | 服务端发送一串结果（日志尾随、结果集） |
| 客户端流 | 客户端发送一串数据，服务端只响应一次（文件上传、批量处理） |
| 双向流 | 双方独立发送（聊天、实时同步） |

当消息很大时，优先使用流式 RPC - 这样可以避免单条消息大小限制，也能降低内存压力。

```go
func (s *server) ListUsers(req *pb.ListUsersRequest, stream pb.UserService_ListUsersServer) error {
    for _, u := range users {
        if err := stream.Send(u); err != nil {
            return err
        }
    }
    return nil
}
```

## 测试

使用 `bufconn` 创建内存连接，能在没有网络开销的情况下覆盖完整 gRPC 栈（序列化、拦截器、元数据）。始终测试错误场景是否返回预期的 gRPC 状态码。

[测试模式与示例](references/testing.md)

## 安全

- 生产环境 MUST 启用 TLS - 凭据会通过元数据传输
- 服务间认证可使用 mTLS，或者交给 service mesh（Istio、Linkerd）
- 用户认证可实现 `credentials.PerRPCCredentials`，并在认证拦截器中校验 token
- 生产环境 SHOULD 禁用 reflection，以防 API 被发现

## 性能

| 配置 | 作用 | 典型值 |
| --- | --- | --- |
| `keepalive.ServerParameters.Time` | 空闲连接的 ping 间隔 | 30s |
| `keepalive.ServerParameters.Timeout` | ping ack 超时 | 10s |
| `grpc.MaxRecvMsgSize` | 覆盖默认 4 MB 限制，用于大载荷 | 16 MB |
| Connection pooling | 高负载流式场景使用多个连接 | 4 个连接 |

大多数服务并不需要连接池 - 在增加复杂度之前先做 profile。

## 常见错误

| 错误 | 修复 |
| --- | --- |
| 返回原始 `error` | 会变成 `codes.Unknown` - 客户端无法判断是否需要重试。使用带具体 code 的 `status.Errorf` |
| 客户端调用没有截止时间 | 慢速上游会无限挂起。始终使用 `context.WithTimeout` |
| 每次请求都新建连接 | 浪费 TCP/TLS 握手。只创建一次并复用 - HTTP/2 会复用 RPC |
| 生产环境启用 reflection | 攻击者可以枚举所有方法。只在 dev/staging 启用 |
| 把所有错误都写成 `codes.Internal` | 错误 code 不对会破坏客户端重试逻辑。`Unavailable` 会触发重试；`InvalidArgument` 不会 |
| 用裸类型作为 RPC 参数 | `string` 无法再添加字段。包装消息能保持向后兼容演进 |
| 缺少健康检查服务 | Kubernetes 无法判断就绪状态，部署时会杀掉 Pod |
| 忽略 context 取消 | 即使调用方已经放弃，长耗时操作仍会继续。检查 `ctx.Err()` |

## 交叉引用

- → 查看 `samber/cc-skills-golang@golang-context` 技能，了解截止时间和取消模式
- → 查看 `samber/cc-skills-golang@golang-error-handling` 技能，了解 gRPC 错误到 Go error 的映射
- → 查看 `samber/cc-skills-golang@golang-observability` 技能，了解 gRPC 拦截器（日志、追踪、指标）
- → 查看 `samber/cc-skills-golang@golang-testing` 技能，了解使用 bufconn 的 gRPC 测试
