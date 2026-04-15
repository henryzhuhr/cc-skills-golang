# 代码风格细节

## 提取复杂条件

当 `if` 条件跨越多个操作数时，请提取为具名布尔变量：

```go
// Good — 自解释
isAdmin := user.Role == RoleAdmin
isOwner := resource.OwnerID == user.ID
hasOverride := permissions.Contains(PermOverride)
if isAdmin || isOwner || hasOverride {
    allow()
}

// Bad — 一大墙逻辑
if user.Role == RoleAdmin || resource.OwnerID == user.ID || permissions.Contains(PermOverride) {
    allow()
}
```

**例外：** 当最后一个条件涉及昂贵处理时，请保留内联，以受益于短路求值：

```go
// Good — 尽可能避免昂贵操作
if isAdmin || isOwner || expensivePermissionCheck(user, resource) {
    allow()
}

// Wasteful — 总是会执行昂贵检查
canOverride := expensivePermissionCheck(user, resource)
if isAdmin || isOwner || canOverride {
    allow()
}
```

## 值与指针参数

这里讨论的是**函数参数**，不是方法接收者（接收者规则请参见 `samber/cc-skills-golang@golang-structs-interfaces` 技能）。

小型、固定大小的类型请按值传递 - 字符串在内部本来就是一个（指针，长度）对：

```go
// Good — 值类型按值传递
func FormatUser(name string, age int, createdAt time.Time) string

// Good — 需要修改时使用指针
func PopulateDefaults(cfg *Config)

// Good — 当 nil 有意义时使用指针（可选字段更新）
func UpdateUser(ctx context.Context, id string, name *string) error

// Bad — 没有理由就用指针
func Greet(name *string) string
```

**何时使用指针**：

- 函数会**修改**该值
- 结构体**很大**（约 128+ 字节）- 可避免复制开销
- **Nil 有语义**（可选/可空参数）

**何时不要使用指针**：

- `string`、`int`、`bool`、`float64`、`time.Time` - 按值传递
- 对小结构体的只读访问 - 按值传递（缓存局部性更好）
- “只是为了省内存” - 值复制的开销可以忽略；栈分配很快

**在需要强性能时的内存访问权衡**：

- **值（无指针）**：栈分配，对小类型而言 CPU 缓存局部性极佳，没有间接访问成本。只有在复制大结构体时才会变慢。
- **指针**：多一次解引用（在现代 CPU 上几乎可以忽略），但如果目标数据不在缓存中，就可能出现缓存未命中。对于复制成本占主导的大结构体（>~128 字节）来说是必须的。
- **经验法则**：对于小于约 128 字节且只读访问的结构体，值传递通常因为缓存局部性更快。对于修改或大结构体，指针更优。拿不准时就做基准测试。

-> 有关指针与值**接收者**规则，请参见 `samber/cc-skills-golang@golang-structs-interfaces` 技能。
