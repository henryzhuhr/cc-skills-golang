# benchstat 参考

`benchstat` 计算 Go 基准测试结果的统计摘要和 A/B 对比。单次基准测试运行无法告诉你方差信息——`benchstat` 告诉你两次运行之间的差异是真实的还是噪声。

## 安装

```bash
go install golang.org/x/perf/cmd/benchstat@latest
```

## 用法

```bash
benchstat [flags] inputs...
```

每个输入是一个包含 `go test -bench` 输出的文件。可选择使用 `label=path` 语法标注输入。

## 基本工作流

### 步骤 0：编写基准测试

在 `*_test.go` 中使用标准 Go 基准测试函数签名：

### 步骤 1：测量基线

使用 `-count=10` 或更多次运行基准测试。每次运行产生一个数据点——你至少需要 10 个来计算有意义的置信区间：

```bash
go test -run='^$' -bench=BenchmarkParse -benchmem -count=10 ./pkg/parser | tee old.txt
```

`-run='^$'` 跳过单元测试，只运行基准测试——避免在测量会话中浪费时间跑测试。

### 步骤 2：进行修改

编辑你想要优化的代码。

### 步骤 3：再次测量

相同的命令、相同的标志、相同的机器、相同的负载条件：

```bash
go test -run='^$' -bench=BenchmarkParse -benchmem -count=10 ./pkg/parser | tee new.txt
```

### 步骤 4：对比

```bash
benchstat old.txt new.txt
```

输出：

```
goos: linux
goarch: amd64
pkg: myapp/pkg/parser
cpu: AMD Ryzen 9 5950X 16-Core Processor
          │   old.txt   │              new.txt               │
          │   sec/op    │   sec/op     vs base               │
Parse-32    4.592µ ± 2%   3.041µ ± 1%  -33.78% (p=0.000 n=10)

          │  old.txt   │             new.txt              │
          │    B/op    │    B/op     vs base              │
Parse-32    1.024Ki ± 0%   0.512Ki ± 0%  -50.00% (p=0.000 n=10)

          │  old.txt  │            new.txt             │
          │ allocs/op │ allocs/op   vs base            │
Parse-32    12.00 ± 0%   6.000 ± 0%  -50.00% (p=0.000 n=10)
```

## 解读输出

| 元素 | 含义 | 关注点 |
| --- | --- | --- |
| **中位数**（如 `4.592µ`） | 多次运行的中心值——比均值更稳健，因为不受异常值影响 | 此基准测试的参考数值 |
| **± N%**（如 `± 2%`） | 95% 置信区间的半宽，以中位数的百分比表示 | 低（≤2%）= 测量稳定。高（>5%）= 有噪声——在信任结果之前调查噪声来源 |
| **vs base**（如 `-33.78%`） | 从第一个输入（基线）到后续输入的百分比变化 | 负值 = 更快/更小。正值 = 更慢/更大 |
| **p=N**（如 `p=0.000`） | Mann-Whitney U 检验（非参数）的 p 值 | <0.05 = 统计显著。≥0.05 = 差异可能是噪声 |
| **n=N**（如 `n=10`） | 对比中使用的样本数量 | 应与你的 `-count` 匹配。更低意味着某些样本作为异常值被过滤 |
| **`~`** | 未检测到统计显著差异 | 不要声称有改进——变化可能为零 |
| **geomean 行** | 表中所有基准测试变化的几何平均值 | 整体比例变化；同时比较多个基准测试时有用 |

### 单位归一化

benchstat 自动归一化单位以便显示：

- `ns/op` → 显示为 `sec/op`（带 µ、m 前缀），避免无意义的 `µns/op`
- `MB/s` → 显示为 `B/s`（带 K、M、G 前缀）

### 当出现 `~` 符号时

```
Parse-32    4.592µ ± 8%   4.481µ ± 7%  ~ (p=0.089 n=10)
```

这意味着 benchstat 无法将差异与随机噪声区分开来。宽置信区间（±8%、±7%）相互重叠。不要声称有改进。可选方案：

