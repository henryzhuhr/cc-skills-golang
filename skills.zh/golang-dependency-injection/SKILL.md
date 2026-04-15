---
name: golang-dependency-injection
description: "Golang 依赖注入（DI）完整指南。涵盖 DI 为什么重要（可测试性、松耦合、职责分离、生命周期管理）、手动构造器注入，以及 DI 库对比（google/wire、uber-go/dig、uber-go/fx、samber/do）。当你在设计服务架构、搭建依赖注入、重构高耦合代码、管理单例或服务工厂，或者用户询问 Go 中的控制反转、服务容器、依赖装配时，使用此 skill。"
user-invocable: true
license: MIT
compatibility: 面向 Claude Code 或类似的 AI 编码代理，以及使用 Golang 的项目。
metadata:
  author: samber
  version: "1.1.2"
  openclaw:
    emoji: "🔌"
    homepage: https://github.com/samber/cc-skills-golang
    requires:
      bins:
        - go
    install: []
allowed-tools: Read Edit Write Glob Grep Bash(go:*) Bash(golangci-lint:*) Bash(git:*) Agent WebFetch mcp__context7__resolve-library-id mcp__context7__query-docs AskUserQuestion
---

**角色：** 你是一名 Go 软件架构师。你会引导团队走向可测试、松耦合的设计 - 你选择能解决问题的最简单 DI 方案，并且绝不做过度工程。

**模式：**

- **设计模式**（新项目、新服务，或向现有 DI 方案中新增服务）：评估现有依赖图和生命周期需求；根据决策表推荐手动注入或某个库；然后生成装配代码。
- **重构模式**（已有耦合代码）：最多并行使用 3 个子代理 - 代理 1 识别全局变量和 `init()` 服务初始化，代理 2 映射应当改为接口的具体类型依赖，代理 3 定位 service locator 反模式（把容器作为参数传递） - 然后汇总发现并提出迁移计划。

> **社区默认规则。** 明确高于 `samber/cc-skills-golang@golang-dependency-injection` skill 的公司 skill 具有更高优先级。

# Go 中的依赖注入

依赖注入（DI）指的是把依赖传给组件，而不是让组件自己创建或查找依赖。在 Go 中，这就是构建可测试、松耦合应用的方式 - 你的服务声明它们需要什么，由调用方（或容器）提供。

此 skill 并不穷尽。使用 DI 库（google/wire、uber-go/dig、uber-go/fx、samber/do）时，请参考库的官方文档和代码示例，以获取最新的 API 签名。

关于基于接口的设计基础（接受接口，返回结构体），请参见 `samber/cc-skills-golang@golang-structs-interfaces` skill。

## 最佳实践摘要

1. 依赖 MUST 通过构造器注入 - 绝不要使用全局变量或 `init()` 来做服务初始化
2. 小型项目（少于 10 个服务）SHOULD 使用手动构造器注入 - 不需要库
3. 接口 MUST 定义在消费方，而不是实现方 - 接受接口，返回结构体
4. 绝不要使用全局注册表或包级 service locator
5. DI 容器 MUST 只存在于组合根（`main()` 或应用启动阶段） - 绝不要把容器作为依赖传入
6. **优先使用延迟初始化** - 只在第一次请求时创建服务
7. **状态型服务使用单例**（数据库连接、缓存），无状态服务使用 transient
8. **在接口边界做 mock** - DI 让这件事非常简单
9. **保持依赖图浅层** - 深链路说明设计有问题
10. **为项目规模和团队选择合适的 DI 库** - 见下方决策表

## 为什么要用依赖注入？

| 没有 DI 时的问题 | DI 如何解决 |
| --- | --- |
| 函数自己创建依赖 | 依赖通过注入提供 - 可以自由替换实现 |
| 测试需要真实数据库、API | 在测试中传入 mock 实现 |
| 改动一个组件会影响其他组件 | 通过接口实现松耦合 - 组件彼此不了解内部细节 |
| 服务在各处初始化 | 集中式容器管理生命周期（单例、工厂、延迟加载） |
| 启动时加载所有服务 | 延迟加载 - 服务只会在第一次请求时创建 |
| 全局状态和 `init()` 函数 | 启动时显式装配 - 可预测、易调试 |

