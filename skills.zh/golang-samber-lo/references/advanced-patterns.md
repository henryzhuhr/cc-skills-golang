# 高级模式

## 组合转换

链式调用 lo 函数来构建多步骤管道。每个函数返回一个新集合，作为下一个函数的输入。

```go
// 管道：提取活跃用户的邮箱并按角色分组
emailsByRole := lo.GroupBy(
    lo.Map(
        lo.Filter(users, func(u User, _ int) bool {
            return u.Active && u.EmailVerified
        }),
        func(u User, _ int) UserEmail {
            return UserEmail{Role: u.Role, Email: u.Email}
        },
    ),
    func(ue UserEmail, _ int) string {
        return ue.Role
    },
)
```

对于长链，拆分为命名的中间变量以提高可读性：

```go
active := lo.Filter(users, func(u User, _ int) bool {
    return u.Active
})
names := lo.Map(active, func(u User, _ int) string {
    return u.Name
})
unique := lo.Uniq(names)
```

## lo + 标准库互操作

当标准库已覆盖该操作时优先使用标准库 — `lo` 的价值在于标准库未提供的函数式转换。

| 操作 | 标准库（优先） | lo（标准库不足时使用） |
| --- | --- | --- |
| Contains | `slices.Contains(s, v)` | `lo.ContainsBy(s, fn)` — 基于谓词 |
| Sort | `slices.SortFunc(s, cmp)` | —（lo 不提供 sort） |
| Keys | `maps.Keys(m)` | `lo.UniqKeys(m)` — 去重后的键 |
| Clone | `slices.Clone(s)` | `lo.Map(s, fn)` — 需要在克隆时转换 |
| Min/Max | `slices.Min(s)` | `lo.MinBy(s, fn)` — 按提取函数 |

**经验法则：** 如果 `slices.*` 或 `maps.*` 能满足需求，就用它们。当需要谓词、转换、分组或错误变体时，再使用 `lo`。

## lo + samber/mo 集成

`samber/mo` 提供 Monad 类型（Option、Result、Either）。它们可以自然地与 lo 组合：

```go
// 过滤具有有效可选邮箱的用户
validEmails := lo.FilterMap(users, func(u User, _ int) (string, bool) {
    email, ok := u.Email.Get()  // mo.Option[string]
    return email, ok
})

// 带 Result 的 Map — 收集成功的结果
results := lo.FilterMap(urls, func(url string, _ int) (Response, bool) {
    res := fetchURL(url)  // 返回 mo.Result[Response]
    val, err := res.Get()
    return val, err == nil
})
```

## 迭代器模式（loi）

需要 Go 1.23+。惰性迭代器避免中间分配。

### 急切与惰性对比

```go
// 急切 — 分配 2 个中间切片
result := lo.Map(lo.Filter(bigSlice, filterFn), mapFn)

// 惰性 — 零中间分配
for v := range loi.Map(loi.Filter(bigSlice, filterFn), mapFn) {
    process(v)
}
```

### 构建惰性管道

```go
// 惰性管道：filter → map → 取前 10 个
pipeline := loi.Take(
    loi.Map(
        loi.Filter(records, func(r Record) bool {
            return r.Score > 0.8
        }),
        func(r Record) string {
            return r.Name
        },
    ),
    10,
)

// 使用 range 消费
for name := range pipeline {
    fmt.Println(name)
}
```

## 性能敏感模式

### 何时从 lo 切换到 lom

**触发条件：** `go tool pprof -alloc_objects` 显示 `lo.Filter` 或 `lo.Map` 是热路径中的主要分配者。

```go
// 之前 — 每次调用都分配新切片
filtered := lo.Filter(events, isValid)

// 之后 — 零分配，原地修改
events = lom.Filter(events, isValid)
// 警告：'events' 已被修改。原始数据丢失。
```

### 并行转换

**触发条件：** `go tool pprof -cpu` 显示转换函数在大数据集上主导 CPU 使用。

```go
// 从顺序切换到并行
results := lop.Map(largeSlice, expensiveTransform)
```

## 使用 lo 进行测试

lo 辅助函数简化了测试数据生成和断言：

```go
// 生成测试夹具
users := lo.Times(100, func(i int) User {
    return User{ID: i, Name: fmt.Sprintf("user-%d", i)}
})

// 断言子集关系
assert.True(t, lo.Every(expected, lo.Map(actual, extractID)))

// 生成随机测试数据
ids := lo.Times(50, func(_ int) string {
    return lo.RandomString(16, lo.AlphanumericCharset)
})

// 快速频率检查
counts := lo.CountValues(results)
assert.Equal(t, 3, counts["success"])
```

## 切片到映射的转换

常见模式：将切片转换为查找映射。

```go
// 按 ID
userByID := lo.SliceToMap(users, func(u User) (int, User) {
    return u.ID, u
})

// 按键函数
userByEmail := lo.KeyBy(users, func(u User) string {
    return u.Email
})

// 一次遍历完成 Filter + 转换
activeByID := lo.FilterSliceToMap(users, func(u User) (int, User, bool) {
    return u.ID, u, u.Active
})
```
