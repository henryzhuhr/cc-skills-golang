# 多包仓库的 Go 工作空间

## 何时使用工作空间

在以下场景使用 Go 工作空间（`go.work`）：

- 开发多个相互导入的模块
- 构建包含多个独立 Go 模块的 monorepo
- 在模块边界测试本地修改
- 避免在每个模块中添加 `replace` 指令

**不要使用工作空间的情况：**

- 单模块项目
- 仅使用外部依赖的项目
- 简单应用

## 工作空间结构

多模块 monorepo 示例：

```
my-monorepo/
├── go.work                    # 工作空间文件（见下方）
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

## 创建工作空间

1. **初始化工作空间：**

```bash
go work init
```

这会创建 `go.work`：

```go
go 1.21

use (
    ./services/auth
    ./services/user
    ./shared/libs
    ./tools/cli
)
```

2. **将模块添加到工作空间：**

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

工作空间会自动将 `shared/libs` 解析到本地目录。

## 工作空间命令

```bash
go work init              # 初始化新工作空间
go work use ./path/to/mod # 将模块添加到工作空间
go work use -rm ./path    # 从工作空间中移除模块
go work sync              # 同步工作空间与模块的变更
```
