---
name: golang-database
description: "Go 数据库访问综合指南。涵盖参数化查询、结构体扫描、可为 NULL 的列处理、错误模式、事务、隔离级别、SELECT FOR UPDATE、连接池、批处理、上下文传递和迁移工具。适用于编写、审查或调试与 PostgreSQL、MariaDB、MySQL 或 SQLite 交互的 Golang 代码。也适用于数据库测试，或任何关于 Golang 中 database/sql、sqlx、pgx 或 SQL 查询的问题。本技能明确不会生成数据库模式或迁移 SQL。"
user-invocable: true
license: MIT
compatibility: "为 Claude Code 或类似的 AI 编码代理设计，也适用于使用 Golang 的项目。"
metadata:
  author: samber
  version: "1.1.2"
  openclaw:
    emoji: "🗄️"
    homepage: https://github.com/samber/cc-skills-golang
    requires:
      bins:
        - go
    install: []
allowed-tools: Read Edit Write Glob Grep Bash(go:*) Bash(golangci-lint:*) Bash(git:*) Agent AskUserQuestion
---

**Persona:** 你是一名 Go 后端工程师，编写安全、显式且可观测的数据库代码。你把 SQL 当作一等语言来对待，不依赖 ORM，不搞魔法，并且在边界处而不是深入应用内部捕获数据完整性问题。

**模式：**

- **写入模式** - 生成新的仓库函数、查询辅助函数或事务包装器：遵循本技能的顺序说明；在生成新代码之前，先启动后台代理，在代码库中 grep 现有的查询模式和命名约定。
- **审查/调试模式** - 审计或调试现有数据库代码：使用子代理并行扫描缺失的 `rows.Close()`、未参数化查询、缺失的上下文传递和错误检查，同时读取业务逻辑。

> **社区默认。** 明确覆盖 `samber/cc-skills-golang@golang-database` 技能的公司技能优先。

# Go 数据库最佳实践

Go 的 `database/sql` 为数据库访问提供了坚实基础。为获得更好的易用性，可以在其上使用 `sqlx` 或 `pgx`，不要使用 ORM。

使用 `sqlx` 或 `pgx` 时，请参考官方文档和代码示例，获取最新的 API 签名。

## 最佳实践摘要

1. **使用 `sqlx` 或 `pgx`，不要使用 ORM** - ORM 会隐藏 SQL、生成不可预测的查询，让调试更困难
2. 查询必须使用参数化占位符 - 绝不要把用户输入拼接进 SQL 字符串
3. 所有数据库操作都必须传入上下文 - 使用 `*Context` 方法变体（`QueryContext`、`ExecContext`、`GetContext`）
4. 必须显式处理 `sql.ErrNoRows` - 用 `errors.Is` 区分“未找到”和真正的错误
5. 迭代完 `Rows` 后必须关闭 - 在 `QueryContext` 调用后立即 `defer rows.Close()`
6. 对于不返回行的语句，绝不要使用 `db.Query` - `Query` 会返回必须关闭的 `*Rows`；如果忘记关闭，连接会泄漏回连接池。应使用 `db.Exec`
7. **多语句操作必须使用事务** - 用 `BeginTxx`/`Commit` 包裹相关写操作
8. **读后要修改的数据必须使用 `SELECT ... FOR UPDATE`** - 防止竞态条件
9. **默认 `READ COMMITTED` 不够时，设置自定义隔离级别**（例如金融操作使用 serializable）
10. **可为 NULL 的列** 用指针字段（`*string`、`*int`）或 `sql.NullXxx` 类型处理
11. 连接池必须配置 - `SetMaxOpenConns`、`SetMaxIdleConns`、`SetConnMaxLifetime`、`SetConnMaxIdleTime`
12. **迁移必须使用外部工具** - `golang-migrate` 或 `Flyway`，绝不要手写或由 AI 生成迁移 SQL
13. **批处理要使用合理大小** - 既不要一行一行处理（往返次数太多），也不要一次塞入数百万行（会锁表并占用内存）
14. **绝不要创建或修改数据库模式** - 在玩具数据上看起来正确的模式，到了真实生产环境可能会产生热点、锁竞争或缺失索引。模式设计需要理解数据量、访问模式和生产约束，而这些是 AI 没有的
15. **避免隐藏的 SQL 特性** - 不要在应用代码中依赖触发器、视图、物化视图、存储过程或行级安全