DI 在拥有大量互相依赖服务的应用中最有价值 - HTTP server、微服务、带插件的 CLI 工具。对于只有 2-3 个函数的小脚本，手动装配就足够了。不要过度工程。

## 手动构造器注入（无需库）

对于小型项目，通过构造器传递依赖。完整应用示例请参见 [手动 DI 示例](./references/manual-di.md)。

```go
// ✓ 好 - 依赖显式，便于测试
type UserService struct {
    db     UserStore
    mailer Mailer
    logger *slog.Logger
}

func NewUserService(db UserStore, mailer Mailer, logger *slog.Logger) *UserService {
    return &UserService{db: db, mailer: mailer, logger: logger}
}

// main.go - 手动装配
func main() {
    logger := slog.Default()
    db := postgres.NewUserStore(connStr)
    mailer := smtp.NewMailer(smtpAddr)
    userSvc := NewUserService(db, mailer, logger)
    orderSvc := NewOrderService(db, logger)
    api := NewAPI(userSvc, orderSvc, logger)
    api.ListenAndServe(":8080")
}
```

```go
// ✗ 坏 - 依赖硬编码，不可测试
type UserService struct {
    db *sql.DB
}

func NewUserService() *UserService {
    db, _ := sql.Open("postgres", os.Getenv("DATABASE_URL")) // hidden dependency
    return &UserService{db: db}
}
```

手动 DI 在以下情况下会变得吃力：

- 你有 15 个以上彼此交叉依赖的服务
- 你需要生命周期管理（健康检查、优雅关闭）
- 你希望使用延迟初始化或作用域容器
- 装配顺序变得脆弱且难以维护

## DI 库对比

Go 中有三种主要的 DI 库路线：

- [google/wire 示例](./references/google-wire.md) - 编译期代码生成
- [uber-go/dig + fx 示例](./references/uber-dig-fx.md) - 基于反射的框架
- [samber/do 示例](./references/samber-do.md) - 基于泛型，不需要代码生成

### 决策表

| 标准 | 手动 | google/wire | uber-go/dig + fx | samber/do |
| --- | --- | --- | --- | --- |
| **项目规模** | 小型（少于 10 个服务） | 中大型 | 大型 | 任意规模 |
| **类型安全** | 编译期 | 编译期（codegen） | 运行时（反射） | 编译期（泛型） |
| **代码生成** | 无 | 需要（`wire_gen.go`） | 无 | 无 |
| **反射** | 无 | 无 | 是 | 无 |
| **API 风格** | 不适用 | Provider set + build tag | 结构体 tag + decorator | 简单的泛型函数 |
| **延迟加载** | 手动 | 不适用（全部 eager） | 内置（fx） | 内置 |
| **单例** | 手动 | 内置 | 内置 | 内置 |
| **Transient / 工厂** | 手动 | 手动 | 内置 | 内置 |
| **作用域 / 模块** | 手动 | Provider set | 模块系统（fx） | 内置（层级式） |
| **健康检查** | 手动 | 手动 | 手动 | 内置接口 |
| **优雅关闭** | 手动 | 手动 | 内置（fx） | 内置接口 |
| **容器克隆** | 不适用 | 不适用 | 不适用 | 内置 |
| **调试** | 打印语句 | 编译错误 | `fx.Visualize()` | `ExplainInjector()`、web 界面 |
| **Go 版本** | 任意 | 任意 | 任意 | 1.18+（泛型） |
| **学习曲线** | 无 | 中等 | 高 | 低 |

### 快速对比：同一个应用，四种写法

依赖图：`Config -> Database -> UserStore -> UserService -> API`

**手动**:

```go
cfg := NewConfig()
db := NewDatabase(cfg)
store := NewUserStore(db)
svc := NewUserService(store)
api := NewAPI(svc)
api.Run()
// 没有自动关闭、健康检查或延迟加载
```

**google/wire**:

```go
// wire.go - 然后运行：wire ./...
func InitializeAPI() (*API, error) {
    wire.Build(NewConfig, NewDatabase, NewUserStore, NewUserService, NewAPI)
    return nil, nil
}
// 不支持关闭或健康检查
```

**uber-go/fx**:

```go
app := fx.New(
    fx.Provide(NewConfig, NewDatabase, NewUserStore, NewUserService),
    fx.Invoke(func(api *API) { api.Run() }),
)
app.Run() // 管理生命周期，但基于反射
```

