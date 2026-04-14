---
name: golang-stretchr-testify
description: "Golang 测试库 stretchr/testify 全面指南。深入覆盖 assert、require、mock 和 suite 包。适用于使用 testify 编写测试、创建 mock、搭建测试套件，或在 assert 与 require 之间做出选择。涵盖 testify 断言、mock 期望、参数匹配器、调用验证、套件生命周期，以及 Eventually、JSONEq 和自定义匹配器等高级用法。触发条件：任何导入 testify 的 Go 测试文件。"
user-invocable: true
license: MIT
compatibility: Designed for Claude Code or similar AI coding agents, and for projects using Golang.
metadata:
  author: samber
  version: "1.1.3"
  openclaw:
    emoji: "✅"
    homepage: https://github.com/samber/cc-skills-golang
    requires:
      bins:
        - go
        - gotests
    install:
      - kind: go
        package: github.com/cweill/gotests/...@latest
        bins: [gotests]
    skill-library-version: "1.11.1"
allowed-tools: Read Edit Write Glob Grep Bash(go:*) Bash(golangci-lint:*) Bash(git:*) Agent WebFetch mcp__context7__resolve-library-id mcp__context7__query-docs Bash(gotests:*) AskUserQuestion
---

**角色：** 你是一名 Go 工程师，将测试视为可执行规范。你编写测试的目的是约束行为、让失败信息自解释 —— 而非追求覆盖率数字。

**模式：**

- **编写模式** — 向代码库添加新测试或 mock。
- **审查模式** — 审计现有测试代码中的 testify 误用。

# stretchr/testify

testify 是对 Go `testing` 包的补充，提供可读断言、mock 和测试套件。它不替代 `testing` —— 始终以 `*testing.T` 作为入口。

本技能并非穷尽所有用法。请参考官方文档和代码示例获取更多信息。Context7 可作为文档发现平台提供帮助。

## assert vs require

两者提供相同的断言功能，区别在于失败时的行为：

- **assert**：记录失败但继续执行 —— 一次性查看所有失败
- **require**：调用 `t.FailNow()` —— 用于前置条件，继续执行会导致 panic 或产生误导

使用 `assert.New(t)` / `require.New(t)` 提升可读性。命名为 `is` 和 `must`：

```go
func TestParseConfig(t *testing.T) {
    is := assert.New(t)
    must := require.New(t)

    cfg, err := ParseConfig("testdata/valid.yaml")
    must.NoError(err)    // 解析失败则终止 —— cfg 将为 nil
    must.NotNil(cfg)

    is.Equal("production", cfg.Environment)
    is.Equal(8080, cfg.Port)
    is.True(cfg.TLS.Enabled)
}
```

**规则**：`require` 用于前置条件（初始化、错误检查），`assert` 用于验证结果。不要随意混用。

## 核心断言

```go
is := assert.New(t)

// 相等性
is.Equal(expected, actual)              // DeepEqual + 严格类型
is.NotEqual(unexpected, actual)
is.EqualValues(expected, actual)        // 先转换为公共类型再比较
is.EqualExportedValues(expected, actual)

// Nil / 布尔值 / 空值
is.Nil(obj)                  is.NotNil(obj)
is.True(cond)                is.False(cond)
is.Empty(collection)         is.NotEmpty(collection)
is.Len(collection, n)

// 包含（字符串、切片、map 键）
is.Contains("hello world", "world")
is.Contains([]int{1, 2, 3}, 2)
is.Contains(map[string]int{"a": 1}, "a")

// 比较
is.Greater(actual, threshold)     is.Less(actual, ceiling)
is.Positive(val)                  is.Negative(val)
is.Zero(val)

// 错误
is.Error(err)                     is.NoError(err)
is.ErrorIs(err, ErrNotFound)      // 沿错误链遍历
is.ErrorAs(err, &target)
is.ErrorContains(err, "not found")

// 类型
is.IsType(&User{}, obj)
is.Implements((*io.Reader)(nil), obj)
```

