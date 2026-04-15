# 测试命名

## 测试函数

测试函数遵循 `Test` + 被测试对象名称 的形式。对子用例使用下划线。

```go
func TestParseToken(t *testing.T) { ... }
func TestServer_Handle(t *testing.T) { ... }           // method test
func TestParseToken_InvalidInput(t *testing.T) { ... }  // subcase
```

## 表驱动测试

表驱动测试用例名称 SHOULD 使用**全小写的描述性短语**，包括缩略词。输入字段使用 `input`，期望输出字段使用 `expected`，这样数据流向更清晰：

```go
tests := []struct {
    name         string
    input        string
    expectedCode int
    expectedErr  bool
}{
    {name: "empty input", input: "", expectedCode: 400, expectedErr: true},
    {name: "valid token", input: "abc123", expectedCode: 200},
    {name: "expired token", input: "exp", expectedCode: 401, expectedErr: true},
    {name: "invalid id", input: "???", expectedCode: 400, expectedErr: true},  // "id" not "ID"
}

// Bad — mixed case in test names
{name: "valid ID", ...}      // should be "valid id"
{name: "Empty Input", ...}   // should be "empty input"
```

## 测试辅助函数

在失败时会 panic 的测试辅助函数，按惯例使用 `must` 前缀：`mustLoadFixture()`、`mustParseURL()`。
