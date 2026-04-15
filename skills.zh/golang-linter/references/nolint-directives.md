# Nolint 指令

## 语法

```go
//nolint:lintername // justification explaining why this suppression is needed
```

将该指令放在被标记代码的同一行，或紧挨着上一行。

## 规则

1. **必须指定 linter 名称** — 裸 `//nolint` 会抑制该行的所有 linter，并且无法追踪具体抑制了什么
2. **必须添加理由注释** — 未来的读者（以及未来的你）都需要知道原因
3. **`nolintlint` linter 会强制执行这两条规则** — 它会标记裸 `//nolint` 和缺少理由的情况
4. **在抑制之前必须先修复根因** — 只有在确认这是误报或有意模式后，才进行抑制

## 示例

```go
// Specific linter with reason
//nolint:errcheck // fire-and-forget logging, error not actionable
_ = logger.Sync()

// Type assertion is safe because preceding type switch guarantees the type
v := x.(MyType) //nolint:forcetypeassert // guaranteed by type switch on line 42

// Orchestration function has inherent complexity
//nolint:gocyclo // orchestration function coordinating 8 subsystems
func orchestrate() error {

// Table-driven test with many cases
//nolint:funlen // table-driven test, length is proportional to case count
func TestParser(t *testing.T) {

// Intentional parallel structure is clearer than abstracting
//nolint:dupl // intentional parallel structure for readability
```

## 多个 linter

在一行上用逗号分隔来抑制多个 linter：

```go
//nolint:errcheck,gosec // fire-and-forget in test helper
```

## 何时抑制，何时修复

**应修复**（几乎总是）：

- `errcheck` — 检查错误，即使只是记录日志
- `govet` — 这些通常是真实 bug
- `staticcheck` — 废弃 API 使用、逻辑错误
- `bodyclose`、`sqlclosecheck` — 资源泄漏是真问题

**可抑制**（需有理由）：

- `funlen` — 带有很多 case 的表驱动测试
- `gocyclo` — 拆分会破坏流程的编排函数
- `dupl` — 有意保留的并行结构，比抽象更清晰
- `exhaustive` — 当默认分支有意处理其余值时
- `goconst` — 当提取为常量会降低可读性时（例如测试断言）

**没有强有力理由不要抑制**：

- 安全类 linter（`bodyclose`、`sqlclosecheck`、`rowserrcheck`）— 它们捕获的是真实资源泄漏
- 生产代码路径上的 `errcheck` — 未检查错误会导致静默失败
