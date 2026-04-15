---
name: golang-naming
description: "Go（Golang）命名约定，涵盖 package、构造函数、struct、interface、常量、枚举、错误、布尔值、receiver、getter/setter、functional options、首字母缩略词、测试函数与子测试名称。当你在编写新的 Go 代码、做代码评审或重构、在多个命名方案之间取舍（如 New vs NewTypeName、isConnected vs connected、ErrNotFound vs NotFoundError、StatusReady vs StatusUnknown at iota 0）、讨论 Go package 命名（如 utils/helpers 这类反模式），或询问 Go 命名最佳实践时使用本技能。如果用户提到 MixedCaps vs snake_case、ALL_CAPS 常量、getter 上的 Get 前缀，或错误字符串大小写，也应触发。本技能不用于与命名决策无关的一般 Go 实现问题。"
user-invocable: true
license: MIT
compatibility: 面向 Claude Code 或类似的 AI 编码代理，以及使用 Golang 的项目。
metadata:
  author: samber
  version: "1.1.1"
  openclaw:
    emoji: "🏷️"
    homepage: https://github.com/samber/cc-skills-golang
    requires:
      bins:
        - go
    install: []
allowed-tools: Read Edit Write Glob Grep Bash(go:*) Bash(golangci-lint:*) Bash(git:*) Agent
---

> **社区默认项。** 如果公司技能明确覆盖 `samber/cc-skills-golang@golang-naming` 技能，则以后者为准。

# Go 命名约定

Go 偏好简短、易读的名称。大小写控制可见性：首字母大写表示导出，首字母小写表示不导出。所有标识符都 MUST 使用 MixedCaps，绝不能使用下划线。

> “清晰胜于聪明。” — Go 谚语
>
> “设计架构，命名组件，记录细节。” — Go 谚语

如果你要忽略某条规则，只需在代码中添加注释。

## 快速参考

| 元素 | 约定 | 示例 |
| --- | --- | --- |
| Package | 小写、单个单词，测试文件可使用 `_test` 后缀 | `json`, `http`, `tabwriter`, `http_test` |
| File | 小写，可使用下划线 | `user_handler.go` |
| 导出名称 | UpperCamelCase | `ReadAll`, `HTTPClient` |
| 非导出名称 | lowerCamelCase | `parseToken`, `userCount` |
| Interface | 方法名 + `-er` | `Reader`, `Closer`, `Stringer` |
| Struct | MixedCaps 名词 | `Request`, `FileHeader` |
| Constant | MixedCaps（不是 ALL_CAPS） | `MaxRetries`, `defaultTimeout` |
| Receiver | 1-2 个字母的缩写 | `func (s *Server)`, `func (b *Buffer)` |
| 错误变量 | `Err` 前缀 | `ErrNotFound`, `ErrTimeout` |
| 错误类型 | `Error` 后缀 | `PathError`, `SyntaxError` |
| 构造函数 | `New`（单一类型）或 `NewTypeName`（多类型） | `ring.New`, `http.NewRequest` |
| 布尔字段 | **字段**与方法使用 `is`、`has`、`can` 前缀 | `isReady`, `IsConnected()` |
| 测试函数 | `Test` + 函数名 | `TestParseToken` |
| 首字母缩略词 | 全大写或全小写 | `URL`, `HTTPServer`, `xmlParser` |
| 变体：context | `WithContext` 后缀 | `FetchWithContext`, `QueryContext` |
| 变体：原地修改 | `In` 后缀 | `SortIn()`, `ReverseIn()` |
| 变体：错误即 panic | `Must` 前缀 | `MustParse()`, `MustLoadConfig()` |
| Option 函数 | `With` + 字段名 | `WithPort()`, `WithLogger()` |
| 枚举（iota） | 使用类型名前缀，零值 = unknown | `StatusUnknown` 在 0，`StatusReady` |
| 命名返回值 | 具描述性，仅用于文档表达 | `(n int, err error)` |
| 错误字符串 | 全小写（包括缩略词），无标点 | `"image: unknown format"`, `"invalid id"` |
| Import 别名 | 简短，仅在冲突时使用 | `mrand "math/rand"`, `pb "app/proto"` |
| 格式化函数 | `f` 后缀 | `Errorf`, `Wrapf`, `Logf` |
| 测试表字段 | `got`/`expected` 前缀 | `input string`, `expected int` |

## MixedCaps

