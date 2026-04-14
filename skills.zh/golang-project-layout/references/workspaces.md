<!-- markdownlint-disable ol-prefix -->

# 多包仓库的 Go 工作区

## 何时使用工作区

在以下情况使用 Go 工作区（`go.work`）：

- 开发多个相互导入的相关模块
- 构建具有独立 Go 模块的 monorepo
- 跨模块边界测试本地更改
- 避免在每个模块中使用 `replace` 指令

**不要在以下情况使用工作区：**

- 单模块项目
- 仅使用外部依赖的项目
- 简单应用

## 工作区结构

多模块 monorepo 示例：

```
my-monorepo/
├── go.work                    # 工作区文件（见下文）
├── pkg/
│   ├── auth/                 # 模块 1: github.com/user/my-monorepo/pkg/auth
│   │   ├── go.mod
│   │   ├── cmd/
│   │   │   └── auth-server/
│   │   │       └── main.go
│   │   └── internal/
│   │       └── handler/
│   │           └── auth.go
│   └── user/                 # 模块 2: github.com/user/my-monorepo/pkg/user
│       ├── go.mod
│       ├── cmd/
│       │   └── user-server/
│       │       └── main.go
│       └── internal/
│           └── handler/
│               └── user.go
├── cmd/
│   └── api/                 # 模块 3: github.com/user/my-monorepo/cmd/api
│       ├── go.mod
│       └── main.go
└── tools/
    └── cli/                  # 模块 4: github.com/user/my-monorepo/tools/cli
        ├── go.mod
        └── cmd/
            └── mycli/
                └── main.go
```

## 创建工作区

1. **初始化工作区：**

```bash
go work init
```

这将创建 `go.work`：

```go
go 1.21

use (
    ./services/auth
    ./services/user
    ./shared/libs
    ./tools/cli
)
```

2. **将模块添加到工作区：**

```bash
go work use ./services/auth
go work use ./services/user
go work use ./shared/libs
```

3. **无需 replace 指令即可使用模块：**

在 `services/user/go.mod` 中：

```go
module github.com/user/my-monorepo/services/user

go 1.21

require github.com/user/my-monorepo/shared/libs v0.0.0
```

工作区自动将 `shared/libs` 解析到本地目录。

## 工作区命令

```bash
go work init              # 初始化新工作区
go work use ./path/to/mod # 将模块添加到工作区
go work use -rm ./path    # 从工作区移除模块
go work sync              # 将工作区与模块更改同步
```
