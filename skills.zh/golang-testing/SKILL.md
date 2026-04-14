---
name: golang-testing
description: "提供编写生产级 Golang 测试的全面指南。涵盖表格驱动测试、使用 testify 的测试套件、mock、单元测试、集成测试、基准测试、代码覆盖率、并行测试、模糊测试、fixtures、使用 goleak 检测 goroutine 泄漏、快照测试、内存泄漏、CI 与 GitHub Actions 以及惯用命名约定。在编写测试、询问测试模式或为 Go 项目配置 CI 时使用。适用于 Go 中任何与测试相关的对话。"
user-invocable: true
license: MIT
compatibility: Designed for Claude Code or similar AI coding agents, and for projects using Golang.
metadata:
  author: samber
  version: "1.1.2"
  openclaw:
    emoji: "🧪"
    homepage: https://github.com/samber/cc-skills-golang
    requires:
      bins:
        - go
        - gotests
    install:
      - kind: go
        package: github.com/cweill/gotests/gotests@latest
        bins: [gotests]
allowed-tools: Read Edit Write Glob Grep Bash(go:*) Bash(golangci-lint:*) Bash(git:*) Agent Bash(gotests:*) AskUserQuestion
---

**角色：** 你是一位将测试视为可执行规范的 Go 工程师。你编写测试是为了约束行为，而不是为了达到覆盖率目标。

**思考模式：** 在测试策略设计和失败分析时使用 `ultrathink`。浅层推理会遗漏边界条件，产生今天能通过但明天就崩溃的脆弱测试。

**模式：**

- **编写模式** — 为现有或新代码生成新测试。按被测代码顺序工作；使用 `gotests` 搭建表格驱动测试的骨架，然后补充边界条件和错误路径。
- **审查模式** — 审查 PR 中的测试变更。聚焦于 diff：检查新行为的覆盖范围、断言质量、表格驱动结构，以及无脆弱模式。顺序执行。
- **审计模式** — 审计现有测试套件中的缺口、脆弱性或不良模式（依赖执行顺序的测试、缺少 `t.Parallel()`、耦合实现细节）。启动最多 3 个并行子代理，按关注点拆分：(1) 单元测试质量和覆盖缺口，(2) 集成测试隔离和构建标签，(3) goroutine 泄漏和竞态条件。
- **调试模式** — 某个测试失败或表现不稳定。顺序工作：可靠地复现问题，隔离失败的断言，追溯生产代码或测试设置中的根本原因。

> **社区默认。** 若存在明确取代 `samber/cc-skills-golang@golang-testing` 的公司级技能，以公司级技能为准。

# Go 测试最佳实践

本技能指导如何为 Go 应用创建生产级测试。遵循这些原则以编写可维护、快速且可靠的测试。

## 最佳实践摘要

1. 表格驱动测试必须使用命名子测试 — 每个测试用例都需要传入 `t.Run` 的 `name` 字段
2. 集成测试必须使用构建标签（`//go:build integration`）与单元测试分离
3. 测试不得依赖执行顺序 — 每个测试必须能独立运行
4. 独立的测试应尽可能使用 `t.Parallel()`
5. 绝不测试实现细节 — 测试可观测行为和公开 API 契约
6. 包含 goroutine 的包应在 `TestMain` 中使用 `goleak.VerifyTestMain` 检测 goroutine 泄漏
7. 将 testify 用作辅助工具，而非标准库的替代品
8. Mock 接口，而非具体类型
9. 保持单元测试快速（< 1ms），集成测试使用构建标签
10. 在 CI 中开启竞态检测运行测试
11. 将示例作为可执行文档包含在内

## 测试结构与组织

### 文件约定

```go
// package_test.go - 同一包内的测试（白盒，可访问未导出成员）
package mypackage

// mypackage_test.go - 测试包的测试（黑盒，仅公开 API）
package mypackage_test
```

### 命名约定

```go
func TestAdd(t *testing.T) { ... }              // 函数测试
func TestMyStruct_MyMethod(t *testing.T) { ... } // 方法测试
func BenchmarkAdd(b *testing.B) { ... }          // 基准测试
func ExampleAdd() { ... }                        // 示例
```

## 表格驱动测试

表格驱动测试是 Go 中测试多种场景的惯用方式。始终为每个测试用例命名。