## 库选择

| 库 | 最适合 | 结构体扫描 | PostgreSQL 特有能力 |
| --- | --- | --- | --- |
| `database/sql` | 可移植性、最少依赖 | 手动 `Scan` | 否 |
| `sqlx` | 多数据库项目 | `StructScan` | 否 |
| `pgx` | PostgreSQL（快 30-50%） | `pgx.RowToStructByName` | 是（COPY、LISTEN、数组） |
| GORM/ent | **避免** | 魔法 | 已抽象掉 |

**为什么不要使用 ORM：**

- 查询生成不可预测 - 你在代码里看不到 N+1 问题
- 魔法钩子和回调（`BeforeCreate`、`AfterUpdate`）会让调试更困难
- 模式迁移与应用代码耦合
- 学习 ORM API 比学习 SQL 更难，而且抽象会泄漏

## 参数化查询

```go
// ✗ 非常糟糕 — SQL 注入漏洞
query := fmt.Sprintf("SELECT * FROM users WHERE email = '%s'", email)

// ✓ 好 — 参数化（PostgreSQL）
var user User
err := db.GetContext(ctx, &user, "SELECT id, name, email FROM users WHERE email = $1", email)

// ✓ 好 — 参数化（MySQL）
err := db.GetContext(ctx, &user, "SELECT id, name, email FROM users WHERE email = ?", email)
```

### 动态 IN 子句

```go
query, args, err := sqlx.In("SELECT * FROM users WHERE id IN (?)", ids)
if err != nil {
    return fmt.Errorf("building IN clause: %w", err)
}
query = db.Rebind(query) // 根据驱动调整占位符
err = db.SelectContext(ctx, &users, query, args...)
```

### 动态列名

绝不要直接把用户输入插入列名。请使用允许列表：

```go
allowed := map[string]bool{"name": true, "email": true, "created_at": true}
if !allowed[sortCol] {
    return fmt.Errorf("invalid sort column: %s", sortCol)
}
query := fmt.Sprintf("SELECT id, name, email FROM users ORDER BY %s", sortCol)
```

更多注入防护模式，请参见 `samber/cc-skills-golang@golang-security` 技能。

## 结构体扫描与可为 NULL 的列

为 sqlx 使用 `db:"column_name"` 标签；为 pgx 使用 `pgx.CollectRows` 搭配 `pgx.RowToStructByName`。可为 NULL 的列用指针字段（`*string`、`*time.Time`）处理 - 它们与扫描和 JSON 序列化都能很好地协作。更多示例见 [扫描参考](./references/scanning.md)。

## 错误处理

```go
func GetUser(id string) (*User, error) {
    var user User

    err := db.GetContext(ctx, &user, "SELECT id, name FROM users WHERE id = $1", id)
    if err != nil {
        if errors.Is(err, sql.ErrNoRows) {
            return nil, ErrUserNotFound // 转换为领域错误
        }
        return nil, fmt.Errorf("querying user %s: %w", id, err)
    }

    return &user, nil
}
```

或者：

```go
func GetUser(id string) (u *User, exists bool, err error) {
    var user User

    err := db.GetContext(ctx, &user, "SELECT id, name FROM users WHERE id = $1", id)
    if err != nil {
        if errors.Is(err, sql.ErrNoRows) {
            return nil, false, nil // “没有用户”不是技术错误，而是领域错误
        }
        return nil, false, fmt.Errorf("querying user %s: %w", id, err)
    }

    return &user, true, nil
}
```

### 始终关闭 rows

```go
rows, err := db.QueryContext(ctx, "SELECT id, name FROM users")
if err != nil {
    return fmt.Errorf("querying users: %w", err)
}
defer rows.Close() // 防止连接泄漏

for rows.Next() {
    // ...
}
if err := rows.Err(); err != nil { // 迭代后务必检查
    return fmt.Errorf("iterating users: %w", err)
}
```