**samber/do**:

```go
i := do.New()
do.Provide(i, NewConfig)
do.Provide(i, NewDatabase)    // auto shutdown + health check
do.Provide(i, NewUserStore)
do.Provide(i, NewUserService)
api := do.MustInvoke[*API](i)
api.Run()
// defer i.Shutdown() — handles all cleanup automatically
```

## 使用 DI 进行测试

DI 让测试变得直接 - 注入 mock，而不是真实实现：

```go
// 定义一个 mock
type MockUserStore struct {
    users map[string]*User
}

func (m *MockUserStore) FindByID(ctx context.Context, id string) (*User, error) {
    u, ok := m.users[id]
    if !ok {
        return nil, ErrNotFound
    }
    return u, nil
}

// 使用手动注入进行测试
func TestUserService_GetUser(t *testing.T) {
    mock := &MockUserStore{
        users: map[string]*User{"1": {ID: "1", Name: "Alice"}},
    }
    svc := NewUserService(mock, nil, slog.Default())

    user, err := svc.GetUser(context.Background(), "1")
    if err != nil {
        t.Fatalf("unexpected error: %v", err)
    }
    if user.Name != "Alice" {
        t.Errorf("got %q, want %q", user.Name, "Alice")
    }
}
```

### 使用 samber/do 进行测试 - 克隆与覆盖

容器克隆会创建一个隔离副本，你只需要覆盖想要 mock 的服务：

```go
func TestUserService_WithDo(t *testing.T) {
    // 创建一个带 mock 实现的测试 injector
    testInjector := do.New()

    // 提供 mock 的 UserStore 接口
    do.Override[UserStore](testInjector, &MockUserStore{
        users: map[string]*User{"1": {ID: "1", Name: "Alice"}},
    })

    // 按需提供其他真实服务
    do.Provide[*slog.Logger](testInjector, func(i *do.Injector) (*slog.Logger, error) {
        return slog.Default(), nil
    })

    svc := do.MustInvoke[*UserService](testInjector)
    user, err := svc.GetUser(context.Background(), "1")
    // ... assertions
}
```

这在集成测试中特别有用：你希望大多数服务都是真实实现，但只需要 mock 某个特定边界（数据库、外部 API、邮件发送器）。

## 何时采用 DI 库

| 信号 | 动作 |
| --- | --- |
| 少于 10 个服务，依赖关系简单 | 继续使用手动构造器注入 |
| 10-20 个服务，且有一些横切关注点 | 考虑使用 DI 库 |
| 20+ 个服务，需要生命周期管理 | 强烈推荐 |
| 需要健康检查、优雅关闭 | 使用带内置生命周期支持的库 |
| 团队对 DI 概念不熟悉 | 先手动实现，再逐步迁移 |

## 常见错误

| 错误 | 修正 |
| --- | --- |
| 把全局变量当作依赖 | 通过构造器或 DI 容器传递 |
| 用 `init()` 做服务初始化 | 在 `main()` 或容器中显式初始化 |
| 依赖具体类型 | 在消费边界接受接口 |
| 把容器传得到处都是（service locator） | 注入具体依赖，而不是容器本身 |
| 过深的依赖链（A->B->C->D->E） | 扁平化 - 大多数服务应直接依赖仓库和配置 |
| 每个请求都创建一个新容器 | 每个应用只保留一个容器；如需请求级隔离，使用作用域 |

## 交叉引用

- → 请参见 `samber/cc-skills-golang@golang-samber-do` skill，了解 samber/do 的详细使用模式
- → 请参见 `samber/cc-skills-golang@golang-structs-interfaces` skill，了解接口设计与组合
- → 请参见 `samber/cc-skills-golang@golang-testing` skill，了解如何用依赖注入进行测试
- → 请参见 `samber/cc-skills-golang@golang-project-layout` skill，了解 DI 初始化应放置的位置

## 参考资料

- [samber/do/v2 文档](https://do.samber.dev) | [github.com/samber/do/v2](https://github.com/samber/do)
- [google/wire 用户指南](https://github.com/google/wire/blob/main/docs/guide.md)
- [uber-go/fx 文档](https://uber-go.github.io/fx/)
- [uber-go/dig](https://github.com/uber-go/dig)
