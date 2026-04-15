# 手动构造器注入

手动 DI 是最简单的方式 - 通过构造器传递依赖。没有库，没有魔法。

## 完整应用示例

```go
func main() {
    ctx, stop := signal.NotifyContext(context.Background(), os.Interrupt)
    defer stop()

    // 第 1 层：配置
    cfg := LoadConfig()
    logger := slog.New(slog.NewJSONHandler(os.Stdout, nil))

    // 第 2 层：基础设施
    db, err := postgres.Connect(cfg.DatabaseURL)
    if err != nil {
        logger.Error("database connection failed", "error", err)
        os.Exit(1)
    }
    defer db.Close()

    cache := redis.NewClient(cfg.RedisURL)
    defer cache.Close()

    mailer := smtp.NewMailer(cfg.SMTPAddr)

    // 第 3 层：仓库
    userRepo := postgres.NewUserRepository(db)
    orderRepo := postgres.NewOrderRepository(db)

    // 第 4 层：服务
    userSvc := service.NewUserService(userRepo, cache, mailer, logger)
    orderSvc := service.NewOrderService(orderRepo, userSvc, logger)
    paymentSvc := service.NewPaymentService(orderRepo, cfg.StripeKey, logger)

    // 第 5 层：传输层
    handler := http.NewHandler(userSvc, orderSvc, paymentSvc, logger)
    server := http.NewServer(cfg.Port, handler)

    // 运行
    go server.ListenAndServe()
    <-ctx.Done()
    server.Shutdown(context.Background())
}
```

## 何时适合手动 DI

- 小到中型项目（少于 15 个服务）
- 依赖图简单、层次清晰
- 不需要延迟加载或生命周期管理
- 团队偏好显式、可见的装配方式

## 何时手动 DI 会失去优势

- 增加一个新服务意味着要修改 `main()`，还要保证装配顺序正确
- 生命周期管理（健康检查、优雅关闭）必须用 `defer` 手工实现
- 没有延迟初始化 - 所有服务都会在启动时创建，即使根本不会使用
- 跨切关注点（日志、追踪）必须贯穿每个构造器
- 当服务数达到 30+ 时，装配代码会变得脆弱且难以维护

对于小型项目（少于 15 个服务），手动 DI SHOULD 作为默认方案。依赖 MUST 按顺序初始化 - 先基础设施，再仓库，然后服务，最后传输层。