所有 Go 标识符都 MUST 使用 `MixedCaps`（或 `mixedCaps`）。绝不能在标识符中使用下划线，唯一的例外是测试函数子用例（`TestFoo_InvalidInput`）、生成代码，以及 OS/cgo 互操作。这不是表面风格，而是承重规则：Go 的导出机制依赖大小写，工具链也普遍假设使用 MixedCaps。

```go
// ✓ Good
MaxPacketSize
userCount
parseHTTPResponse

// ✗ Bad — 这些约定会与 Go 的导出机制和工具预期冲突
MAX_PACKET_SIZE   // C/Python style
max_packet_size   // snake_case
kMaxBufferSize    // Hungarian notation
```

## 避免结巴式命名

Go 的调用点始终包含包名，因此在标识符里重复包名只会浪费读者时间。`http.HTTPClient` 会迫使读者把 “HTTP” 解析两次。名称 MUST NOT 重复包名、类型名或周边上下文中已经提供的信息。

```go
// Good — 调用点更干净
http.Client       // not http.HTTPClient
json.Decoder      // not json.JSONDecoder
user.New()        // not user.NewUser()
config.Parse()    // not config.ParseConfig()

// In package sqldb:
type Connection struct{}  // not DBConnection — "db" is already in the package name

// 反结巴规则适用于所有导出类型，不只是主 struct：
// In package dbpool:
type Pool struct{}        // not DBPool
type Status struct{}      // not PoolStatus — callers write dbpool.Status
type Option func(*Pool)   // not PoolOption
```

## 容易遗漏的约定

这些约定是正确的，但不那么直观，也是最常见的命名错误来源：

**构造函数命名：** 当一个 package 只导出一个主要类型时，构造函数应命名为 `New()`，而不是 `NewTypeName()`。这能避免结巴式命名，调用方写的是 `apiclient.New()`，而不是 `apiclient.NewClient()`。只有当一个 package 有多个可构造类型时，才使用 `NewTypeName()`（例如 `http.NewRequest`、`http.NewServeMux`）。

**布尔 struct 字段：** 非导出的布尔字段 MUST 使用 `is`/`has`/`can` 前缀，如 `isConnected`、`hasPermission`，而不是裸露的 `connected` 或 `permission`。导出的 getter 要保留这个前缀：`IsConnected() bool`。这样读起来像一个问题，也能把布尔值和其他类型区分开。

**错误字符串必须全部小写，包括缩略词。** 应写 `"invalid message id"`，而不是 `"invalid message ID"`，因为错误字符串常常会和其他上下文拼接（`fmt.Errorf("parsing token: %w", err)`），句中混入大写会显得突兀。哨兵错误还应包含 package 名前缀：`errors.New("apiclient: not found")`。

**枚举零值：** 总是在 iota 的 0 位置放一个显式的 `Unknown`/`Invalid` 哨兵值。`var s Status` 会悄悄变成 0；如果 0 映射到 `StatusReady` 这样的真实状态，代码就会表现得像是有人有意设置了该状态，实际上并没有。

**子测试名称：** `t.Run()` 里的表驱动测试用例名称应使用全小写的描述性短语，例如 `"valid id"`、`"empty input"`，而不是 `"valid ID"` 或 `"Valid Input"`。

## 详细分类

完整规则、示例与原因说明见：

- **[Package、文件与 Import 别名](./references/packages-files.md)** — Package 命名（单个单词、小写、不用复数）、文件命名约定、import 别名模式（仅在冲突时使用，避免认知负担）以及目录结构。

- **[变量、布尔值、Receiver 与缩略词](./references/identifiers.md)** — 按作用域选择名称长度（3 行循环里用 `i`，package 级名称则更长）、单字母 receiver 约定（`Server` 用 `s`）、缩略词大小写（`URL` 不是 `Url`，`HTTPServer` 不是 `HttpServer`），以及布尔命名模式（`isReady`、`hasPrefix`）。

- **[函数、方法与 Options](./references/functions-methods.md)** — Getter/setter 模式（Go 省略 `Get`，因此 `user.Name()` 读起来更自然）、构造函数约定（`New` 或 `NewTypeName`）、命名返回值（仅用于文档表达）、格式化函数后缀（`Errorf`、`Wrapf`）以及 functional options（`WithPort`、`WithLogger`）。

- **[类型、常量与错误](./references/types-errors.md)** — Interface 命名（`Reader`、`Closer` 这类 `-er` 后缀）、struct 命名（名词、MixedCaps）、常量（MixedCaps，不用 ALL_CAPS）、枚举（使用类型名前缀，如 `StatusReady`）、哨兵错误（`ErrNotFound` 变量）、错误类型（`PathError` 后缀）以及错误消息约定（小写、无标点）。

