# pprof 参考手册

`go tool pprof` 是理解 Go 程序中 CPU 时间、内存和争用去向的主要工具。本文件涵盖**如何使用** CLI 和**解读**输出。关于在运行中的服务上启用 pprof 端点（net/http/pprof 导入、认证、安全），→ 参阅 `samber/cc-skills-golang@golang-troubleshooting` 技能。

## 剖析类型

每种剖析类型回答不同的性能问题。选择错误的剖析类型会浪费调查时间——在捕获之前将症状与剖析匹配。

| 剖析类型 | 标志 / 端点 | 何时使用 | 为什么选这个而不是另一个 |
| --- | --- | --- | --- |
| **CPU** | `-cpuprofile` 或 `/debug/pprof/profile?seconds=30` | 高 CPU 使用率，函数缓慢 | 以 100Hz 采样哪些函数在 CPU 上；错过非 CPU 时间（I/O、sleep） |
| **Heap (alloc_objects)** | `-memprofile` 然后 `pprof -alloc_objects` | GC 压力，过多分配 | 统计分配事件次数，不管大小——1 字节分配和 1MB 分配计数相同；揭示 GC 磨损来源 |
| **Heap (alloc_space)** | `pprof -alloc_space` | 按体积查找最大分配位置 | 测量分配的总字节数；需要减少峰值内存而不仅仅是 GC 频率时使用 |
| **Heap (inuse_space)** | `pprof -inuse_space` | 内存随时间增长，疑似泄漏 | 显示当前存活的堆对象；比较两个快照以隔离泄漏来源 |
| **Heap (inuse_objects)** | `pprof -inuse_objects` | 对象数量增长，疑似小对象泄漏 | 统计存活对象数量，不管大小；当泄漏是许多小对象且在 inuse_space 中不可见时有用 |
| **Goroutine** | `/debug/pprof/goroutine` | 阻塞 I/O，goroutine 泄漏，池耗尽 | 快照所有 goroutine 栈；查找堆积在同一调用点的 goroutine |
| **Mutex** | `/debug/pprof/mutex` | goroutine 之间的锁争用 | 测量 goroutine 等待获取互斥锁的累计时间。必须先启用：`runtime.SetMutexProfileFraction(5)` |
| **Block** | `/debug/pprof/block` | goroutine 阻塞在 channel、互斥锁、定时器、select 上 | 测量 goroutine 在同步原语上阻塞的累计时间。必须先启用：`runtime.SetBlockProfileRate(1)` |
| **Threadcreate** | `/debug/pprof/threadcreate` | 过多的 OS 线程创建 | 显示创建新 OS 线程的栈跟踪；通常来自 cgo 调用或固定线程的阻塞系统调用 |

### 在 alloc_objects 和 alloc_space 之间选择

- **alloc_objects**——"我在哪里分配最频繁？"——用于减少 GC 频率（GC 关心对象数量，而不是大小）
- **alloc_space**——"我在哪里分配最多字节？"——用于减少峰值内存使用和 RSS
- 实践中，从 `alloc_objects` 开始，因为 GC 磨损是 Go 中最常见的分配相关瓶颈。

### 在 inuse_space 和 alloc_space 之间选择

- **alloc_space** 自程序启动以来累积——包括已被 GC 释放的对象
- **inuse_space** 是时间点快照——仅当前存活的对象
- 使用 `alloc_space` 查找优化分配热点。使用 `inuse_space` 调试内存泄漏。

### 启用 mutex 和 block 剖析

这些剖析默认禁用，因为它们增加开销。在捕获之前启用它们：

```go
import "runtime"

// Mutex 剖析：记录的互斥争用事件比例。
// 5 表示每 5 个事件记录 1 个。越高 = 开销越低但细节越少。
runtime.SetMutexProfileFraction(5)

// Block 剖析：纳秒阈值。
// 1 = 记录所有阻塞事件。更高的值过滤短暂阻塞。
// 调试使用 1，生产使用更高的值（如 1000000 = 1ms）。
runtime.SetBlockProfileRate(1)
```

调查后禁用以消除开销：

```go
runtime.SetMutexProfileFraction(0)
runtime.SetBlockProfileRate(0)
```

## 生成剖析

### 从基准测试（不需要 HTTP 服务器）