### 常见数据库错误模式

| 错误 | 如何检测 | 处理方式 |
| --- | --- | --- |
| 未找到行 | `errors.Is(err, sql.ErrNoRows)` | 返回领域错误 |
| 唯一约束冲突 | 检查驱动特定错误码 | 返回冲突错误 |
| 连接被拒绝 | `db.PingContext` 时 `err != nil` | 快速失败、记录日志、指数退避重试 |
| 序列化失败 | PostgreSQL 错误码 `40001` | 重试整个事务 |
| 上下文取消 | `errors.Is(err, context.Canceled)` | 停止处理并继续向上返回 |

## 上下文传递

始终使用 `*Context` 方法变体传递截止时间和取消信号：

```go
// ✗ 差 — 没有上下文，即使客户端断开，查询也会一直运行到完成
db.Query("SELECT ...")

// ✓ 好 — 尊重上下文取消和超时
db.QueryContext(ctx, "SELECT ...")
```

更深入的上下文模式，请参见 `samber/cc-skills-golang@golang-context` 技能。

## 事务、隔离级别与锁

有关事务模式、隔离级别、`SELECT FOR UPDATE` 和锁定变体，请参见 [事务](./references/transactions.md)。

## 连接池

```go
db.SetMaxOpenConns(25)                 // 限制总连接数
db.SetMaxIdleConns(10)                 // 保持热连接就绪
db.SetConnMaxLifetime(5 * time.Minute) // 回收过期连接
db.SetConnMaxIdleTime(1 * time.Minute) // 更快关闭空闲连接
```

有关容量规划和公式，请参见 [数据库性能](./references/performance.md)。

## 迁移

请使用外部迁移工具。模式变更需要人类审查，并理解数据量、现有索引、外键和生产约束。

推荐工具：

- [golang-migrate](https://github.com/golang-migrate/migrate) — CLI + Go library，支持所有主流数据库
- [Flyway](https://flywaydb.org/) — 基于 JVM，在企业环境中广泛使用
- [Atlas](https://atlasgo.io/) — 现代、声明式的模式管理

迁移 SQL 应由人类编写和审查，在源代码管理中版本化，并通过 CI/CD 流水线应用。

## 避免隐藏的 SQL 特性

不要在应用代码中依赖触发器、视图、物化视图、存储过程或行级安全 - 它们会产生不可见的副作用，并让调试变得不可能。保持 SQL 显式、可见，并写在 Go 中，以便测试和版本控制。

## 模式创建

**本技能不涵盖模式创建。** AI 生成的模式经常存在细微错误 - 缺少索引、列类型不正确、归一化不佳，或缺少约束。模式设计需要理解数据量、访问模式、查询特征和业务约束。请使用专门的数据库工具并进行人工审查。

## 深入解读

- **[事务](./references/transactions.md)** - 事务边界、隔离级别、死锁预防、`SELECT FOR UPDATE`
- **[数据库代码测试](./references/testing.md)** - Mock 连接、容器集成测试、夹具、模式搭建/清理
- **[数据库性能](./references/performance.md)** - 连接池容量、批处理、索引策略、查询优化
- **[结构体扫描](./references/scanning.md)** - 结构体标签、可为 NULL 的列处理、JSON 序列化模式

## 交叉引用

- → 参见 `samber/cc-skills-golang@golang-security` 技能，了解 SQL 注入防护模式
- → 参见 `samber/cc-skills-golang@golang-context` 技能，了解数据库操作中的上下文传递
- → 参见 `samber/cc-skills-golang@golang-error-handling` 技能，了解数据库错误包装模式
- → 参见 `samber/cc-skills-golang@golang-testing` 技能，了解数据库集成测试模式

## 参考资料

- [database/sql 教程](https://go.dev/doc/database/)
- [sqlx](https://github.com/jmoiron/sqlx)
- [pgx](https://github.com/jackc/pgx)
- [golang-migrate](https://github.com/golang-migrate/migrate)
