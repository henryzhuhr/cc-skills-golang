# 依赖审计

## 测试依赖与二进制依赖

Go 的 `go.mod` **不会**区分仅测试依赖和生产依赖。所有模块都会一起出现在其中，只是 `// indirect` 用来标记传递依赖。

### 二进制里会包含什么

- `*_test.go` 文件**永远不会**被 `go build` 编译，只会在 `go test` 时编译
- 只被测试文件导入的包不会链接进最终二进制
- 但这些模块仍然会出现在 `go.mod` 中

### 模块图裁剪（Go 1.17+）

如果 `go.mod` 中使用 `go 1.17` 或更高版本，Go 会裁剪模块图：其他模块测试才需要的传递依赖会从构建图中排除。这样可以减小 `go.mod` 规模，并避免下载不必要的模块。

### 升级时是否包含测试依赖

```bash
go get -u ./...       # Upgrade deps, EXCLUDING test-only deps
go get -u -t ./...    # Upgrade deps, INCLUDING test-only deps
```

### 对二进制体积的影响

要检查某个大依赖是否真的被链接进二进制（还是只在测试中使用），可以用 `goweight` 或 `go-size-analyzer` - 如果这个包没有出现在二进制拆解中，它就是测试专用的，不会增加二进制体积。

## 使用 govulncheck 做漏洞扫描

`govulncheck` 会报告影响你代码的已知漏洞。它使用静态分析来缩小报告范围，只显示你的项目实际调用到的代码路径上的漏洞 - 这与通用 CVE 扫描器不同，后者会把依赖树中出现的每个依赖都标记出来，不管是否真的被使用。

```bash
# 扫描源码（最常见）
govulncheck ./...

# 扫描已编译二进制
govulncheck -mode=binary ./bin/myapp

# JSON 输出（用于 CI 集成）
govulncheck -format json ./...

# 分析时包含测试代码
govulncheck -test ./...
```

输出会显示漏洞 ID、受影响模块、修复版本，以及从你的代码到易受攻击函数的调用链。如果某个依赖存在漏洞，但你的代码从未调用过受影响的函数，`govulncheck` 就不会标记它。

关于 CI 流水线集成，参见 `samber/cc-skills-golang@golang-continuous-integration` skill。

## 使用 go-mod-outdated 跟踪过期依赖

使用 `psampaz/go-mod-outdated`。

```bash
# 显示有可用更新的过期直接依赖
go list -u -m -json all | go-mod-outdated -update -direct

# 如果依赖已过期，则让 CI 失败
go list -u -m -json all | go-mod-outdated -update -direct -ci

# Markdown 输出
go list -u -m -json all | go-mod-outdated -update -direct -style markdown
```

输出列包括：MODULE、CURRENT 版本、WANTED（最新 minor/patch）、LATEST（最新整体版本）以及 VALID TIMESTAMPS（如果某个“更新”在时间上比当前版本更旧，会发出警告）。

## 使用 goweight 分析依赖体积

使用 `jondot/goweight`。

`goweight` 会按体积贡献大小列出二进制中链接的每个包。用它来识别臃肿的依赖，并评估是否有更轻量的替代方案。

```bash
goweight          # 按大小排序
goweight --json   # 用于 CI 跟踪的 JSON 输出
```

**现代替代方案**：[go-size-analyzer](https://github.com/Zxilly/go-size-analyzer)（`gsa`）支持 ELF、Mach-O、PE 和 WebAssembly 格式，并提供交互式 HTML/SVG 可视化：

```bash
go install github.com/nicholasgasior/gsa@latest
go build -o ./myapp ./cmd/myapp
gsa -f html -o size-report.html ./myapp
```