```bash
# CPU 剖析——测量基准测试执行期间计算时间的去向
go test -bench=BenchmarkParse -cpuprofile=cpu.prof ./pkg/parser

# 内存剖析——捕获基准测试期间的分配模式
go test -bench=BenchmarkParse -memprofile=mem.prof ./pkg/parser

# 同时捕获两者——但请注意 CPU 剖析增加约 5% 开销，可能扭曲内存结果
go test -bench=BenchmarkParse -cpuprofile=cpu.prof -memprofile=mem.prof ./pkg/parser
```

### 从运行中的服务

需要 `import _ "net/http/pprof"`（安全设置参见 `samber/cc-skills-golang@golang-troubleshooting` 技能）：

```bash
# CPU 剖析——捕获 30 秒 CPU 样本
go tool pprof http://localhost:6060/debug/pprof/profile?seconds=30

# Heap 剖析——快照当前堆状态
go tool pprof -alloc_objects http://localhost:6060/debug/pprof/heap

# Goroutine 剖析——快照所有 goroutine 栈
go tool pprof http://localhost:6060/debug/pprof/goroutine

# Mutex 剖析——自上次重置以来的争用数据
go tool pprof http://localhost:6060/debug/pprof/mutex

# Block 剖析——自上次重置以来的阻塞数据
go tool pprof http://localhost:6060/debug/pprof/block
```

### 从代码（编程方式）

```go
import "runtime/pprof"

// CPU 剖析
f, _ := os.Create("cpu.prof")
pprof.StartCPUProfile(f)
defer pprof.StopCPUProfile()

// 特定时间点的堆快照
f, _ := os.Create("heap.prof")
pprof.WriteHeapProfile(f)
f.Close()

// 命名剖析（goroutine、threadcreate 等）
pprof.Lookup("goroutine").WriteTo(f, 0)
```

## 交互式 CLI 命令

以交互模式打开剖析：

```bash
go tool pprof cpu.prof
# 或从 URL：
go tool pprof http://localhost:6060/debug/pprof/profile?seconds=30
```

### `top`——自身时间排名（从这里开始）

要运行的第一个命令。显示按函数自身花费时间（或分配）排名的函数：

```
(pprof) top
Showing nodes accounting for 4.2s, 84% of 5s total
      flat  flat%   sum%        cum   cum%
     1.50s 30.00% 30.00%      2.80s 56.00%  encoding/json.Marshal
     0.80s 16.00% 46.00%      0.80s 16.00%  runtime.mallocgc
     0.60s 12.00% 58.00%      0.60s 12.00%  runtime.memmove
     0.50s 10.00% 68.00%      0.50s 10.00%  runtime.scanobject
     0.40s  8.00% 76.00%      1.90s 38.00%  myapp/pkg/parser.Parse
     0.30s  6.00% 82.00%      0.30s  6.00%  syscall.syscall
     0.10s  2.00% 84.00%      0.10s  2.00%  runtime.futex
```

| 列 | 含义 | 如何解读 |
| --- | --- | --- |
| **flat** | 在函数自身花费的时间，不包括被调用者 | 高 flat = 函数自身的代码开销大 |
| **flat%** | flat 占总样本时间的百分比 | 快速查看相对成本的方式 |
| **sum%** | 向下列表时 flat% 的累计总和 | "前 3 个函数占总时间的 58%" |
| **cum** | 函数 + 其调用的所有函数的时间（累计） | 高 cum 低 flat = 函数将工作委托给昂贵的被调用者 |
| **cum%** | cum 占总时间的百分比 | 与 flat% 比较——差距大意味着成本在被调用者中 |

**限制输出：**

```
(pprof) top 5              # 仅显示前 5 个函数
(pprof) top -cum 10        # 按累计时间前 10
(pprof) top -flat 20       # 按自身时间前 20（默认排序）
```

### `top -cum`——累计时间排名

当 `top` 显示运行时函数（`runtime.mallocgc`、`runtime.memmove`、`runtime.scanobject`）占主导地位时至关重要。这些是症状，不是原因。`top -cum` 揭示哪些**应用程序**函数触发它们：

```
(pprof) top -cum
      flat  flat%   sum%        cum   cum%
     0.40s  8.00%  8.00%      3.80s 76.00%  myapp/pkg/handler.HandleRequest
     0.10s  2.00% 10.00%      2.80s 56.00%  myapp/pkg/handler.serializeResponse
     1.50s 30.00% 40.00%      2.80s 56.00%  encoding/json.Marshal
```

现在你可以看到 `HandleRequest` → `serializeResponse` → `json.Marshal` 是热路径。优化目标是 `serializeResponse`，而不是 `runtime.mallocgc`。

### `list funcName`——带注释的源码

