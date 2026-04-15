# Go 工作区（go.work）

## go.work 与 go.mod

| 场景                                           | 方案      |
| ---------------------------------------------- | --------- |
| 单模块项目                                     | `go.mod`  |
| 开发多个彼此关联的本地模块                    | `go.work` |
| 包含多个 Go 模块的 monorepo                   | `go.work` |
| 跨模块边界测试本地改动                         | `go.work` |
| 会被他人使用的已发布库                         | `go.mod`  |

## Workspace 命令

```bash
go work init                    # 初始化 workspace
go work use ./services/auth     # 将模块加入 workspace
go work use -rm ./old-module    # 从 workspace 移除模块
go work sync                    # 将 workspace 与模块变更同步
```

## 关键点

- Workspace 会让本地开发不再需要 `replace` 指令 - workspace 会自动解析本地模块
- **不要**把 `go.work.sum` 提交到版本控制中（把它加入 `.gitignore`）
- `go.work` 只用于开发 - 它不会影响你已发布模块的消费者如何解析依赖
- 关于 workspace 目录结构示例，参见 `samber/cc-skills-golang@golang-project-layout` skill
