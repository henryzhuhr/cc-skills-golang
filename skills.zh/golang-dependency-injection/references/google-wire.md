# google/wire - 编译期代码生成

Wire 使用代码生成在编译期解析依赖图。类型安全，但需要额外的构建步骤。

- 文档：[github.com/google/wire](https://github.com/google/wire) | [User Guide](https://github.com/google/wire/blob/main/docs/guide.md)

在编写 Wire 代码之前，请参考库的官方文档，以获取最新的 API 签名和示例。

## Provider 定义

```go
// providers.go
package wire

import "github.com/google/wire"

// ProviderSet 负责分组相关 provider
var InfraSet = wire.NewSet(
    NewConfig,
    NewDatabase,
    NewCache,
)

var ServiceSet = wire.NewSet(
    NewUserService,
    wire.Bind(new(UserStore), new(*PostgresUserStore)), // 将接口绑定到实现
)
```

## Injector 定义

```go
// wire.go - build constraint 确保它只会被 wire 工具使用
//go:build wireinject

package main

import "github.com/google/wire"

func InitializeApp() (*App, error) {
    wire.Build(
        InfraSet,
        ServiceSet,
        NewApp,
    )
    return nil, nil // wire 会替换这段函数体
}
```

## 生成的代码

运行 `wire ./...` 会生成 `wire_gen.go`：

```go
// wire_gen.go - 请勿编辑（由 wire 自动生成）
func InitializeApp() (*App, error) {
    config := NewConfig()
    database, err := NewDatabase(config)
    if err != nil {
        return nil, err
    }
    cache := NewCache(config)
    store := NewPostgresUserStore(database)
    userService := NewUserService(store, cache)
    app := NewApp(userService)
    return app, nil
}
```

## 测试

Wire 生成的是普通构造器，所以测试时仍然使用手动注入 - 不需要克隆容器：

```go
func TestUserService(t *testing.T) {
    mock := &MockUserStore{...}
    svc := NewUserService(mock, NewTestCache())
    // ... 测试
}
```

## 权衡

- 错误会在编译期被捕获（如果依赖图不完整，codegen 会失败）
- 每次依赖变更后都必须运行 `wire ./...`
- 没有延迟加载 - 所有依赖都会 eager 创建
- 没有内置的生命周期管理（健康检查、关闭）
- 没有运行时容器 - wire 生成的是普通 Go 构造器调用
- 接口绑定需要显式的 `wire.Bind` 声明
- 生成文件（`wire_gen.go`）必须提交并保持同步

Wire injector MUST 使用 `//go:build wireinject` build constraint。`wire_gen.go` MUST NOT 手动编辑 - 永远用 `wire ./...` 重新生成。
