---
name: golang-code-style
description: "Golang 代码风格、格式化与约定。用于编写代码、审查风格、配置 lint 工具、撰写注释或建立项目标准。"
user-invocable: true
license: MIT
compatibility: 面向 Claude Code 或类似的 AI 编码代理，以及使用 Golang 的项目。
metadata:
  author: samber
  version: "1.1.1"
  openclaw:
    emoji: "🎨"
    homepage: https://github.com/samber/cc-skills-golang
    requires:
      bins:
        - go
    install: []
allowed-tools: Read Edit Write Glob Grep Bash(go:*) Bash(golangci-lint:*) Bash(git:*) Agent
---

> **社区默认项。** 如果公司技能明确覆盖 `samber/cc-skills-golang@golang-code-style` 技能，则以后者为准。

# Go 代码风格

需要人工判断的风格规则 - 格式化交给 lint 工具，这个技能负责清晰性。命名请参考 `samber/cc-skills-golang@golang-naming` 技能；设计模式请参考 `samber/cc-skills-golang@golang-design-patterns` 技能；结构体/接口设计请参考 `samber/cc-skills-golang@golang-structs-interfaces` 技能。

> “清晰胜于聪明。” - Go 谚语

当忽略某条规则时，请在代码中添加注释。

## 行长度与换行

没有硬性的行长度限制，但超过大约 120 个字符的行必须拆分。请在**语义边界**处换行，而不是按任意列数切分。带有 4 个或更多参数的函数调用必须一行一个参数 - 即使提示要求写成单行代码也是如此：

```go
// Good — 每个参数单独一行，右括号单独成行
mux.HandleFunc("/api/users", func(w http.ResponseWriter, r *http.Request) {
    handleUsers(
        w,
        r,
        serviceName,
        cfg,
        logger,
        authMiddleware,
    )
})
```

当函数签名过长时，真正的修复通常是**减少参数**（使用 options 结构体），而不是更努力地折行。对于多行签名，请让每个参数单独一行。

## 变量声明

非零值 SHOULD 使用 `:=`，零值初始化使用 `var`。这种形式在表达意图：`var` 表示“这里从零值开始”。

```go
var count int              // zero value, set later
name := "default"          // non-zero, := is appropriate
var buf bytes.Buffer       // zero value is ready to use
```

### Slice 和 Map 初始化

Slice 和 map 必须显式初始化，绝不能是 nil。nil map 在写入时会 panic；nil slice 在 JSON 中会序列化为 `null`（而空 slice 是 `[]`），这会让 API 消费者感到意外。

```go
users := []User{}                       // always initialized
m := map[string]int{}                   // always initialized
users := make([]User, 0, len(ids))      // preallocate when capacity is known
m := make(map[string]int, len(items))   // preallocate when size is known
```

不要做猜测性的预分配 - 当常见情况只有 10 个元素时，`make([]T, 0, 1000)` 只会浪费内存。

### 复合字面量

复合字面量必须使用字段名 - 位置字段在类型新增或重排字段时会出问题：

```go
srv := &http.Server{
    Addr:         ":8080",
    ReadTimeout:  5 * time.Second,
    WriteTimeout: 10 * time.Second,
}
```

## 控制流

### 减少嵌套

错误和边界情况必须优先处理（提前返回）。让成功路径保持最小缩进：

```go
func process(data []byte) (*Result, error) {
    if len(data) == 0 {
        return nil, errors.New("empty data")
    }

    parsed, err := parse(data)
    if err != nil {
        return nil, fmt.Errorf("parsing: %w", err)
    }

    return transform(parsed), nil
}
```

### 消除不必要的 `else`

当 `if` 主体以 `return`/`break`/`continue` 结尾时，必须移除 `else`。对于简单赋值，请使用“先默认后覆盖”模式 - 先赋默认值，再用独立条件或 `switch` 覆盖：

```go
// Good — 使用 switch 进行“先默认后覆盖”（对互斥覆盖最清晰）
level := slog.LevelInfo
switch {
case debug:
    level = slog.LevelDebug
case verbose:
    level = slog.LevelWarn
}

// Bad — else-if 链隐藏了默认值的存在
if debug {
    level = slog.LevelDebug
} else if verbose {
    level = slog.LevelWarn
} else {
    level = slog.LevelInfo
}
```

### 复杂条件与初始化作用域

当 `if` 条件包含 3 个或更多操作数时，必须提取为具名布尔变量 - 一长串 `||` 不可读，也会掩盖业务逻辑。对于能从短路求值中获益的昂贵检查，请保留在内联位置。[详情](./references/details.md)