显示函数的源代码，带有逐行成本注释。这是精确定位导致瓶颈的**确切行**的方式：

```
(pprof) list serializeResponse
Total: 5s
ROUTINE ======================== myapp/pkg/handler.serializeResponse
     0.10s      2.80s (flat, cum) 56.00% of Total
         .          .     38:func serializeResponse(w http.ResponseWriter, data any) {
         .      0.20s     39:    w.Header().Set("Content-Type", "application/json")
     0.10s      2.60s     40:    buf, err := json.Marshal(data)
         .          .     41:    if err != nil {
         .          .     42:        http.Error(w, err.Error(), 500)
         .          .     43:        return
         .          .     44:    }
         .      0.20s     45:    w.Write(buf)
         .          .     46:}
```

- 左列 = **flat** 时间（该行自身完成的工作）
- 右列 = **累计** 时间（该行 + 其调用的一切）
- 第 40 行占 2.60s 累计时间，因为 `json.Marshal` 很昂贵

**使用 `list` 配合正则表达式**查找所有匹配的函数：

```
(pprof) list Parse.*       # 所有以 Parse 开头的函数
(pprof) list \.Handle      # 所有跨包的 Handle 方法
```

### `peek funcName`——调用者和被调用者

显示谁调用一个函数以及它调用什么——调用图中的一跳邻居。当一个函数看起来很热但你不确定问题是在上游（调用太多）还是下游（被调用者昂贵）时，用于追踪责任链：

```
(pprof) peek json.Marshal
Showing nodes accounting for 5s, 100% of 5s total
----------------------------------------------+-------------
                                               |      flat  flat%   sum%        cum   cum%
 myapp/pkg/handler.serializeResponse 2.60s     |
 myapp/pkg/api.buildResponse         0.20s     |     1.50s 30.00% 30.00%      2.80s 56.00%  encoding/json.Marshal
----------------------------------------------+-------------
                                               |
 reflect.Value.MapRange              0.40s     |
 encoding/json.(*encodeState).marshal 0.30s    |
 runtime.mallocgc                     0.80s    |
```

上部 = 调用者（谁调用 json.Marshal）。下部 = 被调用者（json.Marshal 内部调用什么）。

### `tree`——分层调用树

显示完整的调用树，每个层级都有累计成本。当你需要比 `peek` 提供的更多上下文时有用：

```
(pprof) tree
     0.40s  8.00%  8.00%      3.80s 76.00%  myapp/pkg/handler.HandleRequest
              0.10s  myapp/pkg/handler.serializeResponse
                     1.50s  encoding/json.Marshal
                            0.80s  runtime.mallocgc
              0.20s  myapp/pkg/handler.validateInput
              0.10s  myapp/pkg/handler.fetchData
```

### `traces`——原始栈跟踪

转储所有原始样本栈跟踪。每个栈跟踪显示程序在被采样时正在做什么：

```
(pprof) traces
-----------+-------------------------------------------------------
     bytes:  1.5MB
     1.50s   encoding/json.Marshal
             myapp/pkg/handler.serializeResponse
             myapp/pkg/handler.HandleRequest
             net/http.(*ServeMux).ServeHTTP
-----------+-------------------------------------------------------
```

用于发现意外的调用路径（例如，你不期望的函数从热路径中被调用）。

### `web` / `svg`——图形化调用图

`web` 在浏览器中打开调用图。`svg` 保存到文件。两者都需要安装 graphviz（`brew install graphviz` 或 `apt install graphviz`）。

视觉编码：

- **更粗的边** = 更多时间流经该调用
- **更大的节点** = 在该函数中花费更多时间
- **红色/暗节点** = 热点（高 flat 时间）
- **边标签** = 流经该调用路径的时间

当文本命令无法揭示完整画面时使用——视觉布局通常揭示在文本中难以看到的调用模式。

### `disasm funcName`——汇编级别

显示生成的汇编，带有每条指令的成本。用于微优化：验证 SIMD 指令、边界检查消除或指令级别的内联：

```
(pprof) disasm Parse
Total: 5s
ROUTINE ======================== myapp/pkg/parser.Parse
     0.40s      1.90s (flat, cum) 38.00% of Total
     0.10s      0.10s    4a3b20: MOVQ 0x8(SP), AX          ;parser.go:15
     0.20s      0.20s    4a3b28: CMPQ AX, $0x100           ;parser.go:16
         .      0.10s    4a3b2f: JGE 0x4a3b80              ;parser.go:16
     0.10s      1.50s    4a3b35: CALL runtime.makeslice(SB) ;parser.go:17
```

