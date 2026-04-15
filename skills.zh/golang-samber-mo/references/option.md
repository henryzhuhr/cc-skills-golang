# Option[T] API 参考

## 构造函数

| 函数 | 描述 |
| --- | --- |
| `mo.Some[T](value T)` | 创建包含值的 Option |
| `mo.None[T]()` | 创建值不存在的 Option |
| `mo.TupleToOption[T](value T, ok bool)` | 转换 (value, bool) 元组——ok 为 true 时返回 Some，否则返回 None |
| `mo.EmptyableToOption[T](value T)` | 当值等于其零值时返回 None，否则返回 Some |
| `mo.PointerToOption[T](value *T)` | 指针为 nil 时返回 None，否则返回 Some(\*value) |

## 查询方法

| 方法 | 返回值 | 描述 |
| --- | --- | --- |
| `IsPresent()` / `IsSome()` | `bool` | 值存在时为 true |
| `IsAbsent()` / `IsNone()` | `bool` | 值缺失时为 true |
| `Size()` | `int` | 存在时为 1，不存在时为 0 |
| `Get()` | `(T, bool)` | 值和存在性指示符 |
| `MustGet()` | `T` | 返回值或 panic——仅在 `mo.Do` 内使用 |

## 值提取

| 方法 | 返回值 | 描述 |
| --- | --- | --- |
| `OrElse(fallback T)` | `T` | 存在时返回值，否则返回回退值 |
| `OrEmpty()` | `T` | 存在时返回值，否则返回零值 |
| `ToPointer()` | `*T` | 指向值的指针，不存在时为 nil |

## 转换

### Map —— 值存在时进行转换

```go
opt := mo.Some(42)
doubled := opt.Map(func(v int) (int, bool) {
    return v * 2, true  // (新值, 保持为 Some)
})
// Some(84)

// 返回 false 以转换为 None
filtered := opt.Map(func(v int) (int, bool) {
    return v, v > 100  // None，因为 42 <= 100
})
```

**Go 的限制：** Option.Map 接受 `func(T) (T, bool)`——输入和输出类型必须是相同的 `T`。bool 控制结果是 Some 还是 None。要改变类型（如 `Option[int]` 到 `Option[string]`），请使用子包 `option.Map`——请参阅 [流水线参考](./pipelines.md)。

### MapValue —— 无过滤的转换

```go
opt := mo.Some(42)
doubled := opt.MapValue(func(v int) int { return v * 2 })
// Some(84) —— 如果输入是 Some 则始终为 Some，无需 bool
```

与 Map 不同，MapValue 的回调仅返回 `T`（而非 `(T, bool)`），因此无法转换为 None。

### MapNone —— 不存在时提供值

```go
opt := mo.None[int]()
filled := opt.MapNone(func() (int, bool) {
    return 42, true  // 提供默认值作为 Some
})
// Some(42)
```

### FlatMap —— 链式组合 Option（同类型）

```go
func findUser(id string) mo.Option[User] { ... }
func refreshUser(u User) mo.Option[User] { ... }

refreshed := findUser("123").FlatMap(func(u User) mo.Option[User] {
    return refreshUser(u)  // 同类型：Option[User] -> Option[User]
})
```

**Go 的限制：** 直接 `.FlatMap` 要求 `func(T) Option[T]`——输入和输出类型相同。对于改变类型的链式调用（如 `Option[User]` 到 `Option[string]`），请使用子包的 `option.FlatMap` 或 `mo.Do` 记号。

### Match —— 处理两种情况

```go
opt.Match(
    func(v int) (int, bool) {
        fmt.Println("Got:", v)
        return v, true       // 保持为 Some
    },
    func() (int, bool) {
        fmt.Println("Empty!")
        return 0, false       // 保持为 None
    },
)
```

### ForEach —— 对存在的值执行副作用

```go
opt.ForEach(func(v int) {
    fmt.Println("Value:", v)  // 仅在存在时执行
})
```

## 相等性

```go
mo.Some(42).Equal(mo.Some(42))  // true
mo.Some(42).Equal(mo.None[int]())  // false
mo.None[int]().Equal(mo.None[int]())  // true
```

## 序列化

Option 实现了多种编码接口：

| 接口 | 行为 |
| --- | --- |
| `json.Marshaler` / `json.Unmarshaler` | Some(42) -> `42`，None -> `null` |
| `encoding.TextMarshaler` / `TextUnmarshaler` | 文本编码/解码 |
| `encoding.BinaryMarshaler` / `BinaryUnmarshaler` | 二进制编码/解码 |
| `encoding/gob.GobEncoder` / `GobDecoder` | Gob 编码/解码 |

## 数据库支持

Option 实现了 `sql.Scanner` 和 `driver.Valuer`：

```go
type User struct {
    ID    int
    Phone mo.Option[string]  // 可空列
}

// 扫描
err := row.Scan(&u.ID, &u.Phone)

// 插入
_, err := db.Exec("INSERT INTO users (id, phone) VALUES ($1, $2)", u.ID, u.Phone)
```

## Go 1.24+ omitzero 支持

```go
type Response struct {
    Data    string            `json:"data"`
    Extra   mo.Option[string] `json:"extra,omitzero"`  // None 时省略
}
```

`IsZero()` 在 Option 为 None 时返回 true，从而启用 `omitzero` JSON 标签。