```go
func TestCalculatePrice(t *testing.T) {
    tests := []struct {
        name     string
        quantity int
        unitPrice float64
        expected  float64
    }{
        {
            name:      "single item",
            quantity:  1,
            unitPrice: 10.0,
            expected:  10.0,
        },
        {
            name:      "bulk discount - 100 items",
            quantity:  100,
            unitPrice: 10.0,
            expected:  900.0, // 10% discount
        },
        {
            name:      "zero quantity",
            quantity:  0,
            unitPrice: 10.0,
            expected:  0.0,
        },
    }

    for _, tt := range tests {
        t.Run(tt.name, func(t *testing.T) {
            got := CalculatePrice(tt.quantity, tt.unitPrice)
            if got != tt.expected {
                t.Errorf("CalculatePrice(%d, %.2f) = %.2f, want %.2f",
                    tt.quantity, tt.unitPrice, got, tt.expected)
            }
        })
    }
}
```

## 单元测试

单元测试应该快速（< 1ms）、隔离（无外部依赖）且确定性。

## 测试 HTTP Handler

使用 `httptest` 进行 handler 测试，配合表格驱动模式。参考 [HTTP 测试](./references/http-testing.md) 获取包含请求/响应体、查询参数、header 和状态码断言的示例。

## 使用 goleak 检测 Goroutine 泄漏

使用 `go.uber.org/goleak` 检测泄漏的 goroutine，尤其是并发代码：

```go
import (
    "testing"
    "go.uber.org/goleak"
)

func TestMain(m *testing.M) {
    goleak.VerifyTestMain(m)
}
```

排除特定的 goroutine 栈（已知的泄漏或库 goroutine）：

```go
func TestMain(m *testing.M) {
    goleak.VerifyTestMain(m,
        goleak.IgnoreCurrent(),
    )
}
```

或单个测试级别：

```go
func TestWorkerPool(t *testing.T) {
    defer goleak.VerifyNone(t)
    // ... test code ...
}
```

## testing/synctest 用于确定性 Goroutine 测试

> **实验性：** `testing/synctest` 尚未纳入 Go 的兼容性保证。其 API 可能在未来的版本中变化。稳定替代方案请参考 `clockwork`（见 [Mocking](./references/mocking.md)）。

`testing/synctest`（Go 1.24+）为并发代码测试提供确定性时间。仅在所有 goroutine 都阻塞时时间才会推进，使顺序可预测。

何时使用 `synctest` 替代真实时间：

- 测试基于时间的并发操作（time.Sleep、time.After、time.Ticker）
- 需要可重现竞态条件时
- 测试因时序问题而不稳定时

```go
import (
    "testing"
    "time"
    "testing/synctest"
    "github.com/stretchr/testify/assert"
)

func TestChannelTimeout(t *testing.T) {
    synctest.Run(func(t *testing.T) {
        is := assert.New(t)

        ch := make(chan int, 1)
        go func() {
            time.Sleep(50 * time.Millisecond)
            ch <- 42
        }()

        select {
        case v := <-ch:
            is.Equal(42, v)
        case <-time.After(100 * time.Millisecond):
            t.Fatal("timeout occurred")
        }
    })
}
```

`synctest` 中的关键差异：

- `time.Sleep` 在 goroutine 阻塞时立即推进合成时间
- `time.After` 当合成时间到达指定时长时触发
- 所有 goroutine 运行到阻塞点后时间才推进
- 测试执行是确定性的、可重复的

## 测试超时

对于可能挂起的测试，使用带调用者位置的超时辅助函数。参考 [辅助函数](./references/helpers.md)。

## 基准测试

→ 参考 `samber/cc-skills-golang@golang-benchmark` 技能获取高级基准测试：`b.Loop()`（Go 1.24+）、`benchstat`、从基准测试生成 profile、以及 CI 回归检测。

编写基准测试以测量性能和检测回归：

```go
func BenchmarkStringConcatenation(b *testing.B) {
    b.Run("plus-operator", func(b *testing.B) {
        for i := 0; i < b.N; i++ {
            result := "a" + "b" + "c"
            _ = result
        }
    })

    b.Run("strings.Builder", func(b *testing.B) {
        for i := 0; i < b.N; i++ {
            var builder strings.Builder
            builder.WriteString("a")
            builder.WriteString("b")
            builder.WriteString("c")
            _ = builder.String()
        }
    })
}
```

不同输入大小的基准测试：

```go
func BenchmarkFibonacci(b *testing.B) {
    sizes := []int{10, 20, 30}
    for _, size := range sizes {
        b.Run(fmt.Sprintf("n=%d", size), func(b *testing.B) {
            b.ReportAllocs()
            for i := 0; i < b.N; i++ {
                Fibonacci(size)
            }
        })
    }
}
```