### `weblist funcName`——浏览器中带注释的源码

类似于 `list`，但在浏览器中打开带颜色编码成本高亮的带注释源码。每行从白色（无成本）到红色（热）进行着色。比文本版本更直观：

```
(pprof) weblist serializeResponse
```

需要浏览器。如果没有可用浏览器，回退到 `list`。

### `tags`——剖析标签细分

显示剖析中存在的标签值。Go 运行时剖析携带如 `thread_id` 等标签；自定义剖析可以通过 `pprof.Do()` 添加任意标签：

```go
labels := pprof.Labels("request_type", "api", "endpoint", "/users")
pprof.Do(ctx, labels, func(ctx context.Context) {
    handleRequest(ctx)
})
```

```
(pprof) tags
request_type: api (85%), batch (15%)
endpoint: /users (40%), /orders (35%), /products (25%)
```

### `tagroot` 和 `tagleaf`——按标签分组

按标签值分组剖析数据，创建以标签名称为根的虚拟调用树：

```
(pprof) tagroot request_type    # 首先按 request_type 分组所有内容
(pprof) top                     # 现在显示按 request_type 细分
(pprof) tagleaf endpoint        # 添加 endpoint 作为叶分组
```

用于多租户剖析或按请求类型细分，无需代码更改。

### `granularity`——控制分组级别

更改样本的聚合方式：

```
(pprof) granularity=functions    # 默认——按函数名分组
(pprof) granularity=filefunctions # 按 file:function 分组
(pprof) granularity=files        # 仅按文件分组
(pprof) granularity=lines        # 按确切源码行分组
(pprof) granularity=addresses    # 按指令地址分组（最细粒度）
```

`lines` 特别有用，当单个函数有多个热点时——它揭示哪些具体行开销大，无需使用 `list`。

### `sort`——更改排序顺序

```
(pprof) sort=flat     # 按 flat 时间排序（top 的默认值）
(pprof) sort=cum      # 按累计时间排序（与 top -cum 相同）
```

### `source`——显示匹配正则表达式的源码

类似于 `list`，但搜索所有匹配模式的函数并显示其带注释的源码：

```
(pprof) source handler   # 显示所有匹配 "handler" 的函数的带注释源码
```

### `focus`、`ignore`、`hide`、`show`——过滤

将分析缩小到特定函数或排除噪音。这些是有状态的——它们跨命令持续存在，直到被显式清除：

```
(pprof) focus=myapp            # 仅显示通过 "myapp" 的调用路径
(pprof) ignore=runtime         # 从显示中移除运行时函数
(pprof) hide=testing           # 从图中隐藏测试框架噪音
(pprof) show=handler           # 仅显示匹配 "handler" 的函数
(pprof) tagfocus=endpoint=/users  # 仅显示带有此标签值的样本
(pprof) tagignore=request_type=batch  # 排除带有此标签值的样本
```

**`focus`、`show`、`hide` 和 `ignore` 之间的区别：**

- `focus`——仅保留包含匹配函数的路径；其他所有内容都被丢弃
- `ignore`——从图中完全移除匹配函数；它们的成本归因于调用者
- `show`——类似于 `focus`，但仅影响显示，不改变成本核算
- `hide`——类似于 `ignore`，但仅从显示中隐藏，不改变成本核算

**清除所有过滤器：**

```
(pprof) reset
```

### `normalize`——相对于基线剖析归一化

当使用 `-base` 比较两个剖析时，值默认为增量。`normalize` 缩放基线剖析以匹配主剖析的总量，使即使运行持续时间不同也能比较比率：

```
(pprof) normalize
```

### `sample_index`——在多指标剖析中切换指标

堆剖析包含多个指标（alloc_objects、alloc_space、inuse_objects、inuse_space）。在它们之间切换而无需重新加载：

```
(pprof) sample_index=alloc_objects
(pprof) top                       # 现在显示分配计数
(pprof) sample_index=inuse_space
(pprof) top                       # 现在显示存活内存
```

### `unit`——更改显示单位

```
(pprof) unit=ms         # 以毫秒显示时间
(pprof) unit=seconds    # 以秒显示
(pprof) unit=MB         # 以兆字节显示内存
(pprof) unit=auto       # 自动（默认）
```

### `callgrind`——导出为 KCachegrind 格式

以 callgrind 格式导出剖析，可在 KCachegrind 或 QCachegrind 中打开以进行高级可视化：

