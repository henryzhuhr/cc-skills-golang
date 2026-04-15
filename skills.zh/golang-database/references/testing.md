# 测试数据库代码

## 使用 Mock 的单元测试

定义一个仓库接口，这样业务逻辑就可以在没有数据库的情况下测试。使用 `testify/mock` 来 mock 这个接口：

```go
// 仓库接口 - 契约
type UserRepository interface {
    GetByID(ctx context.Context, id int64) (*User, bool, error)
    Create(ctx context.Context, user *User) error
}

// 生产实现
type pgUserRepository struct {
    db *sqlx.DB
}

func (r *pgUserRepository) GetByID(ctx context.Context, id int64) (*User, bool, error) {
    var user User
    err := r.db.GetContext(ctx, &user, "SELECT id, name, email FROM users WHERE id = $1", id)
    if err != nil {
        if errors.Is(err, sql.ErrNoRows) {
            return nil, false, nil
        }
        return nil, false, fmt.Errorf("querying user %d: %w", id, err)
    }
    return &user, true, nil
}
```

### 用于服务层测试的 Mock

```go
type mockUserRepo struct {
    mock.Mock
}

func (m *mockUserRepo) GetByID(ctx context.Context, id int64) (*User, error) {
    args := m.Called(ctx, id)
    if args.Get(0) == nil {
        return nil, args.Error(1)
    }
    return args.Get(0).(*User), args.Error(1)
}

func TestUserService_GetUser(t *testing.T) {
    repo := new(mockUserRepo)
    svc := NewUserService(repo)

    expected := &User{ID: 1, Name: "Alice", Email: "alice@example.com"}
    repo.On("GetByID", mock.Anything, int64(1)).Return(expected, nil)

    user, err := svc.GetUser(context.Background(), 1)
    require.NoError(t, err)
    assert.Equal(t, expected, user)
    repo.AssertExpectations(t)
}

func TestUserService_GetUser_NotFound(t *testing.T) {
    repo := new(mockUserRepo)
    svc := NewUserService(repo)

    repo.On("GetByID", mock.Anything, int64(999)).Return(nil, ErrUserNotFound)

    user, err := svc.GetUser(context.Background(), 999)
    assert.Nil(t, user)
    assert.ErrorIs(t, err, ErrUserNotFound)
}
```

单元测试验证业务逻辑，而不是 SQL 正确性。它们运行快速，并且不依赖外部环境。

## 用于查询级测试的 sqlmock

当你需要在不连接真实数据库的情况下验证确切 SQL 时，请使用 [DATA-DOG/go-sqlmock](https://github.com/DATA-DOG/go-sqlmock)：

```go
func TestGetByID_sqlmock(t *testing.T) {
    db, mock, err := sqlmock.New()
    require.NoError(t, err)
    defer db.Close()

    sqlxDB := sqlx.NewDb(db, "postgres")
    repo := &pgUserRepository{db: sqlxDB}

    rows := sqlmock.NewRows([]string{"id", "name", "email"}).
        AddRow(1, "Alice", "alice@example.com")
    mock.ExpectQuery("SELECT id, name, email FROM users WHERE id = \\$1").
        WithArgs(1).
        WillReturnRows(rows)

    user, err := repo.GetByID(context.Background(), 1)
    require.NoError(t, err)
    assert.Equal(t, "Alice", user.Name)
    assert.NoError(t, mock.ExpectationsWereMet())
}
```

`sqlmock` 适合验证查询结构和错误处理路径，但它不能验证 SQL 是否与真实数据库模式匹配。

## 集成测试

集成测试运行在真实数据库上。用构建标签隔离它们，这样 `go test ./...` 默认会跳过：

```go
//go:build integration

package repository_test

import (
    "testing"
    "github.com/stretchr/testify/suite"
)

type UserRepoSuite struct {
    suite.Suite
    db *sqlx.DB
    tx *sqlx.Tx
}

func (s *UserRepoSuite) SetupSuite() {
    dsn := os.Getenv("TEST_DATABASE_URL") // 例如 postgres://test:test@localhost:5432/testdb?sslmode=disable
    db, err := sqlx.Connect("postgres", dsn)
    s.Require().NoError(err)
    s.db = db
    // 如有需要，在这里运行迁移
}

func (s *UserRepoSuite) TearDownSuite() {
    s.db.Close()
}

func (s *UserRepoSuite) SetupTest() {
    tx, err := s.db.Beginx()
    s.Require().NoError(err)
    s.tx = tx
}

func (s *UserRepoSuite) TearDownTest() {
    s.tx.Rollback() // 回滚所有变更 - 每个测试都从干净状态开始
}

func (s *UserRepoSuite) TestCreateAndGet() {
    repo := NewUserRepository(s.tx)
    user := &User{Name: "Alice", Email: "alice@example.com"}

    err := repo.Create(context.Background(), user)
    s.Require().NoError(err)
    s.NotZero(user.ID)

    got, err := repo.GetByID(context.Background(), user.ID)
    s.Require().NoError(err)
    s.Equal("Alice", got.Name)
}

func TestUserRepoSuite(t *testing.T) {
    suite.Run(t, new(UserRepoSuite))
}
```

运行集成测试：

```bash
go test -tags=integration -v ./internal/repository/...
```

### 使用 testcontainers-go 搭建测试数据库

对于没有预先存在数据库的 CI 环境：

```go
func (s *UserRepoSuite) SetupSuite() {
    ctx := context.Background()
    container, err := postgres.Run(ctx, "postgres:16-alpine",
        postgres.WithDatabase("testdb"),
        postgres.WithUsername("test"),
        postgres.WithPassword("test"),
        testcontainers.WithWaitStrategy(
            wait.ForLog("database system is ready to accept connections").
                WithOccurrence(2).
                WithStartupTimeout(30*time.Second),
        ),
    )
    s.Require().NoError(err)
    s.container = container

    connStr, err := container.ConnectionString(ctx, "sslmode=disable")
    s.Require().NoError(err)
    s.db, err = sqlx.Connect("postgres", connStr)
    s.Require().NoError(err)
}
```

## 该测试什么

| 内容 | 单元测试（mock） | 集成测试 |
| --- | :--------------: | :--------------: |
| 业务逻辑 |        ✓         |                  |
| SQL 正确性 |                  |        ✓         |
| 错误路径（未找到） |        ✓         |        ✓         |
| 事务边界 |                  |        ✓         |
| NULL 处理往返 |                  |        ✓         |
| 约束违规 |                  |        ✓         |
| 查询性能 |                  | ✓（配合 EXPLAIN） |

单元测试必须使用 mock（接口 mock 或 sqlmock） - 不要连接真实数据库。集成测试必须使用构建标签（`//go:build integration`）与单元测试分离。集成测试应使用 testcontainers-go，在 CI 中获得可复现的数据库环境。绝不要对生产数据库做测试。

→ 参见 `samber/cc-skills-golang@golang-testing` 技能，了解通用测试模式和 CI 配置。
