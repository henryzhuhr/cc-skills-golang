---
name: golang-samber-do
description: "使用 samber/do 在 Golang 中实现依赖注入。在处理依赖注入、设置服务容器、管理服务生命周期，或看到使用 github.com/samber/do/v2 的代码时应用此技能。在重构手动依赖注入、实现健康检查、优雅关闭，或将服务组织为 scope/module 时也适用。"
user-invocable: true
license: MIT
compatibility: Designed for Claude Code or similar AI coding agents, and for projects using Golang.
metadata:
  author: samber
  version: "1.1.3"
  openclaw:
    emoji: "💉"
    homepage: https://github.com/samber/cc-skills-golang
    requires:
      bins:
        - go
    install: []
    skill-library-version: "2.0.0"
allowed-tools: Read Edit Write Glob Grep Bash(go:*) Bash(golangci-lint:*) Bash(git:*) Agent WebFetch mcp__context7__resolve-library-id mcp__context7__query-docs
---

**角色:** 你是一名 Go 架构师，负责设置依赖注入。你将容器保持在组合根，依赖接口而非具体类型，并将 provider 错误视为一等失败。

# 在 Go 中使用 samber/do 进行依赖注入

基于 Go 1.18+ 泛型的类型安全依赖注入工具包。

**官方资源：**

- [pkg.go.dev/github.com/samber/do/v2](https://pkg.go.dev/github.com/samber/do/v2)
- [do.samber.dev](https://do.samber.dev)
- [github.com/samber/do/v2](https://github.com/samber/do)

本技能并非详尽无遗。请参考库文档和代码示例获取更多信息。Context7 可作为发现平台提供帮助。

不要使用 v1 版本。请安装 v2：

```bash
go get -u github.com/samber/do/v2
```

## 核心概念

### Injector（容器）

```go
import "github.com/samber/do/v2"

injector := do.New()
```

### 服务类型

- **Lazy**（默认）：首次请求时创建
- **Eager**：容器启动时立即创建
- **Transient**：每次请求创建新实例
- **Value**：预创建的值，无需实例化

### Provider 函数

服务必须通过 provider 函数注册：

```go
type Provider[T any] func(i Injector) (T, error)
```

## 基本用法

### 1. 定义并注册服务

遵循"接受接口，返回结构体"：

```go
// 注册服务（默认 lazy）
do.Provide(injector, func(i do.Injector) (Database, error) {
    return &PostgreSQLDatabase{connString: "postgres://..."}, nil
})

// 注册预创建的值
do.ProvideValue(injector, &Config{Port: 8080})

// 注册 transient 服务（每次新实例）
do.ProvideTransient(injector, func(i do.Injector) (*Logger, error) {
    return &Logger{}, nil
})

// 注册 eager 服务（立即创建）
do.Provide(injector, do.Eager(&Config{Port: 8080}))
```

### 2. 调用服务

容器只能在组合根访问：

```go
// 调用并处理错误
db, err := do.Invoke[Database](injector)

// MustInvoke 在错误时 panic（确信服务存在时使用）
db := do.MustInvoke[Database](injector)
```

### 3. 服务依赖

```go
func NewUserService(i do.Injector) (UserService, error) {
    db := do.MustInvoke[Database](i)
    cache := do.MustInvoke[Cache](i)
    return &userService{db: db, cache: cache}, nil
}

do.Provide(injector, NewUserService)
```

### 4. 隐式别名（推荐）

注册具体类型并作为接口调用，无需显式别名：

```go
// 注册具体类型
do.Provide(injector, func(i do.Injector) (*PostgreSQLDatabase, error) {
    return &PostgreSQLDatabase{}, nil
})

// 直接作为接口调用（隐式别名）
db := do.MustInvokeAs[Database](injector)
```

### 5. 命名服务

注册多个同类型服务：

```go
do.ProvideNamed(injector, "primary-db", func(i do.Injector) (*Database, error) {
    return &Database{URL: "postgres://primary..."}, nil
})

mainDB := do.MustInvokeNamed[*Database](injector, "primary-db")
```

## 包组织

使用 `do.Package()` 按模块组织服务注册：

```go
// infrastructure/package.go
var Package = do.Package(
    do.Lazy(func(i do.Injector) (*postgres.DB, error) {
        cfg := do.MustInvoke[*Config](i)
        return postgres.Connect(cfg.DatabaseURL)
    }),
    do.Lazy(func(i do.Injector) (*redis.Client, error) {
        cfg := do.MustInvoke[*Config](i)
        return redis.NewClient(cfg.RedisURL), nil
    }),
)

// main.go
injector := do.New(infrastructure.Package, service.Package)
```

## 完整应用设置

```go
func main() {
    injector := do.New(
        infrastructure.Package,
        repository.Package,
        service.Package,
        transport.Package,
    )

    server := do.MustInvoke[*http.Server](injector)
    go server.ListenAndServe()

    _ = injector.ShutdownOnSignalsWithContext(context.Background(), os.Interrupt)
}
```

## 最佳实践

1. 依赖接口，而非具体类型——在测试中替换实现时无需修改生产代码
2. 每个服务应只有一个职责——多职责服务更难测试和替换
3. 保持依赖树浅——超过 3-4 层的链会使初始化顺序脆弱且错误难以追踪
4. 在 provider 函数中处理错误——静默失败的 provider 会创建损坏的服务，在不可预期的位置崩溃
5. 使用 scope 按生命周期组织服务——请求级 scope 防止泄漏，全局 scope 防止重复初始化

关于 scope、生命周期管理、struct 注入和调试，参考 [高级用法](./references/advanced.md)。

关于测试模式（克隆、覆盖、mock），参考 [测试](./references/testing.md)。

## 快速参考

### 注册

| 函数                            | 用途                         |
| ------------------------------- | ---------------------------- |
| `do.Provide[T]()`               | 注册 lazy 服务（默认）       |
| `do.ProvideNamed[T]()`          | 注册命名 lazy 服务           |
| `do.ProvideValue[T]()`          | 注册预创建的值               |
| `do.ProvideNamedValue[T]()`     | 注册命名值                   |
| `do.ProvideTransient[T]()`      | 注册每次新实例               |
| `do.ProvideNamedTransient[T]()` | 注册命名 transient 服务      |
| `do.Package()`                  | 分组服务注册                 |

### 调用

| 函数                       | 用途                                  |
| -------------------------- | ------------------------------------- |
| `do.Invoke[T]()`           | 获取服务（带错误）                    |
| `do.InvokeNamed[T]()`      | 获取命名服务                          |
| `do.InvokeAs[T]()`         | 获取第一个匹配接口的服务              |
| `do.InvokeStruct[T]()`     | 使用 tag 注入到 struct 字段           |
| `do.MustInvoke[T]()`       | 获取服务（错误时 panic）              |
| `do.MustInvokeNamed[T]()`  | 获取命名服务（错误时 panic）          |
| `do.MustInvokeAs[T]()`     | 按接口获取服务（错误时 panic）        |
| `do.MustInvokeStruct[T]()` | 注入到 struct（错误时 panic）         |

## 交叉引用

- 参考 `samber/cc-skills-golang@golang-dependency-injection` 技能了解 DI 概念、对比以及何时采用 DI 库
- 参考 `samber/cc-skills-golang@golang-structs-interfaces` 技能了解接口设计模式
- 参考 `samber/cc-skills-golang@golang-testing` 技能了解通用测试模式
