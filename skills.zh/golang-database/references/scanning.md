# 结构体扫描与可为 NULL 的列

## 使用 sqlx 进行结构体扫描

为 struct 字段添加 `db:"column_name"` 标签以供 sqlx 使用：

```go
type User struct {
    ID        int64      `db:"id"`
    Name      string     `db:"name"`
    Email     string     `db:"email"`
    DeletedAt *time.Time `db:"deleted_at"` // 可为 NULL
}

// 单行
var user User
err := db.GetContext(ctx, &user, "SELECT id, name, email, deleted_at FROM users WHERE id = $1", id)

// 多行
var users []User
err := db.SelectContext(ctx, &users, "SELECT id, name, email, deleted_at FROM users WHERE active = true")
```

## 使用 pgx 进行结构体扫描

在 pgx（v5+）中，使用 `pgx.CollectRows` 做自动结构体映射：

```go
rows, err := pool.Query(ctx, "SELECT id, name, email FROM users WHERE active = true")
if err != nil {
    return fmt.Errorf("querying users: %w", err)
}
users, err := pgx.CollectRows(rows, pgx.RowToStructByName[User])
```

## JSON 序列化

数据库和 JSON 的结构体标签可以一起工作。指针字段在数据库中为 NULL 时，会在 JSON 中序列化为 `null`：

```go
type User struct {
    ID        int64      `db:"id"         json:"id"`
    Name      string     `db:"name"       json:"name"`
    Email     string     `db:"email"      json:"email"`
    Bio       *string    `db:"bio"        json:"bio,omitempty"` // NULL → 在 JSON 中省略
    DeletedAt *time.Time `db:"deleted_at" json:"deleted_at"`    // NULL → 在 JSON 中为 null
}
```

## 可为 NULL 的列

从最推荐到最不推荐，共三种方式：

**1. 指针字段（推荐）** - 简洁，并且能很好地配合 JSON 序列化：

```go
type User struct {
    ID        int64      `db:"id"    json:"id"`
    Name      string     `db:"name"  json:"name"`
    DeletedAt *time.Time `db:"deleted_at" json:"deleted_at"` // NULL 时为 nil
}
// 检查：if user.DeletedAt != nil { ... }
```

**2. `sql.NullXxx` 类型** 或 `sql.Null[T]` 泛型 - 显式但冗长，并且需要自定义 JSON 序列化：

```go
type User struct {
    ID        int64          `db:"id"`
    Bio       sql.NullString `db:"bio"`
}
// 检查：if user.Bio.Valid { use(user.Bio.String) }
```

**3. 在 SQL 中使用 `COALESCE`** - 将 NULL 处理移到查询里：

```sql
SELECT id, COALESCE(bio, '') AS bio FROM users WHERE id = $1
```