```
(pprof) callgrind
Generating report in callgrind format
```

### `proto`——保存处理后的剖析

以 protobuf 格式保存当前剖析（应用过滤后），用于共享或稍后分析：

```
(pprof) proto > filtered.pb.gz
```

### `help`——列出所有命令

```
(pprof) help             # 完整命令列表及描述
(pprof) help top         # 特定命令的详细帮助
```

### `show_from=regex`——修剪匹配上方的调用者

隐藏第一个匹配函数之上的所有帧。当你只对特定子系统感兴趣并想去除其上的框架/路由噪音时有用：

```
(pprof) show_from=handler.Handle   # 从 Handle 开始图，隐藏其上的所有调用者
```

### `noinlines`——展平内联函数

将内联函数归因于其第一个非内联调用者。当内联函数在图中创建令人困惑的调用链时有用：

```
(pprof) noinlines
```

### 完整命令参考

以下每个命令既可以作为独立 shell 命令工作，也可以在交互式 `(pprof)` 提示中使用。交互形式省略 `go tool pprof` 和剖析路径——例如，`go tool pprof -top cpu.prof` 在提示中变为仅 `top`。

**报告命令：**

```bash
# 按自身（flat）成本排名函数——要运行的第一个命令
go tool pprof -top cpu.prof

# 按累计成本（自身 + 被调用者）排名前 20 个函数
go tool pprof -cum -top -nodecount=20 cpu.prof

# 特定函数的带注释源码——精确定位开销大的行
go tool pprof -list=json.Marshal cpu.prof

# 函数的调用者和被调用者——追踪责任链
go tool pprof -peek=serializeResponse cpu.prof

# 每个层级都有成本的层次调用树
go tool pprof -tree cpu.prof

# 原始样本栈跟踪——发现意外的调用路径
go tool pprof -traces cpu.prof

# 每条指令的汇编成本——验证 SIMD、边界检查、内联
go tool pprof -disasm=Parse cpu.prof

# 所有匹配正则表达式的函数的带注释源码
go tool pprof -source='handler\..*' cpu.prof

# 文本输出（平面表，-top 的替代）
go tool pprof -text cpu.prof
```

**图形/导出命令：**

```bash
# SVG 调用图（可在任何浏览器中查看，不需要 graphviz 服务器）
go tool pprof -svg cpu.prof > cpu.svg

# 仅匹配正则表达式的子图的 SVG
go tool pprof -svg -focus=handler cpu.prof > handler.svg

# PDF 调用图
go tool pprof -pdf cpu.prof > cpu.pdf

# PNG 调用图
go tool pprof -png cpu.prof > cpu.png

# GIF 调用图
go tool pprof -gif cpu.prof > cpu.gif

# DOT 格式（用于自定义 graphviz 处理：dot -Tsvg cpu.dot > cpu.svg）
go tool pprof -dot cpu.prof > cpu.dot

# Callgrind 格式（使用 KCachegrind / QCachegrind 打开）
go tool pprof -callgrind cpu.prof > cpu.callgrind

# 以 protobuf 格式保存当前剖析（应用过滤器后）
go tool pprof -proto -focus=handler cpu.prof > handler-only.pb.gz

# 浏览器中带注释的源码，每行颜色编码成本
go tool pprof -weblist=serializeResponse cpu.prof
```

**过滤标志**——将分析缩小到相关函数：

```bash
# Focus：仅保留通过匹配函数的调用路径
go tool pprof -focus=myapp/pkg/handler -top cpu.prof

# Ignore：移除匹配函数——它们的成本归因于调用者
go tool pprof -ignore=runtime -top cpu.prof

# Show：仅显示匹配的函数（仅显示，不改变成本核算）
go tool pprof -show=handler -top cpu.prof

# Hide：从显示中隐藏匹配的函数（不改变成本核算）
go tool pprof -hide=testing -svg cpu.prof > clean.svg

# Show_from：修剪第一个匹配之上的所有帧——隐藏框架/路由调用者
go tool pprof -show_from=handler.Handle -top cpu.prof

# Noinlines：将内联函数归因于其第一个非内联调用者
go tool pprof -noinlines -top cpu.prof

# 组合多个过滤器
go tool pprof -cum -top -nodecount=10 -focus=handler -ignore=runtime cpu.prof
```

**基于标签的过滤**——用于带有标签的剖析（通过 `pprof.Do()`）：