- **[测试命名](./references/testing.md)** — 测试函数命名（`TestFunctionName`）、表驱动测试字段约定（`input`、`expected`）、测试辅助函数命名，以及子用例命名模式。

## 常见错误

| 错误 | 修正 |
| --- | --- |
| `ALL_CAPS` 常量 | Go 将大小写保留给可见性，而不是强调语气，应使用 `MixedCaps`（`MaxRetries`） |
| `GetName()` getter | Go 会省略 `Get`，因为 `user.Name()` 在调用点更自然。但布尔谓词保留 `Is`/`Has`/`Can` 前缀：`IsHealthy() bool`，而不是 `Healthy() bool` |
| `Url`、`Http`、`Json` 这类缩略词 | 混合大小写的缩略词会制造歧义（`HttpsUrl` 到底是 `Https+Url` 还是别的？）。应全部大写或全部小写 |
| `this` 或 `self` receiver | Go 方法调用很频繁，应使用 1-2 个字母的缩写（`Server` 用 `s`）以减少视觉噪音 |
| `util`、`helper` 包 | 这些名字无法说明内容，应使用能描述抽象职责的具体名称 |
| `http.HTTPClient` 结巴式命名 | 调用点总会出现包名，`http.Client` 可以避免读两次 “HTTP” |
| `user.NewUser()` 构造函数 | 单一主类型应使用 `New()`，`user.New()` 避免重复类型名 |
| `connected bool` 字段 | 裸形容词容易歧义，应使用 `isConnected`，让字段读起来像一个真假问题 |
| `"invalid message ID"` 错误 | 错误字符串必须全部小写，包括缩略词，应写成 `"invalid message id"` |
| `StatusReady` 放在 iota 0 | 零值应是哨兵值，应把 `StatusUnknown` 放在 0，以捕获未初始化值 |
| `"not found"` 错误字符串 | 哨兵错误应包含 package 名前缀，如 `"mypackage: not found"`，以标识来源 |
| `userSlice` 这类把类型写进名字 | 类型体现实现细节，`users` 表达“它包含什么”，而不是“它怎么存” |
| receiver 名称不一致 | 同一类型的方法如果来回切换 receiver 名称，会让读者困惑，应始终使用同一个 |
| `snake_case` 标识符 | 下划线与 Go 的 MixedCaps 约定及工具预期冲突，应使用 `mixedCaps` |
| 短作用域里用很长的名字 | 名称长度应与作用域匹配，3 行循环里 `i` 就足够，`userIndex` 只是噪音 |
| 按值字面命名常量 | 值会变，角色不会变。`DefaultPort` 可以承受端口变化，`Port8080` 不行 |
| `FetchCtx()` 这种 context 变体 | `WithContext` 是标准 Go 后缀，`FetchWithContext()` 能让人一眼识别 |
| 原地修改的 `sort()` 却没有 `In` | 读者默认函数返回新值，`SortIn()` 能明确表示会修改原值 |
| `parse()` 出错时 panic | `MustParse()` 会提醒调用者失败会 panic，意外行为必须体现在名字里 |
| 混用 `With*`、`Set*`、`Use*` | 代码库内部要保持一致，functional options 的 Go 约定是 `With*` |
| 复数 package 名 | Go 约定使用单数（`net/url` 而不是 `net/urls`），import path 更统一 |
| `Wrapf` 却没有 `f` 后缀 | `f` 后缀表示接收 format string，`Wrapf`、`Errorf` 明确告诉调用方传格式化参数 |
| 不必要的 import 别名 | 别名会增加认知负担。只有在冲突时才使用，如 `mrand "math/rand"` |
| 同一概念用不同名字 | 用 `user`/`account`/`person` 表示同一概念，会迫使读者追踪同义词，应选一个并坚持使用 |

## 用 Linters 强制执行

许多命名约定问题都可以由 linter 自动捕获：`revive`、`predeclared`、`misspell`、`errname`。配置和用法请参见 `samber/cc-skills-golang@golang-linter` 技能。

## 交叉引用

- → 更广泛的格式与风格决策，请参见 `samber/cc-skills-golang@golang-code-style` 技能
- → 更深入的 interface 命名与 receiver 设计，请参见 `samber/cc-skills-golang@golang-structs-interfaces` 技能
- → 自动化命名约束检查（revive、predeclared、misspell、errname），请参见 `samber/cc-skills-golang@golang-linter` 技能
