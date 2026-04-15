# 测试、基准和示例

## 文件命名规范

Go 使用后缀来区分测试相关文件：

| 后缀 | 用途 | 构建标签 |
| --- | --- | --- |
| `_test.go` | 测试 | 不包含在正常构建中 |
| `_bench_test.go` | 基准测试 | 不包含在正常构建中 |
| `_example_test.go` | 验证输出的示例 | 不包含在正常构建中 |
| 无后缀 | 常规代码 | 包含在所有构建中 |

## 测试放置位置

**测试与对应代码放在同一目录：**

```
internal/
├── handler/
│   ├── handler.go          # 生产代码
│   ├── handler_test.go     # handler 测试
│   └── handler_bench_test.go  # 基准测试（可选）
├── service/
│   ├── service.go
│   └── service_test.go
└── model/
    ├── user.go
    └── user_test.go

pkg/
└── logger/
    ├── logger.go
    └── logger_test.go
```

**关键原则：**

- 测试与代码在**同一个包**中（例如 `package handler`）
- 测试文件与对应代码在**同一目录**中
- 所有测试文件使用 `_test.go` 后缀

## 测试包选项

编写测试时，包声明有两种选择：

**选项 1：同包（白盒测试）**

```go
package handler  // 同一包，可以访问未导出成员

import "testing"

func TestHandler(t *testing.T) {
    // 可以访问未导出的函数和类型
    internalFunction()
}
```

**选项 2：带 `_test` 后缀的包（黑盒测试）**

```go
package handler_test  // 不同包，仅能访问导出 API

import "testing"

func TestHandler(t *testing.T) {
    // 只能访问导出的函数和类型
    handler.PublicMethod()
}
```

**何时使用：**

- 使用**同包**进行需要测试内部逻辑的单元测试
- 使用**`_test` 后缀**进行集成/行为测试

## 基准测试

基准测试使用 `_bench_test.go` 后缀，包含以 `Benchmark` 为前缀的函数。

## 示例

示例有两个作用：文档和验证。

**在库中**——使用 `*_example_test.go` 文件：

```
pkg/
└── logger/
    ├── logger.go
    ├── logger_test.go
    └── logger_example_test.go     # 示例
```

**示例函数格式：**

```go
package logger

import "fmt"

func ExampleLogger_Info() {
    log := New()
    log.Info("processing started")
    log.Info("processing complete")
    // Output:
    // INFO: processing started
    // INFO: processing complete
}
```

**关键点：**

- 示例函数必须以 `Example` 开头
- `// Output:` 注释用于验证输出
- 示例是可运行的测试：如果输出不匹配，`go test` 会失败
- `godoc` 将示例显示为文档
- 文件名格式：`{package}_example_test.go`（例如 `logger_example_test.go`）

**可执行示例**（独立演示程序）：

```
examples/
└── basic-usage/
    └── main.go                    # 可执行示例
```

## 测试工具

当有共享测试辅助代码时，使用专用包：

```
test/
└── testutils/
    ├── mock.go
    └── fixtures.go
```

或使用 `internal/testutil` 模式：

```
internal/
└── testutil/
    ├── mock.go
    └── fixtures.go
```

## 测试夹具

Fixture 是在多个测试间使用的测试数据文件。使用以下模式之一：

**选项 1：本地 testdata 目录**（包专用 fixture）

```
internal/
└── handler/
    ├── handler.go
    ├── handler_test.go
    └── testdata/
        ├── users.json
        ├── request_valid.json
        └── request_invalid.json
```

**选项 2：全局 test 目录**（跨包共享 fixture）

```
test/
└── fixtures/
    ├── users.json
    ├── products.json
    └── responses/
        ├── success.json
        └── error.json
```

**选项 3：嵌入式 fixture**（Go 1.16+，使用 `//go:embed`）

```
internal/
└── handler/
    ├── handler.go
    ├── handler_test.go
    └── testdata/
        └── users.json
```

**重要说明：**

- Go 在构建常规包时会忽略 `testdata` 目录
- 使用 `testdata/` 存放包专用的测试数据
- 使用 `test/fixtures/` 存放跨包共享的 fixture
- 不要在 `testdata/` 中放 `.go` 文件——它们会被忽略

## 运行测试

```bash
go test ./...                    # 运行所有测试
go test ./internal/handler       # 测试特定包
go test -v ./...                 # 详细输出
go test -race ./...              # 竞态检测
go test -cover ./...             # 覆盖率报告
go test -short ./...             # 跳过长时间运行的测试
```

## 测试文件汇总

| 文件类型 | 后缀 | 包 | 用途 |
| --- | --- | --- | --- |
| 测试 | `*_test.go` | `package X` 或 `package X_test` | 单元/集成测试 |
| 基准 | `*_bench_test.go` | 与代码相同 | 性能测试 |
| 示例（godoc） | `*_example_test.go` | 与代码相同 | 文档 + 验证 |
| 可执行示例 | 无后缀 | `package main` | 独立演示程序 |
| 测试工具 | `*_test.go` | `package testutil` | 共享测试辅助代码 |
