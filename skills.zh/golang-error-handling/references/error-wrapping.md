# 错误包装与检查

## 使用 `%w` 包装错误

包装会把原始错误保存在一条链中，调用方可以用 `errors.Is` 和 `errors.As` 检查它。错误应该在每一层都进行包装，从而构建出一条可读的错误链。

```go
// ✓ 正确：带上下文包装，保留错误链
func (s *UserService) GetUser(id string) (*User, error) {
    user, err := s.repo.FindByID(id)
    if err != nil {
        return nil, fmt.Errorf("getting user %s: %w", id, err)
    }
    return user, nil
}
```

### `%w` 与 `%v`：控制暴露

在模块内部使用 `%w` 以保留错误链。在公共 API 或系统边界使用 `%v`，以防调用方依赖内部错误类型。

```go
// 内部层：通过包装保留错误链
func (r *repo) fetch(id string) error {
    return fmt.Errorf("querying database: %w", err)
}

// 公共 API 边界：在这里断开链条以隐藏内部实现
func (s *PublicService) GetItem(id string) error {
    err := s.repo.fetch(id)
    if err != nil {
        return fmt.Errorf("item unavailable: %v", err) // 使用 %v，调用方无法解包
    }
    return nil
}
```

## 检查错误：`errors.Is` 和 `errors.As`

### `errors.Is` - 与哨兵值匹配

```go
// ✗ 不佳：直接比较会在错误被包装后失效
if err == sql.ErrNoRows {

// ✓ 正确：会遍历整个错误链
if errors.Is(err, sql.ErrNoRows) {
    return nil, ErrNotFound
}
```

### `errors.As` - 从链中提取类型错误

```go
// ✗ 不佳：类型断言在错误被包装后会失效
if ve, ok := err.(*ValidationError); ok {

// ✓ 正确：会遍历整个错误链
var ve *ValidationError
if errors.As(err, &ve) {
    log.Printf("validation failed on field %s: %s", ve.Field, ve.Msg)
}
```

## 使用 `errors.Join` 合并错误

`errors.Join`（Go 1.20+）会把多个彼此独立的错误合并成一个。合并后的错误同样可以与 `errors.Is` 和 `errors.As` 配合使用，每个内部错误都能被检查。

### 用例：验证多个字段

```go
func validateUser(u User) error {
    var errs []error

    if u.Name == "" {
        errs = append(errs, errors.New("name is required"))
    }
    if u.Email == "" {
        errs = append(errs, errors.New("email is required"))
    }

    return errors.Join(errs...) // 如果 errs 为空则返回 nil
}
```

### 用例：具有独立失败的并行操作

```go
func closeAll(closers ...io.Closer) error {
    var errs []error
    for _, c := range closers {
        if err := c.Close(); err != nil {
            errs = append(errs, err)
        }
    }
    return errors.Join(errs...)
}
```

### `errors.Is` 可以穿透合并后的错误

```go
err := errors.Join(ErrNotFound, ErrUnauthorized)

errors.Is(err, ErrNotFound)    // 为真
errors.Is(err, ErrUnauthorized) // 为真
```