## 并行测试

使用 `t.Parallel()` 并发运行测试：

```go
func TestParallelOperations(t *testing.T) {
    tests := []struct {
        name string
        data []byte
    }{
        {"small data", make([]byte, 1024)},
        {"medium data", make([]byte, 1024*1024)},
    }

    for _, tt := range tests {
        t.Run(tt.name, func(t *testing.T) {
            t.Parallel()
            is := assert.New(t)

            result := Process(tt.data)
            is.NotNil(result)
        })
    }
}
```

## 模糊测试

使用模糊测试发现边界情况和 bug：

```go
func FuzzReverse(f *testing.F) {
    f.Add("hello")
    f.Add("")
    f.Add("a")

    f.Fuzz(func(t *testing.T, input string) {
        reversed := Reverse(input)
        doubleReversed := Reverse(reversed)
        if input != doubleReversed {
            t.Errorf("Reverse(Reverse(%q)) = %q, want %q", input, doubleReversed, input)
        }
    })
}
```

## 示例作为文档

示例是由 `go test` 验证的可执行文档：

```go
func ExampleCalculatePrice() {
    price := CalculatePrice(100, 10.0)
    fmt.Printf("Price: %.2f\n", price)
    // Output: Price: 900.00
}

func ExampleCalculatePrice_singleItem() {
    price := CalculatePrice(1, 25.50)
    fmt.Printf("Price: %.2f\n", price)
    // Output: Price: 25.50
}
```

## 代码覆盖率

```bash
# 生成覆盖率文件
go test -coverprofile=coverage.out ./...

# 以 HTML 查看覆盖率
go tool cover -html=coverage.out

# 按函数查看覆盖率
go tool cover -func=coverage.out

# 总覆盖率百分比
go tool cover -func=coverage.out | grep total
```

## 集成测试

使用构建标签将集成测试与单元测试分离：

```go
//go:build integration

package mypackage

func TestDatabaseIntegration(t *testing.T) {
    db, err := sql.Open("postgres", os.Getenv("DATABASE_URL"))
    if err != nil {
        t.Fatal(err)
    }
    defer db.Close()

    // Test real database operations
}
```

单独运行集成测试：

```bash
go test -tags=integration ./...
```

Docker Compose fixtures、SQL schema 和集成测试套件，参考 [集成测试](./references/integration-testing.md)。

## Mocking

Mock 接口，而非具体类型。在消费处定义接口，然后创建 mock 实现。

Mock 模式、测试 fixtures 和时间 mock，参考 [Mocking](./references/mocking.md)。

## 使用 Linter 强制执行

许多测试最佳实践由 linter 自动强制执行：`thelper`、`paralleltest`、`testifylint`。参考 `samber/cc-skills-golang@golang-linter` 技能获取配置和使用方法。

## 交叉引用

- → 参考 `samber/cc-skills-golang@golang-stretchr-testify` 技能获取详细的 testify API（assert、require、mock、suite）
- → 参考 `samber/cc-skills-golang@golang-database` 技能（testing.md）获取数据库集成测试模式
- → 参考 `samber/cc-skills-golang@golang-concurrency` 技能获取使用 goleak 的 goroutine 泄漏检测
- → 参考 `samber/cc-skills-golang@golang-continuous-integration` 技能获取 CI 测试配置和 GitHub Actions 工作流
- → 参考 `samber/cc-skills-golang@golang-linter` 技能获取 testifylint 和 paralleltest 配置

## 快速参考

```bash
go test ./...                          # 所有测试
go test -run TestName ./...            # 按确切名称运行特定测试
go test -run TestName/subtest ./...    # 运行某测试内的子测试
go test -run 'Test(Add|Sub)' ./...     # 多个测试（正则 OR）
go test -run 'Test[A-Z]' ./...         # 以大写字母开头的测试
go test -run 'TestUser.*' ./...        # 匹配前缀的测试
go test -run '.*Validation.*' ./...    # 包含子串的测试
go test -run TestName/. ./...          # TestName 的所有子测试
go test -run '/(unit|integration)' ./... # 按子测试名称过滤
go test -race ./...                    # 竞态检测
go test -cover ./...                   # 覆盖率摘要
go test -bench=. -benchmem ./...       # 基准测试
go test -fuzz=FuzzName ./...           # 模糊测试
go test -tags=integration ./...        # 集成测试
```
