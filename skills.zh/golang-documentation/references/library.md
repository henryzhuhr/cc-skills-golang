# 库文档

→ 关于编写高质量 Example 测试函数，参见 `samber/cc-skills-golang@golang-testing` skill。

## 公有库 vs 私有库

并非所有文档都同样适用。要根据你的读者调整：

| 文档 | 公有库 | 私有库 |
| --- | --- | --- |
| 导出符号的文档注释 | 必需 | 必需 |
| 包注释 | 必需 | 必需 |
| README.md | 必需 | 必需 |
| 代码示例注释 | 要充足 | 要充足 |
| `ExampleXxx()` 测试函数 | 推荐 | 推荐 |
| Go Playground 演示 | 推荐 | 不适用（代码不公开） |
| pkg.go.dev / godoc | 主要文档入口 | 使用 `go doc` 本地查看或使用内部工具 |
| 文档网站 | 大型项目 | 仅在多个团队都会使用该库时需要 |
| 在 Context7/DeepWiki 等平台注册 | 推荐 | 不适用 |
| llms.txt | 推荐 | 可选 |
| CHANGELOG.md | 推荐 | 推荐 |
| CONTRIBUTING.md | 推荐 | 推荐（内部 wiki 也可以） |

**私有库** 也应该拥有优秀的文档注释和示例 - 团队会轮换、人员会遗忘，而 AI 代理也需要上下文才能有效协助。主要区别是你可以跳过面向公众的产物（playground、pkg.go.dev、各类注册平台）。

---

## Go Playground 演示

创建可在 Go Playground 上运行的演示，并把它们链接到文档注释中。这样用户无需安装就能试用你的库。仅适用于公有库。

在文档注释中加入一行 `Play:`：

```go
// Map applies fn to each element of the slice and returns a new slice.
//
// Play: https://go.dev/play/p/abc123xyz
//
// Example:
//
//	doubled := Map([]int{1, 2, 3}, func(x int) int { return x * 2 })
//	// doubled: [2, 4, 6]
func Map[T any, U any](s []T, fn func(T) U) []U {
```

当可用 `samber/go-playground-mcp` 工具时，使用它来创建并分享 playground URL。否则，请直接在 <https://go.dev/play/> 手动创建。

playground 演示的指南：

- 保持演示自包含 - 包含所有 import 和 `main()` 函数
- 先展示最常见的用法
- 展示真实场景中的示例
- 打印结果，这样点击“Run”时输出是可见的
- 加注释说明每个部分在做什么

---

## Example 测试函数

库必须为导出的 API 提供 Example 测试函数。Example 函数是可执行文档，它们会出现在 godoc 中，并由 `go test` 进行验证：

```go
// In map_example_test.go

package mypackage_test

import (
    "fmt"
    "github.com/{owner}/{repo}"
)

// ExampleMap demonstrates mapping over a slice.
func ExampleMap() {
    result := mypackage.Map([]int{1, 2, 3}, func(x int) int {
        return x * 2
    })
    fmt.Println(result)
    // Output: [2 4 6]
}

// ExampleMap_strings demonstrates mapping with string transformation.
func ExampleMap_strings() {
    result := mypackage.Map([]string{"hello", "world"}, strings.ToUpper)
    fmt.Println(result)
    // Output: [HELLO WORLD]
}
```

命名约定：

- `ExampleFuncName()` - 包级函数的示例
- `ExampleTypeName()` - 类型的示例
- `ExampleTypeName_MethodName()` - 方法的示例
- `ExampleFuncName_suffix()` - 同一个函数的多个示例（suffix 使用小写）
- `Example()` - 整个包的示例

`// Output:` 注释必须包含在内，`go test` 才能验证该示例。没有它，示例虽然能编译，但不会验证输出。

---

## 文档注释中的代码示例

在文档注释中要慷慨地给出示例。展示常见用法、边界情况和错误处理：

```go
// NewClient creates a new HTTP client with the given options.
//
// Example — basic client:
//
//	client := NewClient()
//
// Example — with custom timeout and retries:
//
//	client := NewClient(
//	    WithTimeout(10 * time.Second),
//	    WithRetries(3),
//	    WithRetryBackoff(time.Second),
//	)
//
// Example — with authentication:
//
//	client := NewClient(
//	    WithBearerToken(os.Getenv("API_TOKEN")),
//	)
func NewClient(opts ...Option) *Client {
```

---

## godoc 和 pkg.go.dev

当你打 tag 发布并且有人导入你的包时，文档注释会自动渲染到 [pkg.go.dev](https://pkg.go.dev)。这就是公开 Go 库的主要文档展示面。

**godoc 如何渲染注释：**

- 每个文档注释的第一句会显示在包索引中
- `// Package foo provides...` 会显示为包描述
- 代码块（缩进一个 tab）会渲染为格式化代码
- `# Heading` 语法（Go 1.19+）会创建章节
- `[Link text]` 语法会创建超链接
- `[Identifier]` 会链接到包中的其他符号
- `Deprecated:` 标记会有特殊样式

**对于私有库：** pkg.go.dev 不会索引私有模块。可以使用 `go doc` 在本地查看，或者在你的内部网络中运行 `pkgsite`。有些团队会搭建共享的 pkgsite 实例来托管内部 Go 模块。

```bash
# View docs for a specific symbol
go doc github.com/{owner}/{repo}.FuncName

# View full package docs
go doc -all github.com/{owner}/{repo}

# Start a local godoc server
go install golang.org/x/pkgsite/cmd/pkgsite@latest
pkgsite -http=:6060
# Then open http://localhost:6060
```

---

## 文档网站

对于较大的库或框架，可以考虑单独建立一个文档网站。

### 推荐框架

- **Docusaurus**（基于 React） - 适合大型项目，原生支持版本管理
- **MkDocs Material**（基于 Python） - 更简单的设置，搜索强、设计简洁

两者都可以部署到 Vercel。

### 推荐章节

遵循 [Diataxis 框架](https://diataxis.fr/) 来组织文档：

| 章节 | 目的 | 示例 |
| --- | --- | --- |
| 入门 | 第一步、安装、hello world | “5 分钟内安装并运行第一个查询” |
| 教程 | 分步学习 | “构建带认证的 REST API” |
| 操作指南 | 面向任务的操作手册 | “如何配置连接池” |
| 参考 | 完整 API 文档 | 从 godoc 自动生成 |
| 深入解析 / 内部实现 | 概念理解 | “调度器算法如何工作” |

### llms.txt

在仓库根目录添加 `llms.txt` 文件，帮助 AI 代理理解你的项目。可从 [templates/llms.txt](../assets/templates/llms.txt) 复制模板。

这是一个新兴约定，目的是让项目更适合 AI。把它和 README 放在一起。

### 注册以提升可发现性

让你的库更容易被 AI 代理和文档聚合器发现：

- **Context7** - <https://context7.com> - 提交你的库，以便纳入 AI 可访问的文档
- **DeepWiki** - <https://deepwiki.com> - 从 GitHub 仓库自动生成 wiki 风格文档
- **OpenDeep** - <https://opendeep.wiki> - 面向 AI 消费的开放文档平台
- **zRead** - <https://zread.ai> - 开发者文档阅读器
