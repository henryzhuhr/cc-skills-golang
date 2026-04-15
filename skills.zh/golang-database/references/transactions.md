# 事务、隔离级别与锁

## 基础事务模式

```go
tx, err := db.BeginTxx(ctx, nil) // 默认隔离级别（READ COMMITTED）
if err != nil {
    return fmt.Errorf("beginning transaction: %w", err)
}
defer tx.Rollback() // 如果已经提交，则无操作

// ... 使用 tx 执行查询 ...

if err := tx.Commit(); err != nil {
    return fmt.Errorf("committing transaction: %w", err)
}
```

## 自定义隔离级别

```go
tx, err := db.BeginTxx(ctx, &sql.TxOptions{
    Isolation: sql.LevelSerializable, // 最强保证
})
```

| 级别 | 适用场景 |
| --- | --- |
| `LevelReadCommitted` | 默认值 - 适合大多数操作 |
| `LevelRepeatableRead` | 事务内需要一致读取 |
| `LevelSerializable` | 金融操作、库存，以及任何需要严格一致性的场景 |

## `SELECT FOR UPDATE` - 防止竞态条件

```go
var balance int
err := tx.GetContext(ctx, &balance, "SELECT balance FROM accounts WHERE id = $1 FOR UPDATE", accountID)
// 行会被锁定直到 `tx.Commit()` 或 `tx.Rollback()`
```

当你读取一个值、基于它计算一些东西，然后再写回时，就应使用 `FOR UPDATE`。如果没有这个锁，并发事务可能会读取到过时的数据。

## 锁定变体

| 子句 | 效果 |
| --- | --- |
| `FOR UPDATE` | 锁定行以便写入 - 其他事务会在同一行上阻塞 |
| `FOR UPDATE NOWAIT` | 效果相同，但不会等待，而是立即失败 |
| `FOR SHARE` | 锁定行以便读取 - 阻止写入，但允许其他读取 |