```bash
# 显示所有标签键及其值分布
go tool pprof -tags cpu.prof

# 仅保留标记有特定 key=value 的样本
go tool pprof -tagfocus=endpoint=/users -top cpu.prof

# 排除带有特定标签的样本
go tool pprof -tagignore=request_type=batch -top cpu.prof

# 按标签分组——在根处插入伪帧，按标签值细分
go tool pprof -tagroot=request_type -top cpu.prof

# 按标签作为叶分组——将每个函数按标签值细分
go tool pprof -tagleaf=endpoint -top cpu.prof

# 在图形输出中显示/隐藏标签作为注释
go tool pprof -tagshow=endpoint -svg cpu.prof > tagged.svg
go tool pprof -taghide=thread_id -svg cpu.prof > clean.svg
```

**粒度和显示控制：**

```bash
# 按源码行而不是函数分组——揭示多热点函数中的热点行
go tool pprof -granularity=lines -top cpu.prof

# 按 file:function 分组
go tool pprof -granularity=filefunctions -top cpu.prof

# 仅按文件分组
go tool pprof -granularity=files -top cpu.prof

# 按指令地址分组（最细粒度）
go tool pprof -granularity=addresses -top cpu.prof

# 更改显示单位
go tool pprof -unit=ms -top cpu.prof

# 边/节点分数截断——从图中隐藏小贡献
go tool pprof -edgefraction=0.01 -nodefraction=0.005 -svg cpu.prof > clean.svg

# 禁用修剪——显示完整图，包括微小节点
go tool pprof -trim=false -svg cpu.prof > full.svg
```

**堆剖析命令：**

```bash
# 按对象计数的顶级分配位置——诊断 GC 磨损
go tool pprof -top -alloc_objects mem.prof

# 按字节的顶级分配位置——诊断峰值内存
go tool pprof -top -alloc_space mem.prof

# 当前存活对象——诊断内存泄漏
go tool pprof -top -inuse_space mem.prof

# 当前存活对象计数——诊断许多小对象的泄漏
go tool pprof -top -inuse_objects mem.prof

# 按对象计数显示分配位置的带注释源码
go tool pprof -alloc_objects -list=Parse mem.prof

# 按分配对象着色的 SVG 调用图
go tool pprof -alloc_objects -svg mem.prof > allocs.svg

# 比较两个堆快照——仅显示增长（内存泄漏检测）
go tool pprof -top -base heap-baseline.prof heap-after.prof

# 带归一化的差异——当捕获持续时间不同时使比率可比
go tool pprof -normalize -top -base heap-baseline.prof heap-after.prof

# 差异为 SVG——可视化什么增长了
go tool pprof -base heap-baseline.prof -svg heap-after.prof > leak.svg

# 带特定函数的带注释源码的差异
go tool pprof -base heap-baseline.prof -list=handleRequest heap-after.prof
```

**从运行中的服务获取剖析：**

```bash
# CPU 剖析——获取 30 秒样本并打开交互模式
go tool pprof http://localhost:6060/debug/pprof/profile?seconds=30

# CPU 剖析——获取并立即生成 SVG（不进入交互模式）
go tool pprof -svg http://localhost:6060/debug/pprof/profile?seconds=10 > cpu.svg

# CPU 剖析——带超时获取
go tool pprof -seconds=30 -timeout=60 http://localhost:6060/debug/pprof/profile

# Heap 剖析——获取并显示顶级分配位置
go tool pprof -top -alloc_objects http://localhost:6060/debug/pprof/heap

# Goroutine 剖析——获取并显示顶级 goroutine 栈
go tool pprof -top http://localhost:6060/debug/pprof/goroutine

# Mutex 剖析——获取争用数据
go tool pprof -top http://localhost:6060/debug/pprof/mutex

# Block 剖析——获取阻塞数据
go tool pprof -top http://localhost:6060/debug/pprof/block

# 获取并保存到文件，不进行分析（使用 curl）
curl -o heap.prof http://localhost:6060/debug/pprof/heap

# 人类可读的 goroutine 转储（不需要 go tool pprof）
curl http://localhost:6060/debug/pprof/goroutine?debug=1

# 带完整栈跟踪、创建位置和标签的 goroutine 转储
curl http://localhost:6060/debug/pprof/goroutine?debug=2

# 人类可读的堆统计
curl http://localhost:6060/debug/pprof/heap?debug=1

# 通过 TLS 获取，带客户端证书
go tool pprof -tls_cert=client.crt -tls_key=client.key -tls_ca=ca.crt https://myservice:6060/debug/pprof/profile?seconds=30

# 通过 TLS 获取，跳过服务器证书验证
go tool pprof https+insecure://myservice:6060/debug/pprof/profile?seconds=30
```

