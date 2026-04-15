# Linter 参考

golangci-lint v2 在项目根目录使用带有 `version: "2"` 的 `.golangci.yml`。

`.golangci.yml` 的关键部分：

- **`run`** — 并发、超时、是否包含测试、目录排除
- **`linters.enable`** / **`linters.disable`** — 哪些 linter 处于启用状态
- **`linters.settings`** — 每个 linter 的阈值和选项
- **`formatters`** — 代码格式化器（gofmt、gofumpt）
- **`issues`** — 输出限制、排除规则

添加一个 linter：把它加入 `linters.enable`，并可选地在 `linters.settings` 中配置。

禁用一个 linter：把它移到 `linters.disable`，并用注释说明原因。

## Linter 分类

推荐配置会在以下领域启用 linter：

| 领域 | Linter | 可发现的问题 |
| --- | --- | --- |
| 正确性 | govet, staticcheck, unused, errcheck, nilerr, forcetypeassert, copyloopvar | Bug、未检查的错误、标准库误用 |
| 风格 | gocritic, revive, wsl_v5, whitespace, godot, misspell, predeclared, errname | 可读性、命名、一致性 |
| 复杂度 | gocyclo, nestif, funlen, dupl | 过于复杂或重复的代码 |
| 性能 | perfsprint, unconvert, ineffassign, goconst | 转换、字符串操作、无效赋值 |
| 安全性 | bodyclose, sqlclosecheck, rowserrcheck | 资源泄漏（HTTP、SQL） |
| 测试 | thelper, paralleltest, testifylint | 测试卫生和最佳实践 |
| 现代化 | modernize, intrange, usestdlibvars, exhaustive, nolintlint | 现代 Go 习惯用法、lint 卫生 |
| 格式化 | gofmt, gofumpt | 代码格式 |

所有这些 linter 都在 [推荐的 `.golangci.yml`](./.golangci.yml) 中启用，并按领域组织。

### 正确性与安全

- **govet** — Go 内置检查器：copylocks、printf 格式不匹配、结构体标签校验、context 存入结构体、不可达代码、nil 解引用
- **staticcheck** — 广泛的静态分析：废弃 API、常见错误、不必要代码、简化、标准库误用
- **unused** — 检测未使用的变量、函数、类型和结构体字段
- **errcheck** — 确保所有错误返回都被检查，包括类型断言（配置了 `check-type-assertions: true`）
- **nilerr** — 检测在 `err` 非空时返回 `nil` error（静默失败的常见来源）
- **forcetypeassert** — 标记未使用 comma-ok 检查的类型断言（`v := x.(T)` 而不是 `v, ok := x.(T)`）
- **copyloopvar** — 检测循环变量复制问题（Go 1.22+）

### 风格与可读性

- **gocritic** — 带有明确倾向的风格检查：不必要的转换、range 复制、append-assign 模式、冗余代码
- **revive** — 导出类型的命名约定、未导出返回值、接收者命名、错误命名、重复包名
- **wsl_v5** — 空白和空行规则，用于视觉分组和提升可读性
- **whitespace** — 检测函数体中的行尾空格和不必要空行
- **godot** — 确保导出符号注释以句号结尾
- **misspell** — 捕获标识符和注释中的常见英文拼写错误
- **predeclared** — 标记对 Go 内置标识符的遮蔽（例如把变量命名为 `len`、`cap`、`error`）
- **errname** — 强制错误命名约定：错误类型后缀为 `Error`（如 `DecodeError`），错误变量前缀为 `Err`（如 `ErrNotFound`）

### 复杂度

- **gocyclo** — 圈复杂度阈值（配置为 13）。超过此值的函数应拆分
- **nestif** — 检测深度嵌套的 if/else 链，它们会损害可读性
- **funlen** — 函数长度限制（配置为 120 行、80 条语句）
- **dupl** — 代码重复检测（配置为 20 个 token 的阈值）

### 性能

- **perfsprint** — 建议使用更快的 `fmt.Sprintf` 替代方案（例如用 `strconv.Itoa` 替代 `fmt.Sprintf("%d", n)`）
- **unconvert** — 检测不必要的类型转换（例如 `int(x)`，而 `x` 本来就是 `int`）
- **ineffassign** — 检测赋值后从未被读取的变量
- **goconst** — 检测应提取为常量的重复字符串/数字字面量（配置为：最小长度 2，最少出现 3 次）

### 安全与资源

- **bodyclose** — 确保 HTTP 响应体被关闭（未关闭的 body 会泄漏连接）
- **sqlclosecheck** — 确保 `sql.Rows` 和 `sql.Stmt` 在使用后被关闭
- **rowserrcheck** — 确保遍历后检查 `sql.Rows.Err()`

### 测试

- **thelper** — 确保测试辅助函数调用 `t.Helper()`，使失败定位到正确的调用处
- **paralleltest** — 检测缺少 `t.Parallel()` 调用的测试和子测试
- **testifylint** — 强制 testify 最佳实践（例如用 `assert.Equal(t, expected, actual)` 而不是 `assert.True(t, expected == actual)`）

### 现代化与元检查

- **modernize** — 检测可使用更新 Go 特性重写的代码（需要 golangci-lint v2.6.0+）
- **intrange** — 建议用 `range N` 代替 C 风格 `for i := 0; i < N; i++` 循环（Go 1.22+）
- **usestdlibvars** — 用标准库常量替换硬编码字符串/数字（例如用 `http.MethodGet` 代替 `"GET"`）
- **exhaustive** — 确保针对枚举类型的 switch 语句覆盖所有可能值
- **nolintlint** — 强制正确使用 `//nolint` 指令：要求写出 linter 名称和理由注释（配置了 `require-explanation` 和 `require-specific`）

### 格式化

通过 `golangci-lint fmt ./...` 运行格式化器：

- **gofmt** — 标准 Go 格式化器（规范格式）
- **gofumpt** — 更严格的格式化器，带有额外规则（配置了 `extra-rules: true`）：一致的空行、分组导入、简化代码模式
