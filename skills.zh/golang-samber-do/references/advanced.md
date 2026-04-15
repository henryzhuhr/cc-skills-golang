# 高级用法

## 作用域（模块树）

作用域应用于按模块组织服务：

```go
root := do.New()

// 在根中注册共享服务
do.Provide(root, func(i do.Injector) (Database, error) {
    return &Database{}, nil
})

// 创建子作用域
apiScope := do.Scope(root, "api")

// apiScope 中的服务可以访问根服务
do.Provide(apiScope, func(i do.Injector) (UserService, error) {
    db := do.MustInvoke[Database](i) // 来自根
    return &userService{db: db}, nil
})

// 子作用域彼此隔离
userScope := do.Scope(root, "user")
```

按生命周期和可见性组织服务：

```go
root := do.New()

// 根中的全局/无状态服务
do.Provide(root, NewConfig)
do.Provide(root, NewLogger)

// 请求级作用域服务
requestScope := root.Scope("request")
do.Provide(requestScope, NewRequestContext)
```

## 显式服务别名

仅在需要适配遗留代码的罕见情况下使用：

```go
do.Provide(injector, func(i do.Injector) (*PostgreSQLDatabase, error) {
    return &PostgreSQLDatabase{}, nil
})

do.MustAs[*PostgreSQLDatabase, Database](injector)

// 现在两者都可以工作：
db1 := do.MustInvoke[*PostgreSQLDatabase](injector)
db2 := do.MustInvoke[Database](injector)
```

在大多数情况下优先使用 `InvokeAs()` 进行隐式别名。

## 结构体注入

使用标签将服务直接注入结构体字段：

```go
type App struct {
    Database *Database `do:""`
    Logger   *Logger   `do:"app-logger"`
    Config   *Config   `do:""`
}

app := do.MustInvokeStruct[App](injector)
```

## 生命周期管理

### 健康检查

实现 `Healthchecker` 接口：

```go
func (d *Database) HealthCheck() error {
    return d.conn.Ping()
}

// 支持 context：
func (d *Database) HealthCheck(ctx context.Context) error {
    return d.conn.PingContext(ctx)
}

// 检查健康状态
if err := do.HealthCheck[Database](injector); err != nil {
    log.Printf("Database unhealthy: %v", err)
}
```

### 优雅关闭

实现 `Shutdowner` 接口（4 种变体）：

```go
// 简单版
func (d *Database) Shutdown() { d.conn.Close() }

// 带 context
func (d *Database) Shutdown(ctx context.Context) { d.conn.Close() }

// 带 error
func (d *Database) Shutdown() error { return d.conn.Close() }

// 带 context + error（最灵活）
func (d *Database) Shutdown(ctx context.Context) error { return d.conn.Close() }
```

带超时的关闭：

```go
ctx, cancel := context.WithTimeout(context.Background(), 30*time.Second)
defer cancel()

report := injector.ShutdownWithContext(ctx)
```

## 调试

### 列出服务

```go
services := do.ListProvidedServices(injector)
for _, svc := range services {
    fmt.Printf("%s: %s\n", svc.ScopeName, svc.Service)
}
```

### 解释注入器

```go
explanation := do.ExplainInjector(injector)
fmt.Println(explanation.String())
```

## 从手动 DI 迁移

迁移前（手动方式）：

```go
func main() {
    config := &Config{Port: 8080}
    db := NewDatabase(config)
    userRepo := NewUserRepository(db)
    userService := NewUserService(userRepo)
    api := NewAPI(userService)
}
```

迁移后（使用 do）：

```go
func main() {
    injector := do.New()
    do.Provide(injector, func(i do.Injector) (*Config, error) {
        return &Config{Port: 8080}, nil
    })
    do.Provide(injector, NewDatabase)
    // ... 注册其他服务
    api := do.MustInvoke[*API](injector)
}
```

## 快速参考

### 别名

| 函数                           | 用途               |
| ------------------------------ | ------------------ |
| `do.As[Initial, Alias]()`      | 创建类型别名       |
| `do.AsNamed[Initial, Alias]()` | 创建命名类型别名   |

### 生命周期与健康检查

| 函数                             | 用途                     |
| -------------------------------- | ------------------------ |
| `do.HealthCheck[T]()`            | 检查服务健康状态         |
| `do.HealthCheckNamed()`          | 检查命名服务健康状态     |
| `do.HealthCheckWithContext[T]()` | 带超时的健康检查         |
| `do.Shutdown[T]()`               | 优雅关闭服务             |
| `do.ShutdownNamed()`             | 关闭命名服务             |
| `do.ShutdownWithContext[T]()`    | 带超时关闭               |
| `do.MustShutdown[T]()`           | 关闭（错误时 panic）     |

### 容器管理

| 函数             | 用途                     |
| ---------------- | ------------------------ |
| `do.New()`       | 创建新的根容器           |
| `do.NewWithOpts()` | 带选项创建容器         |
| `injector.Scope()` | 创建子作用域           |

### 调试

| 函数                              | 用途                               |
| --------------------------------- | ---------------------------------- |
| `do.ExplainInjector()`            | 可视化作用域树和服务               |
| `do.ExplainService[T]()`          | 获取服务详情和依赖                 |
| `do.NameOf[T]()`                  | 获取服务名称（慎用）               |
| `injector.ListProvidedServices()` | 列出所有可用服务                   |
| `injector.ListInvokedServices()`  | 仅列出已调用的服务                 |