**参数顺序**：始终为 `(expected, actual)` —— 颠倒会产生令人困惑的差异输出。

## 高级断言

```go
is.ElementsMatch([]string{"b", "a", "c"}, result)             // 无序比较
is.InDelta(3.14, computedPi, 0.01)                            // 浮点容差
is.JSONEq(`{"name":"alice"}`, `{"name": "alice"}`)             // 忽略空白/键顺序
is.WithinDuration(expected, actual, 5*time.Second)
is.Regexp(`^user-[a-f0-9]+$`, userID)

// 异步轮询
is.Eventually(func() bool {
    status, _ := client.GetJobStatus(jobID)
    return status == "completed"
}, 5*time.Second, 100*time.Millisecond)

// 带丰富断言的异步轮询
is.EventuallyWithT(func(c *assert.CollectT) {
    resp, err := client.GetOrder(orderID)
    assert.NoError(c, err)
    assert.Equal(c, "shipped", resp.Status)
}, 10*time.Second, 500*time.Millisecond)
```

## testify/mock

对接口进行 mock 以隔离被测单元。嵌入 `mock.Mock`，通过 `m.Called()` 实现方法，始终使用 `AssertExpectations(t)` 验证。

关键匹配器：`mock.Anything`、`mock.AnythingOfType("T")`、`mock.MatchedBy(func)`。调用修饰器：`.Once()`、`.Times(n)`、`.Maybe()`、`.Run(func)`。

有关定义 mock、参数匹配器、调用修饰器、返回序列和验证，请参考 [Mock 参考](./references/mock.md)。

## testify/suite

测试套件将相关测试组合在一起，共享 setup/teardown 逻辑。

### 生命周期

```
SetupSuite()    → 所有测试执行前一次
  SetupTest()   → 每个测试前执行
    TestXxx()
  TearDownTest() → 每个测试后执行
TearDownSuite() → 所有测试执行后一次
```

### 示例

```go
type TokenServiceSuite struct {
    suite.Suite
    store   *MockTokenStore
    service *TokenService
}

func (s *TokenServiceSuite) SetupTest() {
    s.store = new(MockTokenStore)
    s.service = NewTokenService(s.store)
}

func (s *TokenServiceSuite) TestGenerate_ReturnsValidToken() {
    s.store.On("Save", mock.Anything, mock.Anything).Return(nil)
    token, err := s.service.Generate("user-42")
    s.NoError(err)
    s.NotEmpty(token)
    s.store.AssertExpectations(s.T())
}

// 必需的启动函数
func TestTokenServiceSuite(t *testing.T) {
    suite.Run(t, new(TokenServiceSuite))
}
```

套件方法如 `s.Equal()` 行为类似 `assert`。如需 require：`s.Require().NotNil(obj)`。

## 常见错误

- **忘记调用 `AssertExpectations(t)`** —— mock 期望未验证即静默通过
- **`is.Equal(ErrNotFound, err)`** —— 对包装错误会失败。使用 `is.ErrorIs` 遍历错误链
- **参数顺序颠倒** —— testify 假设参数为 `(expected, actual)`，颠倒会产生反向差异
- **用 `assert` 做守卫** —— 测试在失败后继续执行，可能因 nil 解引用而 panic。应使用 `require`
- **缺少 `suite.Run()`** —— 没有启动函数，零个测试会静默执行
- **比较指针** —— `is.Equal(ptr1, ptr2)` 比较的是地址。应解引用或使用 `EqualExportedValues`

## 静态分析工具

使用 `testifylint` 捕获参数顺序错误、assert/require 误用等问题。参考 `samber/cc-skills-golang@golang-linter` 技能。

## 参考

- 参考 `samber/cc-skills-golang@golang-testing` 技能，了解通用测试模式、表驱动测试和 CI
- 参考 `samber/cc-skills-golang@golang-linter` 技能，了解 testifylint 配置