**比较命令（差异两个剖析）：**

```bash
# 差异：从源中减去基线——所有值变为增量
go tool pprof -base cpu-before.prof cpu-after.prof

# 差异基线：百分比相对于基线剖析显示
go tool pprof -diff_base=cpu-before.prof cpu-after.prof

# 带归一化的差异——缩放基线以匹配源总量
go tool pprof -normalize -base heap-before.prof heap-after.prof

# 差异为 top 报告
go tool pprof -top -base cpu-before.prof cpu-after.prof

# 差异为 SVG 图
go tool pprof -svg -base cpu-before.prof cpu-after.prof > diff.svg
```

**Web UI：**

```bash
# 打开交互式 Web UI，包含火焰图、图、源码和反汇编视图
go tool pprof -http=:8080 cpu.prof

# 在不同端口打开
go tool pprof -http=:9090 mem.prof

# 打开并预选特定样本类型
go tool pprof -http=:8080 -alloc_objects mem.prof

# 打开并预应用过滤器
go tool pprof -http=:8080 -focus=handler cpu.prof

# 在 Web UI 中打开差异视图
go tool pprof -http=:8080 -base heap-baseline.prof heap-after.prof

# 不自动启动浏览器（仅启动服务器）
go tool pprof -http=:8080 -no_browser cpu.prof
```

**符号化标志：**

```bash
# 禁用符号化（显示原始地址）
go tool pprof -symbolize=none cpu.prof

# 仅使用本地二进制文件进行符号化（不联系远程）
go tool pprof -symbolize=local cpu.prof

# 联系运行中的服务获取符号信息
go tool pprof -symbolize=remote http://localhost:6060/debug/pprof/profile?seconds=10

# 显示混淆的 C++ 名称（与 cgo 剖析相关）
go tool pprof -symbolize=demangle=none cpu.prof

# 完全反混淆，不简化
go tool pprof -symbolize=demangle=full cpu.prof
```

**环境变量：**

| 变量 | 用途 |
| --- | --- |
| `PPROF_BINARY_PATH` | 用于符号化的本地二进制文件搜索路径（默认：`$HOME/pprof/binaries`）。在剖析远程服务器且二进制文件不在默认路径时设置。 |
| `PPROF_TOOLS` | 包含 binutils 工具（`addr2line`、`nm`、`objdump`）的目录。当这些工具不在 `$PATH` 中时设置。 |

## 图形化 / Web UI

当 CLI 输出不够且你需要交互式探索时：

```bash
# 在浏览器中打开交互式 UI
go tool pprof -http=:8080 cpu.prof

# 如果 8080 被占用，指定不同端口
go tool pprof -http=:9090 mem.prof

# 打开并预选特定样本类型
go tool pprof -http=:8080 -alloc_objects mem.prof

# 打开并预应用过滤器
go tool pprof -http=:8080 -focus=handler cpu.prof

# 比较两个剖析——使用 -base 打开
go tool pprof -http=:8080 -base heap-baseline.prof heap-after.prof
```

Web UI 提供：

- **火焰图**（最直观）——水平宽度与成本成比例；点击缩放到子树；可用反向火焰图（冰柱图）
- **图**——带边权重的有向调用图；节点和边按成本大小/着色；交互式缩放和点击聚焦
- **Top**——与 `top` 命令相同，但可排序列，可点击导航到源码
- **源码**——带逐行成本的带注释源码；可浏览所有函数
- **反汇编**——与 `disasm` 相同，但可浏览所有函数
- **Peek**——交互式 peek 视图，可展开调用者/被调用者

默认使用 CLI 命令进行快速诊断——在探索不熟悉的调用图、视觉比较剖析或向他人展示结果时使用 Web UI。

## 比较剖析

### 使用 `-base` 检测内存泄漏

比较两个堆快照以隔离两者之间增长的内容：

```bash
# 步骤 1：获取基线快照
curl http://localhost:6060/debug/pprof/heap > heap-baseline.prof

# 步骤 2：等待疑似泄漏累积（几分钟到几小时）

# 步骤 3：获取第二个快照
curl http://localhost:6060/debug/pprof/heap > heap-after.prof

# 步骤 4：差异——仅显示两个快照之间增长的内容
go tool pprof -base heap-baseline.prof heap-after.prof
# 然后像往常一样使用 top、list、peek——所有值都是增量
```

### 跨代码版本比较 CPU 剖析

