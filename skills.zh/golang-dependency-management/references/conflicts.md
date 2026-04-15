# 依赖冲突与解决

## 诊断冲突

```bash
# 查看某个模块为什么会出现在构建中
go mod why -m github.com/some/module

# 查看当前选中的版本
go list -m github.com/some/module

# 查看完整的需求图
go mod graph

# 列出构建中的所有模块
go list -m all
```

## 解决策略

**强制指定某个版本**（当两个依赖要求不兼容版本时）：

```bash
go mod edit -replace=example.com/pkg@v1.2.0=example.com/pkg@v1.3.1
```

```go
// go.mod
replace example.com/pkg v1.2.0 => example.com/pkg v1.3.1
```

**使用本地 fork**（用于调试或打补丁）：

```bash
replace example.com/pkg => ../my-local-fork
```

**屏蔽有问题的版本**：

```bash
go mod edit -exclude=example.com/pkg@v1.3.0
```

当某个版本被 exclude 后，任何对该版本的要求都会被重定向到下一个更高的可用版本。

**强制升级传递依赖**：

```bash
go get github.com/transitive/dep@v1.5.0
```

这会在你的 `go.mod` 中添加一个显式要求，覆盖传递依赖链通过 MVS 原本会选出的版本。

## 解决流程

1. 运行 `go mod graph` 和 `go mod why -m <module>`，了解依赖链
2. 找出是哪个直接依赖引入了冲突版本
3. 先尝试升级直接依赖：`go get github.com/direct/dep@latest`
4. 如果仍未解决，再把 `replace` 或 `exclude` 作为临时修复手段
5. 运行 `go mod tidy` 清理
6. 用 `go build ./...` 和 `go test ./...` 验证

**重要**：`replace` 和 `exclude` 只会在**主模块**的 `go.mod` 中生效。它们在你的模块作为依赖被使用时会被忽略。发布库之前要移除 `replace` 指令。

## Retract（适用于模块作者）

将某些版本标记为有问题或误发布：

```go
// go.mod
retract v1.0.0         // 认证中存在严重 bug
retract [v1.1.0, v1.2.0] // 有问题版本的范围
```

被 retract 的版本仍然可以下载，但 `go get` 默认不会选中它们，而且 `go list -m -u` 会对它们发出警告。
