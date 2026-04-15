# 诊断工具

## 运行时诊断（GODEBUG）

### GC 追踪

```bash
GODEBUG=gctrace=1 ./app
```

**输出：**

```
gc 123 @45.67s 4%: 0.8+10+0.3 ms clock, 6+5/10/0 ms cpu, 512->300->150 MB
```

| 字段 | 含义 |
| --- | --- |
| 4% | GC CPU 开销（如果 >10%，分配过度） |
| 512->300->150 MB | 标记前堆 → 标记后堆 → 清扫后堆 |
| 大暂停 | 分配风暴 |

### 调度器追踪

```bash
GODEBUG=schedtrace=1000,scheddetail=1 ./app
```

| 信号 | 含义 |
| --- | --- |
| runqueue 高 | CPU 饱和，goroutine 等待 |
| idleprocs=0 | 完全繁忙，已达容量 |
| spinningthreads | 锁竞争 |
| threads > gomaxprocs | 阻塞系统调用 |

### GOTRACEBACK

在 panic 时获取完整堆栈跟踪：

```bash
GOTRACEBACK=all ./app
```

| 级别 | 显示内容 |
| --- | --- |
| `none` | 无堆栈跟踪 |
| `single` | 仅当前 goroutine（默认） |
| `all` | 所有 goroutine（对死锁有用） |
| `system` | 所有 goroutine + 运行时帧 |

---

## Delve 调试器

### 安装

```bash
go install github.com/go-delve/delve/cmd/dlv@latest
```

### 基本用法

```bash
dlv debug ./cmd/myapp          # 调试程序
dlv test ./mypackage           # 调试测试
dlv attach 12345               # 附加到运行中的进程
dlv exec ./myapp -- --flag=v   # 执行二进制文件并传参
```

### 常用命令

```
break main.main      # 设置断点
break file.go:42     # 在指定行断点
continue             # 继续执行
next                 # 单步跳过（n）
step                 # 单步进入（s）
stepout              # 单步退出
print variable       # 打印变量
locals               # 打印所有局部变量
args                 # 打印函数参数
goroutines           # 列出所有 goroutine
goroutine 5          # 切换到 goroutine 5
stack                # 显示堆栈跟踪
```

### IDE 集成

**VS Code：**

```json
// .vscode/launch.json
{
  "version": "0.2.0",
  "configurations": [
    {
      "name": "Launch Package",
      "type": "go",
      "request": "launch",
      "mode": "auto",
      "program": "${workspaceFolder}",
      "env": { "GOTRACEBACK": "all" }
    }
  ]
}
```

**GoLand：** Run -> Edit Configurations -> Go Build。点击行号旁设置断点。使用 Debugger 选项卡。

---

## 高级分析

→ 参见 `samber/cc-skills-golang@golang-benchmark` skill（compiler-analysis.md）了解逃逸分析解读、汇编检查和编译器诊断（SSA 转储、内联决策）的详细指南。另参见 trace.md 了解执行追踪器分析。
