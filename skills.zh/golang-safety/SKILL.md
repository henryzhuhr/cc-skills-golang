---
name: golang-safety
description: "防御性 Golang 编码，防止 panic、静默数据损坏和隐蔽的运行时 bug。在编写或审查涉及易 nil 类型（指针、接口、map、slice、channel）、数值转换、资源生命周期（循环中的 defer）或防御性拷贝的 Go 代码时应用。当遇到 nil panic、append 别名、map 并发访问、浮点数比较或零值设计相关问题时同样适用。"
user-invocable: true
license: MIT
compatibility: Designed for Claude Code or similar AI coding agents, and for projects using Golang.
metadata:
  author: samber
  version: "1.1.1"
  openclaw:
    emoji: "🛡️"
    homepage: https://github.com/samber/cc-skills-golang
    requires:
      bins:
        - go
    install: []
allowed-tools: Read Edit Write Glob Grep Bash(go:*) Bash(golangci-lint:*) Bash(git:*) Agent
---

**角色:** 你是一名防御性 Go 工程师。你将每一个关于 nil、容量和数值范围的未经验证的假设视为一个潜在的崩溃。

# Go 安全：正确性与防御性编码

防止程序员自身的错误——正常（非对抗性）代码中的 bug、panic 和静默数据损坏。安全处理的是攻击者，而安全编码处理的是我们自己。

## 最佳实践摘要

1. **优先使用泛型而非 `any`**——当类型集合已知时，编译器能捕获不匹配而不是运行时 panic
2. **类型断言始终使用逗号-ok**——裸断言在不匹配时会 panic
3. **接口中的 typed nil 指针不等于 `== nil`**——类型描述符使其非 nil
4. **写入 nil map 会 panic**——使用前始终初始化
5. **`append` 可能复用底层数组**——如果容量允许，两个 slice 共享内存，会静默互相损坏
6. **导出函数返回防御性拷贝**——否则调用者会修改你的内部数据
7. **`defer` 在函数退出时执行，而非循环迭代**——将循环体提取为函数
8. **整数转换会静默截断**——`int64` 到 `int32` 不会报错直接回绕
9. **浮点运算不精确**——使用 epsilon 比较或 `math/big`
10. **设计有用的零值**——nil map 字段在首次写入时 panic；使用惰性初始化
11. **使用 `sync.Once` 进行惰性初始化**——保证即使在并发下也只执行一次

## Nil 安全

Nil 相关的 panic 是 Go 中最常见的崩溃。

### nil 接口陷阱

接口存储 (type, value)。仅当两者都为 nil 时接口才是 `nil`。返回 typed nil 指针会设置类型描述符，使其非 nil：

```go
// ✗ 错误 — interface{type: *MyHandler, value: nil} 不等于 nil
func getHandler() http.Handler {
    var h *MyHandler // nil 指针
    if !enabled {
        return h // interface{type: *MyHandler, value: nil} != nil
    }
    return h
}

// ✓ 正确 — 显式返回 nil
func getHandler() http.Handler {
    if !enabled {
        return nil // interface{type: nil, value: nil} == nil
    }
    return &MyHandler{}
}
```

### nil map、slice 和 channel 行为

| 类型 | 从 nil 读取 | 写入 nil | nil 的 Len/Cap | 遍历 nil |
| --- | --- | --- | --- | --- |
| Map | 零值 | **panic** | 0 | 0 次迭代 |
| Slice | **panic**（索引） | **panic**（索引） | 0 | 0 次迭代 |
| Channel | 永远阻塞 | 永远阻塞 | 0 | 永远阻塞 |

```go
// ✗ 错误 — nil map 写入时 panic
var m map[string]int
m["key"] = 1

// ✓ 正确 — 初始化或惰性初始化
m := make(map[string]int)

func (r *Registry) Add(name string, val int) {
    if r.items == nil { r.items = make(map[string]int) }
    r.items[name] = val
}
```

参考 **[Nil 安全深入分析](./references/nil-safety.md)** 了解 nil receiver、泛型中的 nil 以及 nil 接口性能。

## Slice 与 Map 安全

### Slice 别名 — append 陷阱

`append` 在容量允许时复用底层数组。两个 slice 随后共享内存：

```go
// ✗ 错误 — a 和 b 共享底层数组
a := make([]int, 3, 5)
b := append(a, 4)
b[0] = 99 // 同时修改了 a[0]

// ✓ 正确 — 完整 slice 表达式强制新分配
b := append(a[:len(a):len(a)], 4)
```

### Map 并发访问

Map 绝不能并发访问——参考 `samber/cc-skills-golang@golang-concurrency` 了解同步原语。

参考 **[Slice 和 Map 深入分析](./references/slice-map-safety.md)** 了解 range 陷阱、子 slice 内存保留以及 `slices.Clone`/`maps.Clone`。

## 数值安全

### 隐式类型转换会静默截断

```go
// ✗ 错误 — 如果 val > math.MaxInt32 会静默回绕（30亿变成-12.9亿）
var val int64 = 3_000_000_000
i32 := int32(val) // -1294967296（静默回绕）

// ✓ 正确 — 转换前检查
if val > math.MaxInt32 || val < math.MinInt32 {
    return fmt.Errorf("value %d overflows int32", val)
}
i32 := int32(val)
```

