# samber/do - 基于泛型的 DI

> **关于 samber/do 的完整 API、模式和高级特性，请参见 `samber/cc-skills-golang@golang-samber-do` skill。**

使用 Go 泛型实现的类型安全依赖注入。无反射、无代码生成、API 简单。

- 文档：[do.samber.dev](https://do.samber.dev) | [github.com/samber/do/v2](https://github.com/samber/do)

## 核心模式

```go
// 通过 provider 注册服务
injector := do.New()
do.Provide(injector, func(i do.Injector) (*UserService, error) {
    db := do.MustInvoke[*Database](i)
    return NewUserService(db), nil
})

// 调用服务（延迟 - 按需创建）
svc := do.MustInvoke[*UserService](injector)

// 优雅关闭 - 所有实现了 Shutdowner 的服务都会被关闭
injector.ShutdownOnSignalsWithContext(ctx, os.Interrupt)
```

## 为什么选择 samber/do

- **无需代码生成** - 没有构建步骤，不需要维护生成文件
- **无需反射** - 通过泛型在编译期捕获错误，而不是在运行时
- **强类型** - Go 泛型提供完整的类型安全，不需要 `interface{}` 转换
- **内置生命周期** - 会自动检测健康检查和优雅关闭
- **容器克隆** - 可以从生产配置创建隔离的测试容器
- **API 简单** - `Provide`、`Invoke`、`Shutdown` - 这基本就是你需要的全部
- **包系统** - 可以按领域组织服务，而不需要手工维护装配顺序

→ 完整的应用搭建、包组织、生命周期管理、通过 clone + override 进行调试和测试，以及完整 API 参考，请参见 `samber/cc-skills-golang@golang-samber-do`。
