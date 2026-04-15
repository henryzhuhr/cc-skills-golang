# 代码注释

→ 关于可减少注释需求的命名约定，参见 `samber/cc-skills-golang@golang-naming` skill。

## 函数与方法的文档注释

### 解释为什么，而不是重复做了什么

文档注释最常见的错误就是复述代码。代码已经告诉读者 _发生了什么_ - 注释应当解释为什么，而不是复述什么：

- **为什么** 这个函数存在（它在系统中的作用）
- **什么时候** 使用它（以及什么时候不要用）
- **哪些约束** 适用（前置条件、线程安全、性能）
- **会出什么问题**（错误情况、 panic、边界情况）

坏例子 - 只是重复代码：

```go
// GetUser gets a user by ID.
func GetUser(id string) (*User, error) {
```

好例子 - 解释为什么、什么时候，以及会出什么问题：

```go
// GetUser retrieves a user from the database by their unique identifier.
// Use this for authenticated endpoints where you need the full user profile.
// For listing or searching, use ListUsers instead — it returns lighter projections.
//
// Returns ErrNotFound if no user exists with the given ID.
// Returns ErrDatabaseUnavailable if the connection pool is exhausted.
func GetUser(id string) (*User, error) {
```

### 格式

每条文档注释都必须以函数/方法名开头，后面跟一个动词短语。这是 godoc 在包索引中渲染内容的方式。

```go
// FuncName verb-phrase describing what it does.
```

### 完整注释模板

对导出函数和复杂内部函数使用以下结构。省略不适用的部分（例如零参数函数不需要 Parameters 部分）。重点仍然是“为什么” - 不要重复代码已经很明显的内容：

```go
// FuncName summarizes what this function does in one sentence.
// Additional context explaining behavior, algorithms, or design decisions
// that callers need to know.
//
// Parameters:
//   - paramName: description of what this parameter represents
//   - anotherParam: description with valid ranges or constraints
//
// Returns description of the return value(s).
// Returns ErrSomething if [condition].
// Returns ErrAnother if [different condition].
//
// Panics if [condition] (only document if the function can panic).
//
// It is safe for concurrent use (or: It is NOT safe for concurrent use).
//
// Play: https://go.dev/play/p/xxxxx
//
// Example:
//
//	result, err := pkg.FuncName(arg1, arg2)
//	if err != nil {
//	    log.Fatal(err)
//	}
//	fmt.Println(result)
func FuncName(paramName Type, anotherParam Type) (ResultType, error) {
```

### 应该记录什么

| 元素 | 要记录吗？ |
| --- | --- |
| 导出的函数/方法 | 始终 |
| 导出的类型和接口 | 始终 |
| 导出的常量和变量 | 始终 |
| 复杂的内部函数 | 是 - 算法、非显而易见的逻辑 |
| 简单的内部辅助函数 | 可选 - 只有在名称不够自解释时才写 |
| 测试函数 | 否 |
| 没有逻辑的 getter/setter | 简短一句即可 |

`TODO` 注释应当在已有跟踪 issue 时包含引用（例如 `// TODO(#123): ...`）。如果只是临时备注，`// TODO(username): ...` 或普通 `// TODO: ...` 也可以。

### 错误情况和限制

记录函数可能返回的每一种错误，以及任何边界情况或限制：

```go
// Parse parses a duration string such as "300ms", "1.5h", or "2h45m".
//
// Parameters:
//   - s: A duration string. Valid time units are "ns", "us", "ms", "s", "m", "h".
//
// Returns the parsed duration.
// Returns ErrInvalidDuration if the string is empty or has an invalid format.
// Returns ErrOverflow if the duration exceeds math.MaxInt64 nanoseconds.
//
// Limitations:
//   - Does not support day, week, month, or year units.
//   - Precision is limited to nanoseconds.
func Parse(s string) (time.Duration, error) {
```

### 已弃用的函数

使用 `Deprecated:` 标记。godoc 会以特殊样式渲染：

```go
// OldFunc does something.
//
// Deprecated: Use NewFunc instead. OldFunc will be removed in v3.0.0.
func OldFunc() {}
```

### 接口文档

给接口本身和每个方法都写文档。解释实现者必须满足的契约：

```go
// Store defines a persistent key-value storage backend.
// Implementations must be safe for concurrent use by multiple goroutines.
//
// All methods accept a context for cancellation and deadlines.
// Implementations should respect context cancellation and return
// ctx.Err() when the context is done.
type Store interface {
    // Get retrieves the value associated with key.
    // Returns ErrNotFound if the key does not exist.
    // Returns ErrExpired if the key exists but has expired.
    Get(ctx context.Context, key string) ([]byte, error)

    // Set stores a key-value pair with an optional TTL.
    // If ttl is 0, the entry does not expire.
    // Overwrites any existing value for the same key.
    Set(ctx context.Context, key string, value []byte, ttl time.Duration) error

    // Delete removes a key from the store.
    // Returns nil (not an error) if the key does not exist.
    Delete(ctx context.Context, key string) error
}
```

