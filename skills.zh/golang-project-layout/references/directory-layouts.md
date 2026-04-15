# 目录布局

## 通用布局（大多数项目）

```
project/
├── cmd/                    # 入口点——每个 main 包一个子目录
│   ├── server/            # 主应用 #1
│   │   └── main.go
│   ├── client/            # 主应用 #2
│   │   └── main.go
│   └── migrate/           # 主应用 #3
│       └── main.go
│   └── cli/               # 主应用 #4
│       └── main.go
│   └── worker/            # 主应用 #5
│       └── main.go
├── internal/              # 私有应用代码（`internal/` 必须用于非导出包）
│   ├── app/              # 应用初始化
│   ├── config/           # 配置加载
│   ├── handler/          # HTTP/请求处理器
│   ├── model/            # 数据模型/领域
│   └── service/          # 业务逻辑
├── pkg/                   # 公共库（可选——仅在对他人有用时使用）
│   └── logger/
│       └── logger.go
├── api/                   # API 定义（可选）
│   └── openapi.yaml
├── configs/               # 配置文件（可选）
│   └── config.yaml
├── scripts/               # 构建/部署脚本（可选）
├── go.mod
├── go.sum
├── Makefile               # 构建自动化
├── .gitignore             # Git 忽略模式
├── .golangci.yml          # Linter 配置
├── LICENSE                # 许可证文件
└── README.md
```

## 小型项目（单一二进制）

对于简单工具，保持精简：

```
my-tool/
├── cmd/
│   └── my-tool/
│       └── main.go        # 单一 main 包
├── internal/
│   └── core.go            # 应用逻辑
├── go.mod
├── Makefile               # 构建自动化（可选但推荐）
├── .gitignore             # Git 忽略模式
├── .golangci.yml          # Linter 配置（可选）
├── LICENSE                # 许可证文件（推荐）
└── README.md
```

## 库（可复用代码）

```
my-library/
├── example/               # 示例
├── logger/                # 公共包
│   ├── logger.go
│   └── logger_test.go
├── internal/
│   └── impl/              # 私有实现细节
│       └── core.go
├── go.mod
├── go.sum
├── Makefile               # 构建自动化
├── .gitignore             # Git 忽略模式
├── .golangci.yml          # Linter 配置
├── LICENSE                # 许可证文件
└── README.md
```

**库的关键要点：**

- 将公共 API 放在根级目录中（例如 `logger/`）
- 使用 `internal/` 存放私有实现
- 不要使用 `cmd/`（除非你有示例二进制）

## `cmd/` 目录规范

**关键**：所有 `main` 包必须放在 `cmd/` 中。`cmd/` 必须只包含 `main.go`，且逻辑尽可能精简——解析标志、组装依赖、调用 `Run()`。**切勿**在 `cmd/` 中放置业务逻辑——它应属于 `internal/` 或 `pkg/`。

### 单一应用

```
cmd/
└── myapp/
    └── main.go    // package main
```

### 多个应用

当你需要多个二进制文件时（例如服务器、CLI 工具、迁移工具）：

```
cmd/
├── server/
│   └── main.go        // 运行 API 服务器
├── client/
│   └── main.go        // CLI 客户端工具
├── worker/
│   └── main.go        // 后台工作进程
└── migrate/
    └── main.go        // 数据库迁移工具
```

每个 `main.go`：

- 声明 `package main`
- 拥有自己的 `func main()`
- 可以独立构建：`go build ./cmd/...`

**构建所有二进制文件：**

```bash
go build ./cmd/...        # 构建所有 main 包
go build ./cmd/server     # 构建特定二进制文件
```

## 常见错误

### 不要这样做

```
myproject/
├── src/              # Go 不使用 /src（这是 Java 模式）
├── main.go           # 不要把 main 放在根目录
├── utils/            # 通用包名
├── helpers/          # 通用包名
└── common/           # 通用包名
```

### 应该这样做

```
myproject/
├── cmd/
│   └── myapp/
│       └── main.go   # main 放在 cmd/
├── internal/
│   ├── util/         # 具体的工具名称
│   └── format/       # 或使用领域相关名称
└── pkg/              # 仅在对外部有用时
```
