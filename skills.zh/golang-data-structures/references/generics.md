# 编写泛型数据结构（Go 1.18+）

## 类型约束

使用能满足需求的最严格约束：

| 约束 | 允许的类型 | 用途 |
| --- | --- | --- |
| `any` | 所有类型 | 只负责存取的容器 |
| `comparable` | 支持 `==` 和 `!=` 的类型 | map 键、集合成员判断、去重 |
| `cmp.Ordered` | 数值类型 + `string` | 排序、最小值/最大值、二分查找 |
| 自定义接口 | 领域特定操作 | 专用容器 |

### 自定义约束

```go
// Union constraint — restrict to specific types
type Number interface {
    ~int | ~int64 | ~float64
}

// Method constraint — require specific behavior
type Stringer interface {
    comparable
    String() string
}
```

`~` 前缀会包含所有底层类型匹配的类型（例如，`~int` 会匹配 `type UserID int`）。

## 泛型 Set 示例

```go
type Set[T comparable] map[T]struct{}

func NewSet[T comparable](vals ...T) Set[T] {
    s := make(Set[T], len(vals))
    for _, v := range vals {
        s[v] = struct{}{}
    }
    return s
}

func (s Set[T]) Add(v T)             { s[v] = struct{}{} }
func (s Set[T]) Remove(v T)          { delete(s, v) }
func (s Set[T]) Contains(v T) bool   { _, ok := s[v]; return ok }
func (s Set[T]) Len() int            { return len(s) }

func (s Set[T]) Union(other Set[T]) Set[T] {
    result := NewSet[T]()
    for v := range s {
        result.Add(v)
    }
    for v := range other {
        result.Add(v)
    }
    return result
}
```

## 泛型有序切片

```go
func InsertSorted[T cmp.Ordered](s []T, v T) []T {
    i, _ := slices.BinarySearch(s, v)
    return slices.Insert(s, i, v)
}
```

## 约束组合

通过嵌入接口组合多个约束：

```go
type OrderedStringer interface {
    cmp.Ordered
    fmt.Stringer
}
```

## 何时不要使用泛型

- **只有单一具体类型**——泛型只会增加复杂度，没有收益
- **带类型分支的 `any` 约束**——你只是用更多语法重新实现了 `interface{}`
- **实例化次数不超过两个**——抽象开销不值得
- **复杂的类型关系**——Go 的类型系统不支持 higher-kinded types；如果约束变得过于复杂，改用接口

泛型最适合用于数据结构（容器、集合、树）、算法（排序、搜索、转换）以及工具函数（min、max、clamp），这类逻辑在不同类型之间是相同的。

→ 请查看 `samber/cc-skills-golang@golang-structs-interfaces` 技能，了解泛型 vs `any` 的建议以及接口设计。