- 将 `-count` 增加到 20+（更窄的置信区间可能揭示真实差异）
- 减少噪声来源（关闭应用程序、插上电源、使用专用机器）
- 接受该更改对此基准测试无可测量的影响

## 标志参考

### 投影标志

这些标志控制基准测试结果如何分组为表格、行和列。

| 标志 | 默认值 | 用途 |
| --- | --- | --- |
| `-table KEYS` | `.config` | 按这些键将结果分组到单独的表中 |
| `-row KEYS` | `.fullname` | 按这些键将结果分组为表格行 |
| `-col KEYS` | `.file` | 使用这些键的不同值跨列对比 |
| `-ignore KEYS` | （无） | 从分组中省略键——抑制"基准测试在...中变化"警告 |

**可用键：**

| 键 | 含义 | 示例值 |
| --- | --- | --- |
| `.name` | 基准测试基本名称（不含子基准测试配置） | `BenchmarkParse/size=4k-16` 中的 `Parse` |
| `.fullname` | 包含子基准测试配置的完整名称 | `Parse/size=4k-16` |
| `.file` | 输入文件名或自定义标签 | `old.txt` 或 `baseline` |
| `.config` | 所有文件级配置键的组合 | `goos/goarch/pkg/cpu` |
| `.unit` | 指标单位名称 | `sec/op`、`B/op`、`allocs/op` |
| `/{name-key}` | 每个基准测试的子名称键 | `/size` 从 `Parse/size=4k` 中提取 `4k` |
| `/gomaxprocs` | GOMAXPROCS 值——识别 `/gomaxprocs=N` 和 `-N` 后缀约定 | `Parse-16` 中的 `16` |
| `goos` | 操作系统（来自基准测试输出头部） | `linux`、`darwin` |
| `goarch` | 架构（来自基准测试输出头部） | `amd64`、`arm64` |
| `pkg` | 包路径（来自基准测试输出头部） | `myapp/pkg/parser` |
| `cpu` | CPU 型号（来自基准测试输出头部） | `AMD Ryzen 9 5950X` |

**排序顺序修饰符**——附加到任何键后：

| 修饰符 | 含义 | 示例 |
| --- | --- | --- |
| `@alpha` | 字母排序 | `/format@alpha` |
| `@num` | 数字排序（理解前缀：2k、1Mi） | `/size@num` |
| `@(val1 val2 ...)` | 固定顺序 + 过滤（仅列出的值，按此顺序） | `/format@(gob json)` |

### 过滤标志

| 标志 | 用途 |
| --- | --- |
| `-filter EXPR` | 在分组和对比之前过滤要处理哪些基准测试 |

