# uber-go/dig + uber-go/fx - 基于反射的 DI

`dig` 是底层 DI 容器；`fx` 是构建在其之上的完整应用框架。能力很强，但使用反射 - 错误会在启动时出现，而不是在编译期。

- 文档：[github.com/uber-go/dig](https://github.com/uber-go/dig) | [uber-go.github.io/fx](https://uber-go.github.io/fx/)

在编写 dig/fx 代码之前，请参考库的官方文档，以获取最新的 API 签名和示例。

## dig - 基础容器

```go
func main() {
    container := dig.New()

    container.Provide(NewConfig)
    container.Provide(NewDatabase)
    container.Provide(NewUserStore)
    container.Provide(NewUserService)

    // Invoke - dig 会解析完整的依赖链
    err := container.Invoke(func(svc *UserService) {
        svc.Run()
    })
    if err != nil {
        log.Fatal(err)
    }
}
```

### 命名依赖

```go
type DatabaseParams struct {
    dig.In

    Primary *sql.DB `name:"primary"`
    Replica *sql.DB `name:"replica"`
}

container.Provide(NewPrimaryDB, dig.Name("primary"))
container.Provide(NewReplicaDB, dig.Name("replica"))

container.Provide(func(p DatabaseParams) *UserService {
    return &UserService{
        writer: p.Primary,
        reader: p.Replica,
    }
})
```

### dig 的权衡

- 使用反射 - 类型不匹配是运行时错误，不是编译错误
- 对于复杂依赖图，`dig.In` 和 `dig.Out` 结构体会增加样板代码
- 没有内置生命周期管理
- 可以用 `dig.Group` 强力分组来收集多个实现

## fx - 完整应用框架

### 基础应用

```go
func main() {
    app := fx.New(
        fx.Provide(
            NewConfig,
            NewDatabase,
            NewUserStore,
            NewUserService,
        ),
        fx.Invoke(RegisterRoutes),
        fx.Invoke(StartServer),
    )

    app.Run() // 阻塞直到收到信号，然后调用 shutdown hooks
}
```

### 生命周期 Hook

```go
func NewDatabase(lc fx.Lifecycle, cfg *Config) (*Database, error) {
    db := &Database{}

    lc.Append(fx.Hook{
        OnStart: func(ctx context.Context) error {
            return db.Connect(cfg.URL)
        },
        OnStop: func(ctx context.Context) error {
            return db.Close()
        },
    })

    return db, nil
}
```

### 模块

```go
var InfraModule = fx.Module("infra",
    fx.Provide(NewConfig),
    fx.Provide(NewDatabase),
    fx.Provide(NewCache),
)

var ServiceModule = fx.Module("service",
    fx.Provide(NewUserService),
    fx.Provide(NewOrderService),
)

app := fx.New(InfraModule, ServiceModule, fx.Invoke(StartServer))
```

### 使用 fx 进行测试

```go
func TestUserService(t *testing.T) {
    var svc *UserService

    app := fxtest.New(t,
        fx.Provide(NewMockUserStore),
        fx.Provide(NewUserService),
        fx.Populate(&svc),
    )
    app.RequireStart()
    defer app.RequireStop()

    // ... 测试 svc
}
```

### fx 的权衡

- 完整应用框架 - 管理启动、关闭和信号处理
- 基于反射 - 错误在启动时出现，而不是在编译期
- 学习曲线陡峭 - `fx.In`、`fx.Out`、`fx.Annotate`、`fx.Decorate`
- 内置生命周期（OnStart/OnStop hooks）
- 比较重 - 会引入完整的 fx 框架
- `fxtest` 包可用于测试，但需要启动/停止应用

fx 生命周期 hook MUST 用于启动/停止 - 通过 `fx.Lifecycle` 注册 `OnStart`/`OnStop`。fx 模块 SHOULD 用于分组相关 provider - 使用 `fx.Module` 按领域组织。