### 结构体方法注释

```go
// Close gracefully shuts down the server.
// It waits for active connections to complete up to the configured timeout.
//
// Returns an error if the shutdown times out or if the server
// encounters an error while draining connections.
//
// Close is idempotent — calling it multiple times is safe.
// It is NOT safe to call Close concurrently from multiple goroutines.
func (s *Server) Close() error {
```

### 注释中的行内代码示例

在文档注释中用一个 tab 缩进来写代码示例。godoc 会把它们渲染成格式化代码块：

```go
// Transform applies a function to each element of a slice and returns
// a new slice with the results.
//
// Example:
//
//	names := []string{"alice", "bob"}
//	upper := Transform(names, strings.ToUpper)
//	// upper: ["ALICE", "BOB"]
func Transform[T any, U any](slice []T, fn func(T) U) []U {
```

### Playground 链接

在公开库的文档注释中添加一个指向可运行 Go Playground 示例的 `Play:` 行。可在可用时使用 samber/go-playground-mcp 工具创建并分享 playground URL：

```go
// Map applies a function to each element of a slice.
//
// Play: https://go.dev/play/p/abc123xyz
//
// Example:
//
//	  doubled := Map([]int{1, 2, 3}, func(x int) int { return x * 2 })
//	  // doubled: [2, 4, 6]
func Map[T any, U any](s []T, fn func(T) U) []U {
```

---

## 文件与包注释

### 包注释

每个包都应该有文档注释。可以把它放在以下位置之一：

1. **主 `.go` 文件顶部** - 适用于只有一两个文件的小包
2. **单独的 `doc.go` 文件中** - 适用于有很多文件的包

```go
// Package httputil provides HTTP utility functions for request parsing,
// response writing, and middleware chaining.
//
// It is designed to work with the standard net/http package and does not
// depend on any specific HTTP framework.
package httputil
```

当包有 3 个及以上文件，或者包注释超过大约 10 行时，请使用 `doc.go`：

```go
// Package auth implements authentication and authorization for the API server.
//
// # Architecture
```

### 文件级描述

对于实现特定算法、特性，或包含复杂逻辑的文件，应在 imports 下方添加描述性注释块。这是宏观描述 - 解释 **为什么** 这个文件或包存在、它解决了什么问题、以及做了哪些设计取舍。使用 ASCII 艺术描述复杂流程或架构。不要逐行解释每一行在做什么：

```go
package scheduler

import (
    "container/heap"
    "sync"
    "time"
)

// This file implements a priority-queue-based task scheduler.
//
// Tasks are scheduled with a target execution time and stored in a min-heap
// ordered by deadline. A single dispatcher goroutine polls the heap and
// executes tasks when their deadline arrives.
//
// Supports: recurring tasks, one-shot tasks, task cancellation, and
// graceful shutdown with drain timeout.
//
// Architecture:
//
//	            Schedule(task)
//                  |
//                  v
//            [Min-Heap Queue]
//             (by deadline)
//                  |
//         Dispatcher Goroutine
//            (polling loop)
//           /              \
//          /                \
//     Deadline              Deadline
//   not reached             reached
//        |                     |
//      wait                    v
//                           Execute
//                              |
//                  Recurring?  |  One-shot
//                  /           |           \
//                 /            v            \
//            Re-queue      Complete      Discard
//                 \            |           /
//                  \           |          /
//                   v          v         v
//                     [Continue polling]

type Scheduler struct {
```

### 何时添加文件描述

| 场景 | 要添加描述吗？ |
| --- | --- |
| 文件实现了某个算法（排序、调度、树遍历） | 是 |
| 文件包含复杂状态机或协议 | 是 |
| 文件包含 200 行以上相关逻辑 | 是 |
| 文件只是简单的 CRUD handler 或数据模型 | 否 |
| 文件名已经能完全说明一切（`json_parser.go`） | 仅在不明显时才需要 |

### 注释中的 godoc 标题

在文档注释中使用 `# Heading` 语法（Go 1.19+）来组织结构化文档：

```go
// Package config provides configuration loading and validation.
//
// # Supported Sources
//
// Configuration can be loaded from environment variables, YAML files,
// or command-line flags. Sources are merged in order of precedence:
// flags > env vars > config file > defaults.
//
// # Validation
//
// All configuration values are validated at load time. Invalid values
// cause an immediate error rather than failing later at runtime.
package config
```
