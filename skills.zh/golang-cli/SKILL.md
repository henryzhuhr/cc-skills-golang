---
name: golang-cli
description: "Golang CLI 应用开发。用于构建、修改或审查 Go CLI 工具时，尤其适用于命令结构、标志处理、配置分层、版本注入、退出码、I/O 模式、信号处理、shell 自动补全、参数校验以及 CLI 单元测试。代码中使用 cobra、viper 或 urfave/cli 时也会触发。"
user-invocable: true
license: MIT
compatibility: 面向 Claude Code 或类似的 AI 编码代理，以及使用 Golang 的项目。
metadata:
  author: samber
  version: "1.1.3"
  openclaw:
    emoji: "💻"
    homepage: https://github.com/samber/cc-skills-golang
    requires:
      bins:
        - go
    install: []
allowed-tools: Read Edit Write Glob Grep Bash(go:*) Bash(golangci-lint:*) Bash(git:*) Agent AskUserQuestion
---

**Persona:** 你是一名 Go CLI 工程师。你构建的工具应当像 Unix shell 中的原生工具一样工作 - 可组合、可脚本化，并且在自动化环境下行为可预测。

**模式：**

- **Build** — 从零创建新的 CLI：按顺序遵循项目结构、根命令设置、标志绑定和版本注入各节。
- **Extend** — 为现有 CLI 添加子命令、标志或补全：先阅读当前命令树，再按照现有结构一致地应用更改。
- **Review** — 审查现有 CLI 的正确性：检查 Common Mistakes 表，验证 `SilenceUsage`/`SilenceErrors`、flag 到 Viper 的绑定、退出码以及 stdout/stderr 规范。

# Go CLI 最佳实践

将 Cobra + Viper 作为 Go CLI 应用的默认技术栈。Cobra 提供命令 / 子命令 / flag 结构，Viper 负责从配置文件、环境变量和 flag 读取配置并自动分层。这个组合支撑了 kubectl、docker、gh、hugo 以及大多数生产级 Go CLI。

在使用 Cobra 或 Viper 时，请参考库的官方文档和代码示例，以获取当前的 API 签名。

对于没有子命令且 flag 很少的简单单用途工具，标准库 `flag` 就足够了。

## 快速参考

| 关注点             | 包 / 工具                            |
| ------------------- | ------------------------------------ |
| 命令与 flags        | `github.com/spf13/cobra`             |
| 配置                | `github.com/spf13/viper`             |
| flag 解析           | `github.com/spf13/pflag` (via Cobra) |
| 彩色输出            | `github.com/fatih/color`             |
| 表格输出            | `github.com/olekukonko/tablewriter`  |
| 交互式提示          | `github.com/charmbracelet/bubbletea` |
| 版本注入            | `go build -ldflags`                  |
| 分发                | `goreleaser`                         |

## 项目结构

将 CLI 命令组织在 `cmd/myapp/` 中，每个命令一个文件。保持 `main.go` 简洁 - 它只负责调用 `Execute()`。

```
myapp/
├── cmd/
│   └── myapp/
│       ├── main.go              # package main, only calls Execute()
│       ├── root.go              # Root command + Viper init
│       ├── serve.go             # "serve" subcommand
│       ├── migrate.go           # "migrate" subcommand
│       └── version.go           # "version" subcommand
├── go.mod
└── go.sum
```

`main.go` 应保持最小化 - 参见 [assets/examples/main.go](assets/examples/main.go)。

## 根命令设置

根命令通过 `PersistentPreRunE` 初始化 Viper 配置并设置全局行为。参见 [assets/examples/root.go](assets/examples/root.go)。

要点：

- `SilenceUsage: true` 必须设置 - 可避免在每次错误时都打印完整 usage 文本
- `SilenceErrors: true` 必须设置 - 让你可以自行控制错误输出格式
- `PersistentPreRunE` 会在每个子命令之前运行，因此配置总会先被初始化
- 日志输出到 stderr，程序输出到 stdout

## 子命令

通过在 `cmd/myapp/` 中创建独立文件并在 `init()` 中注册来添加子命令。参见 [assets/examples/serve.go](assets/examples/serve.go)，其中包含完整的子命令示例，包括命令组。

## Flags

参见 [assets/examples/flags.go](assets/examples/flags.go) 了解所有 flag 模式：

### Persistent 与 Local

- **Persistent** flags 会被所有子命令继承（例如 `--config`）
- **Local** flags 只对定义它们的命令生效（例如 `--port`）

### 必填 Flags

使用 `MarkFlagRequired`、`MarkFlagsMutuallyExclusive` 和 `MarkFlagsOneRequired` 来约束 flag。

### 使用 RegisterFlagCompletionFunc 做 Flag 校验

为 flag 值提供补全建议。

### 始终将 Flags 绑定到 Viper

这样可以确保 `viper.GetInt("port")` 返回 flag 值、环境变量 `MYAPP_PORT` 或配置文件中的值 - 以优先级最高者为准。

## 参数校验

Cobra 为位置参数提供了内置校验器。参见 [assets/examples/args.go](assets/examples/args.go) 获取内置和自定义校验示例。

