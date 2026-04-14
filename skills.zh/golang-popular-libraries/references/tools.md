# Go 开发工具

## 调试

**Delve**（<https://github.com/go-delve/delve>）Go 编程语言的调试器。Go 程序的源码级调试器。

## Lint 与代码质量

**golangci-lint**（<https://github.com/golangci/golangci-lint>）快速 Go linter 运行器。并行运行多个 linter，高度可配置，Go 代码质量的行业标准。

## 测试

**gotest**（标准库 - go test）Go 的内置测试命令。运行测试、生成覆盖率报告、基准测试代码。

**cover**（golang.org/x/tools/cmd/cover）Go 测试的覆盖率分析工具。生成和可视化测试覆盖率报告。

**benchstat**（golang.org/x/perf/cmd/benchstat）基准测试比较工具。计算基准测试结果的统计比较以确定性能显著性。

**goleak**（<https://github.com/uber-go/goleak>）Go 测试的 goroutine 泄漏检测器。验证测试不会在运行之间泄漏 goroutine。

## 依赖管理

**go-mod-outdated**（<https://github.com/psampaz/go-mod-outdated>）查找 go.mod 中过时的依赖。帮助安全地保持依赖最新。

**goweight**（<https://github.com/jondot/goweight>）分析包依赖并计算权重。帮助识别重型依赖和传递膨胀。