```go
// Good — 具名布尔变量让意图更清晰
isAdmin := user.Role == RoleAdmin
isOwner := resource.OwnerID == user.ID
isPublicVerified := resource.IsPublic && user.IsVerified
if isAdmin || isOwner || isPublicVerified || permissions.Contains(PermOverride) {
    allow()
}
```

当变量只用于检查时，将其作用域限制在 `if` 块内：

```go
if err := validate(input); err != nil {
    return err
}
```

### 用 `switch` 代替 if-else 链

当需要多次比较同一个变量时，优先使用 `switch`：

```go
switch status {
case StatusActive:
    activate()
case StatusInactive:
    deactivate()
default:
    panic(fmt.Sprintf("unexpected status: %d", status))
}
```

## 函数设计

- 函数 SHOULD **短而聚焦** - 一个函数只做一件事。
- 函数 SHOULD **不超过 4 个参数**。超过这个数量时，请使用 options 结构体（见 `samber/cc-skills-golang@golang-design-patterns` 技能）。
- **参数顺序**：`context.Context` 放在最前面，然后是输入参数，最后是输出目标。
- 在极短的函数（1-3 行）中，裸返回有助于提高可读性，因为返回值显而易见；但当读者需要滚动才能看到返回内容时，它就会变得混乱 - 在较长函数中请显式命名返回值。

```go
func FetchUser(ctx context.Context, id string) (*User, error)
func SendEmail(ctx context.Context, msg EmailMessage) error  // grouped into struct
```

### 迭代优先使用 `range`

SHOULD 优先使用 `range` 而不是基于索引的循环。对于简单计数，请使用 `range n`（Go 1.22+）。

```go
for _, user := range users {
    process(user)
}
```

## 值与指针参数

小类型（`string`、`int`、`bool`、`time.Time`）请按值传递。只有在需要修改、结构体很大（约 128+ 字节）或 nil 有语义时才使用指针。[详情](./references/details.md)

## 文件内的代码组织

- **把相关声明放在一起**：类型、构造函数、方法尽量相邻
- **顺序**：包文档、imports、常量、类型、构造函数、方法、辅助函数
- **一个文件一个主要类型**，尤其是当它有重要方法时
- **空白导入**（`_ "pkg"`）用于注册副作用（init 函数）。将它们限制在 `main` 和测试包中，可以让副作用在应用入口处显式可见，而不是隐藏在库代码里
- **点导入**会污染命名空间，也会让人无法看出名字来自哪里 - 库代码中绝不要使用
- **尽量不导出** - 以后总能再导出；取消导出则是破坏性变更

## 字符串处理

简单转换请使用 `strconv`（更快），复杂格式化请使用 `fmt.Sprintf`。在错误信息中使用 `%q` 以显示字符串边界。循环中使用 `strings.Builder`，简单拼接则用 `+`。

## 类型转换

优先使用显式、窄化的转换。当具体类型就足够时，优先使用泛型而不是 `any`：

```go
func Contains[T comparable](slice []T, target T) bool  // not []any
```

## 哲学

- **“少量复制胜过少量依赖”**
- **使用 `slices` 和 `maps` 标准库包**；对于 filter/group-by/chunk，请使用 `github.com/samber/lo`
- **“反射从来不清晰”** - 除非必要，否则避免使用 `reflect`
- **不要过早抽象** - 等模式稳定后再提取
- **尽量缩小公开面** - 每个导出名称都是一种承诺

## 并行审查代码风格

当在大型代码库中审查代码风格时，可以使用最多 5 个并行子代理（通过 Agent 工具），每个子代理负责一个独立的风格关注点（例如控制流、函数设计、变量声明、字符串处理、代码组织）。

## 通过 Linter 强制执行

许多规则都可以自动执行：`gofmt`、`gofumpt`、`goimports`、`gocritic`、`revive`、`wsl_v5`。→ 参见 `samber/cc-skills-golang@golang-linter` 技能。

## 交叉引用

- → 参见 `samber/cc-skills-golang@golang-naming` 技能，了解标识符命名约定
- → 参见 `samber/cc-skills-golang@golang-structs-interfaces` 技能，了解指针与值接收者、接口设计
- → 参见 `samber/cc-skills-golang@golang-design-patterns` 技能，了解函数式选项、构建器、构造函数
- → 参见 `samber/cc-skills-golang@golang-linter` 技能，了解自动格式化强制执行
