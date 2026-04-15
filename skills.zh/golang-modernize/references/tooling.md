# 工具链现代化

除了 Go 语言本身之外，也应建议更新所有能以低风险带来代码质量或安全收益的非功能性开发工具。这些属于低风险、高收益的改进：CI actions/plugins、linters（如 golangci-lint）、SAST 工具（如 gosec、Snyk、Semgrep）、漏洞扫描器（如 govulncheck、Trivy）、Docker 基础镜像、测试覆盖率报告工具、依赖管理机器人（如 Renovate、Dependabot）等。

## 升级到最新 Go 版本

将项目 `go.mod` 中的 `go` 指令与最新稳定版本比较，并在需要时建议同时更新它以及 `toolchain` 指令。每个 Go 版本都会带来性能提升、安全修复和新特性。

```bash
# 检查当前版本
go version

# 更新 go.mod 的目标版本
go mod edit -go=1.26

# 更新 toolchain
go get toolchain@latest
```

## golangci-lint v2 _(golangci-lint v2.0.0+, March 2025)_

升级到 golangci-lint v2。**Migration**：运行 `golangci-lint migrate` 将 v1 配置转换为 v2。推荐配置见 `samber/cc-skills-golang@golang-linter` skill。

## govulncheck _(works best with Go 1.22+)_

`govulncheck` 使用 `vuln.go.dev` 上的 Go 漏洞数据库扫描 Go 代码中的已知漏洞。它会分析调用图，只报告**可达的**漏洞。

**注意**：漏洞数据库会跟踪自 Go 1.18 起标准库中的问题。第三方模块漏洞则与 Go 版本无关，都会被跟踪。为获得更好的结果（更准确的调用图分析），建议使用 Go 1.22+。

```bash
# 安装
go install golang.org/x/vuln/cmd/govulncheck@latest

# 扫描源代码
govulncheck ./...

# 扫描已编译二进制
govulncheck -mode=binary ./myapp
```

## Profile-Guided Optimization (PGO) _(Go 1.21+)_

PGO 自 Go 1.21 起正式可用，通常可带来 2-14% 的性能提升：

```bash
# 1. 构建并运行 CPU profiling
go test -cpuprofile=default.pgo -bench=. ./...

# 2. 将 default.pgo 放到主包目录
# 3. 重新构建，PGO 会自动生效
go build ./...
```

Go 1.22+ 进一步扩展了 PGO，可对更多接口调用执行 devirtualize。Go 1.23+ 则将 PGO 的构建时间开销降低到个位数百分比。