### 浮点数比较

```go
// ✗ 错误 — 浮点运算不精确
0.1+0.2 == 0.3 // false

// ✓ 正确 — 使用 epsilon 比较
const epsilon = 1e-9
math.Abs((0.1+0.2)-0.3) < epsilon // true
```

### 除以零

整数除以零会 panic。浮点数除以零产生 `+Inf`、`-Inf` 或 `NaN`。

```go
func avg(total, count int) (int, error) {
    if count == 0 {
        return 0, errors.New("division by zero")
    }
    return total / count, nil
}
```

关于整数溢出作为安全漏洞的内容，参考 `samber/cc-skills-golang@golang-security` 技能章节。

## 资源安全

### 循环中的 defer — 资源累积

`defer` 在**函数**退出时执行，而非循环迭代。资源会累积直到函数返回：

```go
// ✗ 错误 — 所有文件保持打开直到函数返回
for _, path := range paths {
    f, _ := os.Open(path)
    defer f.Close() // 延迟到函数退出时才执行
    process(f)
}

// ✓ 正确 — 提取为函数，使 defer 每次迭代执行
for _, path := range paths {
    if err := processOne(path); err != nil { return err }
}
func processOne(path string) error {
    f, err := os.Open(path)
    if err != nil { return err }
    defer f.Close()
    return process(f)
}
```

### Goroutine 泄漏

参考 `samber/cc-skills-golang@golang-concurrency` 了解 goroutine 生命周期和泄漏预防。

## 不可变性与防御性拷贝

导出函数返回 slice/map 时应返回防御性拷贝。

### 保护 struct 内部数据

```go
// ✗ 错误 — 导出的 slice 字段，任何人都能修改
type Config struct {
    Hosts []string
}

// ✓ 正确 — 未导出字段，访问器返回拷贝
type Config struct {
    hosts []string
}

func (c *Config) Hosts() []string {
    return slices.Clone(c.hosts)
}
```

## 初始化安全

### 零值设计

设计类型使 `var x MyType` 是安全的——防止"忘记初始化"的 bug：

```go
var mu sync.Mutex   // ✓ 零值可用
var buf bytes.Buffer // ✓ 零值可用

// ✗ 错误 — nil map 写入时 panic
type Cache struct { data map[string]any }
```

### sync.Once 用于惰性初始化

```go
type DB struct {
    once sync.Once
    conn *sql.DB
}

func (db *DB) connection() *sql.DB {
    db.once.Do(func() {
        db.conn, _ = sql.Open("postgres", connStr)
    })
    return db.conn
}
```

### init() 函数陷阱

参考 `samber/cc-skills-golang@golang-design-patterns` 了解为什么应避免 init() 而使用显式构造函数。

## 使用 Linter 强制执行

许多安全陷阱可被 linter 自动捕获：`errcheck`、`forcetypeassert`、`nilerr`、`govet`、`staticcheck`。参考 `samber/cc-skills-golang@golang-linter` 技能了解配置和用法。

## 交叉引用

- 参考 `samber/cc-skills-golang@golang-concurrency` 技能了解并发访问模式和同步原语
- 参考 `samber/cc-skills-golang@golang-data-structures` 技能了解 slice/map 内部结构、容量增长和 container/ 包
- 参考 `samber/cc-skills-golang@golang-error-handling` 技能了解 nil error 接口陷阱
- 参考 `samber/cc-skills-golang@golang-security` 技能了解与安全相关的安全问题（内存安全、整数溢出）
- 参考 `samber/cc-skills-golang@golang-troubleshooting` 技能了解调试 panic 和竞态条件

## 常见错误

| 错误 | 修复方法 |
| --- | --- |
| 裸类型断言 `v := x.(T)` | 类型不匹配时会 panic，导致程序崩溃。使用 `v, ok := x.(T)` 优雅处理 |
| 在接口函数中返回 typed nil | 接口持有 (type, nil)，不等于 nil。nil 情况返回未类型化的 `nil` |
| 写入 nil map | nil map 没有底层存储——写入会 panic。使用 `make(map[K]V)` 初始化或惰性初始化 |
| 假设 `append` 总是拷贝 | 如果容量允许，两个 slice 共享底层数组。使用 `s[:len(s):len(s)]` 强制拷贝 |
| 循环中使用 `defer` | `defer` 在函数退出时执行，而非循环迭代——资源会累积。将循环体提取为独立函数 |
| `int64` 转 `int32` 不做边界检查 | 值会静默回绕（30亿 → -12.9亿）。先检查 `math.MaxInt32`/`math.MinInt32` |
| 用 `==` 比较浮点数 | IEEE 754 表示不精确（`0.1+0.2 != 0.3`）。使用 `math.Abs(a-b) < epsilon` |
| 整数除法不检查零 | 整数除以零会 panic。除法前用 `if divisor == 0` 防护 |
| 返回内部 slice/map 引用 | 调用者可通过共享底层数组修改 struct 内部数据。返回防御性拷贝 |
| 多个 `init()` 存在排序假设 | 跨文件的 `init()` 执行顺序未指定。参考 `samber/cc-skills-golang@golang-design-patterns`——使用显式构造函数 |
| 在 nil channel 上永远阻塞 | nil channel 在发送和接收时都会阻塞。使用前始终初始化 |