详见下方 [过滤表达式语法](#过滤表达式语法)。

### 输入标注

这不是标志而是语法特性——标注输入文件以获得更清晰的列头：

```bash
# 默认：文件名成为列头
benchstat old.txt new.txt

# 自定义标签
benchstat baseline=old.txt optimized=new.txt

# 多个版本
benchstat v1=v1.txt v2=v2.txt v3=v3.txt
```

第一个输入始终是对比的**基线**。所有后续输入都与它进行对比。

## 过滤表达式语法

过滤器在分组和对比之前选择要包含哪些基准测试。语法如下：

### 匹配运算符

| 模式 | 含义 | 示例 |
| --- | --- | --- |
| `key:value` | 精确匹配 | `goos:linux` |
| `key:"value"` | 精确匹配带引号的值（允许空格、特殊字符） | `pkg:"github.com/user/repo"` |
| `key:/regexp/` | 正则表达式匹配（Go 正则语法） | `.name:/Parse\|Encode/` |
| `key:(val1 OR val2)` | 匹配列出的任意值 | `goos:(linux OR darwin)` |
| `*` | 匹配所有（全部基准测试） | `*` |

### 逻辑运算符

| 运算符 | 含义 | 示例 |
| --- | --- | --- |
| `x y` | AND——两者都必须匹配（隐式） | `goos:linux goarch:amd64` |
| `x AND y` | AND——显式形式 | `goos:linux AND goarch:amd64` |
| `x OR y` | OR——任一匹配即可 | `goos:linux OR goos:darwin` |
| `-x` | NOT——不得匹配 | `-goos:windows` |
| `(...)` | 分组/子表达式 | `(goos:linux OR goos:darwin) -pkg:/internal/` |

### 过滤键类型

| 键 | 匹配内容 | 示例 |
| --- | --- | --- |
| `.name` | 基准测试基本名称 | `.name:Parse` |
| `.fullname` | 包含子基准测试配置的完整名称 | `.fullname:/Parse\/size=4k/` |
| `/{name-key}` | 子基准测试参数 | `/size:4k` |
| `/gomaxprocs` | GOMAXPROCS 值 | `/gomaxprocs:16` |
| `.file` | 输入文件标签 | `.file:old.txt` |
| `.unit` | 指标单位 | `.unit:sec/op` |
| `goos` | 头部中的操作系统 | `goos:linux` |
| `goarch` | 头部中的架构 | `goarch:amd64` |
| `pkg` | 头部中的包 | `pkg:/parser/` |

### 过滤示例

```bash
# 仅 Parse 基准测试
benchstat -filter '.name:Parse' old.txt new.txt

# 仅 size=4096 子参数的基准测试
benchstat -filter '/size:4096' old.txt new.txt

# 排除 Parallel 基准测试
benchstat -filter '-.name:/Parallel/' old.txt new.txt

# 仅 Linux amd64
benchstat -filter 'goos:linux goarch:amd64' old.txt new.txt

# 多个基准测试名称
benchstat -filter '.name:(Parse OR Encode OR Decode)' old.txt new.txt

# 复杂：Linux 或 Darwin，非内部包，仅 sec/op 指标
benchstat -filter '(goos:linux OR goos:darwin) -pkg:/internal/ .unit:sec/op' old.txt new.txt

# 正则：所有以 Bench 开头的基准测试
benchstat -filter '.name:/^Bench/' old.txt new.txt
```

## 投影示例

### 默认：前后文件对比

```bash
benchstat old.txt new.txt
# 等价于：
benchstat -table .config -row .fullname -col .file old.txt new.txt
```

每个基准测试一行，每个文件一列。

### 在单个文件中对比子基准测试参数

当单个基准测试文件包含多个子基准测试时（例如 `BenchmarkEncode/format=json` 和 `BenchmarkEncode/format=gob`）：

```bash
benchstat -col /format bench.txt
```

为每个 `/format` 值创建列，相互对比。

### 简化行为仅显示基本名称

```bash
benchstat -col /format -row .name bench.txt
```

从行名中剥离子基准测试配置，使表格更紧凑。

### 控制列顺序

```bash
# 强制 gob 在前，然后 json（而非字母顺序）
benchstat -col '/format@(gob json)' bench.txt
```

### 按 GOMAXPROCS 分组

```bash
benchstat -col /gomaxprocs bench.txt
```

在同一文件中对比不同 GOMAXPROCS 值的性能。

### 每个包单独建表

```bash
benchstat -table pkg old.txt new.txt
```

每个包创建一个表——在跨多个包对比基准测试时有用。

### 忽略某个维度

```bash
# 抑制 "benchmarks vary in /gomaxprocs" 警告
benchstat -row .name -ignore /gomaxprocs bench.txt
```

### 对比三个版本

```bash
benchstat v1=v1.txt v2=v2.txt v3=v3.txt
```

显示 v2 对比 v1 和 v3 对比 v1（第一个输入始终是基线）。

### 跨维度对比

```bash
# 行 = 基准测试名称，列 = 操作系统，每个架构单独建表
benchstat -row .name -col goos -table goarch results.txt
```

## 单位元数据

### `assume=exact`

对于不应在运行之间变化的指标（例如二进制大小、生成代码大小）：

```
BenchmarkSize 1 42 custom-bytes/op
Unit custom-bytes/op assume=exact
```

使用 `assume=exact` 时：

- 禁用非参数统计
- benchstat 会在测量值变化时发出警告
- 即使只有单次前后测量也显示对比（不需要 `-count`）

### `assume=nothing`（默认）

标准行为——使用非参数统计（中位数 + Mann-Whitney U 检验）。需要多个样本。

## 交错运行

顺序运行（先全部旧版本，再全部新版本）容易受到**系统性偏差**影响——热节流随时间累积，后台进程时有时无，CPU 频率缩放会自适应。交错运行可减少这种影响：

```bash
# 预编译两个版本以避免测量编译时间
go test -c -o old.test ./pkg/parser
# ... 进行修改 ...
go test -c -o new.test ./pkg/parser

# 交错运行——交替进行减少系统性偏差
for i in $(seq 1 10); do
    ./old.test -test.bench=BenchmarkParse -test.benchmem >> old.txt
    ./new.test -test.bench=BenchmarkParse -test.benchmem >> new.txt
done

benchstat old.txt new.txt
```

使用 `go test -c` 预编译至关重要——不这样做的话，每次 `go test -bench` 调用都包含编译时间，这会引入变化并污染结果。

## 需要多少次运行？

| 场景 | 最小 `-count` | 原因 |
| --- | --- | --- |
| 快速本地检查 | 6 | 足够获得粗略的置信区间；快速反馈 |
| 合并前对比 | 10 | 检测中等幅度（>5%）变化的标准值 |
| 检测小幅变化（<5%） | 20-30 | 更多样本可收窄置信区间；信号相对于噪声较小时需要 |
| 嘈杂的 CI 环境 | 20+ | 共享 CI 运行器方差更高；更多运行可补偿 |

**绝不要"重试直到显著"**——反复重跑基准测试直到 `~` 消失会引入选择偏差（p 值操纵）。如果 10 次运行显示 `~`，该变化可能没有意义。**仅增加一次**运行次数并接受结果。

在 α=0.05 时，约 5% 的基准测试会在没有真实变化的情况下随机报告显著性（假阳性）。这是正常的——不要追逐它们。

## 单文件摘要

分析单次运行的方差而不进行对比：

```bash
benchstat bench.txt
```

显示每个基准测试的中位数和置信区间。用于：

- 在进行代码更改之前检查测量稳定性
- 识别需要更多运行或更好隔离的噪声基准测试
- 快速获取当前性能摘要

## 常见陷阱

| 陷阱 | 为何错误 | 修复 |
| --- | --- | --- |
| `-count=1` | 单次运行没有方差信息；benchstat 无法计算置信度 | 始终至少使用 `-count=6`，推荐 `-count=10` |
| 在电池供电的笔记本上运行 | CPU 为省电而降频；方差爆炸 | 插上电源、禁用省电模式，或使用台式机/服务器 |
| 开着浏览器/IDE 运行 | 后台进程偷走 CPU 周期；增加噪声 | 关闭不必要的应用程序，或接受更宽的置信区间 |
| 重跑直到 `~` 消失 | 选择偏差（p 值操纵）——你在挑选显示改进的运行 | 用高 `-count` 运行一次，接受结果 |
| 跨机器对比 | 不同 CPU、内存、操作系统 = 不可比的基线 | 同一台机器、相同条件、两次运行 |
| 不交错运行 | 热节流、后台负载漂移带来的系统性偏差 | 用 `go test -c` 预编译两个版本，交替运行 |
| 测量编译时间 | `go test -bench` 先编译；启动开销各不相同 | 用 `go test -c` 预编译，直接运行二进制文件 |
| 忽略宽置信区间（± >5%） | 结果看起来显著但方差太高不可信 | 先修复噪声，再对比；或增加 `-count` |
| 对比不同 `-count` 值 | 不等样本量会偏倚对比结果 | 所有输入使用相同的 `-count` |

## CI 中的 benchstat

参见 [CI 回归检测](./ci-regression.md) 了解如何将 benchstat 对比集成到 CI 流水线中，配合 benchdiff、cob 和 gobenchdata 使用。