```bash
# 更改之前
go test -bench=BenchmarkParse -cpuprofile=cpu-before.prof ./pkg/parser

# 更改之后
go test -bench=BenchmarkParse -cpuprofile=cpu-after.prof ./pkg/parser

# 视觉比较——在单独的浏览器标签页中加载两者
go tool pprof -http=:8080 cpu-before.prof
go tool pprof -http=:8081 cpu-after.prof
```

对于基准测试数字的统计比较（不是剖析），改用 [benchstat](./benchstat.md)。

## 常见模式

学会识别这些反复出现的形状——它们告诉你正在处理哪类问题，然后才开始修复。

### flat 高 + cum 高

函数本身就是瓶颈。它直接执行昂贵的工作（紧密循环、重计算、复杂字符串处理）。优化函数自身的代码——算法、数据结构或实现。

### flat 低 + cum 高

函数调用慢的东西但自身工作量很少。它是协调器或调度器。使用 `list` 或 `peek` 深入被调用者。修复通常在被调用的函数中，或减少调用它们的频率。

### `alloc_objects` 高，`inuse_space` 低

短生命周期分配造成 GC 磨损。对象被快速分配和释放——每个单独都很便宜，但总体积触发频繁 GC 周期。常见来源：热路径中的 `fmt.Errorf`（每次调用都分配）、接口装箱（`any` 参数）、字符串到字节转换、没有预分配的 slice 增长。→ 参阅 `samber/cc-skills-golang@golang-performance` 技能了解分配减少模式。

### `inuse_space` 随时间增长

内存泄漏。获取两个间隔几分钟的堆快照并使用 `-base` 比较（参见上面的比较剖析）。增长的类型揭示泄漏来源。常见原因：无界缓存、从不缩容的 map（Go map 在删除时不释放桶内存）、持有引用的 goroutine 泄漏。

### Mutex/block 剖析热点

争用，不是 CPU。CPU 在等待，不是在工作。goroutine 都试图获取同一个锁或从同一个 channel 读取。减少临界区范围，跨多个互斥锁分片锁，或使用无锁结构（`sync/atomic`、读密集型工作负载的 `sync.Map`）。→ 参阅 `samber/cc-skills-golang@golang-concurrency` 技能。

### 许多 goroutine 阻塞在同一 channel/互斥锁上

序列化瓶颈。所有工作都通过一个点。吞吐量上限是该单点的速度。考虑具有多个独立队列的工作者池、分片工作，或使用缓冲 channel 平滑突发。

### `runtime.mallocgc` 主导 CPU 剖析

分配率是瓶颈，不是计算。Go 运行时花费更多时间分配和收集垃圾，而不是运行你的代码。切换到 `alloc_objects` 堆剖析查找分配最多的函数，然后 → 参阅 `samber/cc-skills-golang@golang-performance` 技能了解减少模式。

### `runtime.memmove` 在 CPU 剖析中高

大内存复制——通常来自 slice `append` 超出容量增长、大 slice 的 `copy()` 或字符串到字节转换。预分配 slice 到最终容量、重用缓冲区，或直接使用 `[]byte` 工作。

### `runtime.scanobject` 在 CPU 剖析中高

GC 指针扫描。堆包含许多 GC 必须追踪的指针。减少指针密度：在 slice/map 中使用值类型而不是指针，展平嵌套结构，在热结构体中考虑 `[N]byte` 数组而不是 `string`。

## 哪种症状用哪种剖析？

| 症状 | 剖析 | 标志/命令 |
| --- | --- | --- |
| 高 CPU，函数缓慢 | CPU | `-cpuprofile` 或 `pprof/profile` |
| 过多分配（GC 压力） | Heap (alloc_objects) | `-memprofile` 然后 `pprof -alloc_objects` |
| 大分配（内存使用） | Heap (alloc_space) | `pprof -alloc_space` |
| 内存随时间增长（泄漏） | Heap (inuse_space) | `pprof -inuse_space`，与 `-base` 比较 |
| 锁争用 | Mutex | `pprof/mutex`（先启用 `SetMutexProfileFraction`） |
| goroutine 在同步上阻塞 | Block | `pprof/block`（先启用 `SetBlockProfileRate`） |
| 过多 goroutine / 泄漏 | Goroutine | `pprof/goroutine` |
| 高延迟但低 CPU | Goroutine + Block + Trace | 调度延迟、I/O 等待——参见 [Trace 参考](./trace.md) |
| 过多线程创建 | Threadcreate | `pprof/threadcreate` |