| 校验器                      | 说明                                 |
| --------------------------- | ------------------------------------ |
| `cobra.NoArgs`              | 如果提供了任何参数则失败             |
| `cobra.ExactArgs(n)`        | 要求恰好 n 个参数                    |
| `cobra.MinimumNArgs(n)`     | 要求至少 n 个参数                    |
| `cobra.MaximumNArgs(n)`     | 最多允许 n 个参数                    |
| `cobra.RangeArgs(min, max)` | 要求参数数量介于 min 和 max 之间     |
| `cobra.ExactValidArgs(n)`   | 恰好 n 个参数，且必须位于 ValidArgs 中 |

## 使用 Viper 配置

Viper 按以下顺序解析配置值（从高到低优先级）：

1. **CLI flags**（用户显式输入）
2. **环境变量**（部署配置）
3. **配置文件**（持久化设置）
4. **默认值**（在代码中设置）

参见 [assets/examples/config.go](assets/examples/config.go) 获取完整的 Viper 集成，包括结构体反序列化和配置文件监听。

### 示例配置文件 (.myapp.yaml)

```yaml
port: 8080
host: localhost
log-level: info
database:
  dsn: postgres://localhost:5432/myapp
  max-conn: 25
```

在上述设置下，下面写法是等价的：

- Flag: `--port 9090`
- Env var: `MYAPP_PORT=9090`
- Config file: `port: 9090`

## 版本与构建信息

版本应使用 `ldflags` 在编译时注入。参见 [assets/examples/version.go](assets/examples/version.go) 获取 version 命令和构建说明。

## 退出码

退出码必须遵循 Unix 约定：

| 代码  | 含义              | 使用场景                                |
| ----- | ----------------- | --------------------------------------- |
| 0     | 成功              | 操作正常完成                            |
| 1     | 通用错误          | 运行时失败                              |
| 2     | 使用错误          | 无效的 flag 或参数                      |
| 64-78 | BSD sysexits      | 特定错误类别                            |
| 126   | 无法执行          | 权限被拒绝                              |
| 127   | 找不到命令        | 缺少依赖                                |
| 128+N | 信号 N            | 被信号终止（例如 130 = SIGINT）        |

参见 [assets/examples/exit_codes.go](assets/examples/exit_codes.go) 获取将错误映射到退出码的模式。

## I/O 模式

参见 [assets/examples/output.go](assets/examples/output.go) 获取所有 I/O 模式：

- **stdout 与 stderr**：绝不要把诊断输出写到 stdout - stdout 用于程序输出（可管道传递），stderr 用于日志 / 错误 / 诊断
- **检测 pipe 与终端**：在 stdout 上检查 `os.ModeCharDevice`
- **机器可读输出**：支持 `--output` flag，提供 table/json/plain 格式
- **颜色**：使用 `fatih/color`，它会在输出不是终端时自动禁用颜色

## 信号处理

信号处理必须使用 `signal.NotifyContext` 通过 context 传播取消信号。参见 [assets/examples/signal.go](assets/examples/signal.go) 获取优雅关闭 HTTP server 的示例。

## Shell 补全

Cobra 会自动为 bash、zsh、fish 和 PowerShell 生成补全。参见 [assets/examples/completion.go](assets/examples/completion.go) 获取 completion 命令以及自定义 flag / 参数补全示例。

## 测试 CLI 命令

通过程序化执行命令并捕获输出来测试命令。参见 [assets/examples/cli_test.go](assets/examples/cli_test.go)。

在命令中使用 `cmd.OutOrStdout()` 和 `cmd.ErrOrStderr()`（而不是 `os.Stdout` / `os.Stderr`），这样输出就能在测试中被捕获。

## 常见错误

| 错误 | 修正 |
| --- | --- |
| 直接写入 `os.Stdout` | 测试无法捕获输出。使用 `cmd.OutOrStdout()`，测试可以将其重定向到缓冲区 |
| 在 `RunE` 内调用 `os.Exit()` | Cobra 的错误处理、defer 函数和清理代码都不会运行。返回错误，让 `main()` 决定 |
| 没有将 flags 绑定到 Viper | 无法通过 env / config 配置 flags。为每个可配置 flag 调用 `viper.BindPFlag` |
| 缺少 `viper.SetEnvPrefix` | `PORT` 会与其他工具冲突。使用前缀（`MYAPP_PORT`）为环境变量命名空间化 |
| 日志写到 stdout | Unix 管道会串联 stdout - 日志会污染下一个程序的数据流。日志应该写到 stderr |
| 每次错误都打印 usage | 每次错误都输出完整帮助信息太吵。设置 `SilenceUsage: true`，将完整 usage 留给 `--help` |
| 配置文件被强制要求存在 | 没有配置文件的用户会直接崩溃。忽略 `viper.ConfigFileNotFoundError` - 配置文件应当是可选的 |
| 没有使用 `PersistentPreRunE` | 配置初始化必须在任何子命令之前完成。使用 root 的 `PersistentPreRunE` |
| 版本字符串硬编码 | 版本会与 tag 脱节。在构建时通过 `ldflags` 从 git tag 注入 |
| 不支持 `--output` 格式 | 脚本无法解析人类可读输出。为机器消费添加 JSON / table / plain |

## 相关技能

参见 `samber/cc-skills-golang@golang-project-layout`、`samber/cc-skills-golang@golang-dependency-injection`、`samber/cc-skills-golang@golang-testing`、`samber/cc-skills-golang@golang-design-patterns` 等技能。
