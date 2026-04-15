# benchstat 参考手册

`benchstat` 计算 Go 基准测试结果的统计摘要和 A/B 比较。单次基准测试运行无法告诉你方差——`benchstat` 能告诉你两次运行之间的差异是真实的还是噪音。

## 安装

```bash
go install golang.org/x/perf/cmd/benchstat@latest
```

## 用法

```bash
benchstat [flags] inputs...
```

每个输入是一个包含 `go test -bench` 输出的文件。可选地使用 `label=path` 语法标记输入。

## 基本工作流程

### 步骤 0：编写基准测试

在 `*_test.go` 中使用标准 Go 基准测试函数签名：

### 步骤 1：测量基线

使用 `-count=10` 或更高次数运行基准测试。每次运行产生一个数据点——你需要至少 10 个数据点才能计算有意义的置信区间：

```bash
go test -run='^$' -bench=BenchmarkParse -benchmem -count=10 ./pkg/parser | tee old.txt
```

`-run='^$'` 跳过单元测试，只运行基准测试——避免在测量期间浪费时间在测试上。

### 步骤 2：进行修改

编辑你想要优化的代码。

### 步骤 3：再次测量

使用相同的命令、相同的标志、相同的机器、相同的负载条件：

```bash
go test -run='^$' -bench=BenchmarkParse -benchmem -count=10 ./pkg/parser | tee new.txt
```

### 步骤 4：比较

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
| **中位数**（如 `4.592µ`） | 多次运行的中心值——比均值更稳健，因为异常值不会扭曲它 | 此基准测试的参考数值 |
| **± N%**（如 `± 2%`） | 95% 置信区间的半宽度，占中位数的百分比 | 低（≤2%）= 测量稳定。高（>5%）= 噪音大——在信任结果之前先调查噪音来源 |
| **vs base**（如 `-33.78%`） | 相对于第一个输入（基线）的百分比变化 | 负值 = 更快/更小。正值 = 更慢/更大 |
| **p=N**（如 `p=0.000`） | Mann-Whitney U 检验（非参数）的 p 值 | <0.05 = 统计显著。≥0.05 = 差异可能是噪音 |
| **n=N**（如 `n=10`） | 比较中使用的样本数量 | 应与你的 `-count` 匹配。更低意味着某些样本作为异常值被过滤了 |
| **`~`** | 未检测到统计显著差异 | 不要声称有改进——变化可能为零 |
| **geomean** 行 | 表中所有基准测试变化的几何平均值 | 整体比例变化；在同时比较多个基准测试时有用 |

### 单位归一化

benchstat 自动归一化单位以便显示：

- `ns/op` → 显示为 `sec/op`（带有 µ、m 前缀），避免出现无意义的 `µns/op`
- `MB/s` → 显示为 `B/s`（带有 K、M、G 前缀）

### 当出现 `~` 符号时

```
Parse-32    4.592µ ± 8%   4.481µ ± 7%  ~ (p=0.089 n=10)
```

这意味着 benchstat 无法将差异与随机噪音区分开来。较宽的置信区间（±8%、±7%）相互重叠。不要声称有改进。可选方案：

- 将 `-count` 增加到 20+（更窄的 CI 可能揭示真实差异）
- 减少噪音来源（关闭应用程序、接通电源、使用专用机器）
- 接受该变化对此基准测试没有可测量的影响

## 标志参考

### 投影标志

这些标志控制基准测试结果如何分组到表、行和列中。

| 标志 | 默认值 | 用途 |
| --- | --- | --- |
| `-table KEYS` | `.config` | 按这些键将结果分组到单独的表中 |
| `-row KEYS` | `.fullname` | 按这些键将结果分组到表行中 |
| `-col KEYS` | `.file` | 按这些键的不同值跨列比较 |
| `-ignore KEYS` | （无） | 从分组中省略键——抑制"基准测试变化"警告 |

**可用的键：**

| 键 | 含义 | 示例值 |
| --- | --- | --- |
| `.name` | 基准测试名称（不含子基准测试配置） | `Parse`（来自 `BenchmarkParse/size=4k-16`） |
| `.fullname` | 完整名称，包括子基准测试配置 | `Parse/size=4k-16` |
| `.file` | 输入文件名或自定义标签 | `old.txt` 或 `baseline` |
| `.config` | 所有文件级配置键的组合 | `goos/goarch/pkg/cpu` |
| `.unit` | 度量单位名称 | `sec/op`、`B/op`、`allocs/op` |
| `/{name-key}` | 每基准测试子名称键 | `/size` 从 `Parse/size=4k` 中提取 `4k` |
| `/gomaxprocs` | GOMAXPROCS 值——识别 `/gomaxprocs=N` 和 `-N` 后缀约定 | `16`（来自 `Parse-16`） |
| `goos` | 操作系统（来自基准测试输出头部） | `linux`、`darwin` |
| `goarch` | 架构（来自基准测试输出头部） | `amd64`、`arm64` |
| `pkg` | 包路径（来自基准测试输出头部） | `myapp/pkg/parser` |
| `cpu` | CPU 型号（来自基准测试输出头部） | `AMD Ryzen 9 5950X` |

**排序顺序修饰符**——附加到任何键：

| 修饰符 | 含义 | 示例 |
| --- | --- | --- |
| `@alpha` | 字母排序 | `/format@alpha` |
| `@num` | 数字排序（理解前缀：2k、1Mi） | `/size@num` |
| `@(val1 val2 ...)` | 固定顺序 + 过滤（仅列出的值，按此顺序） | `/format@(gob json)` |

### 过滤标志

| 标志 | 用途 |
| --- | --- |
| `-filter EXPR` | 在分组和比较之前过滤要处理的基准测试 |

完整细节见下方的 [过滤表达式语法](#filter-expression-syntax)。

### 输入标记

不是标志而是语法功能——标记输入文件以获得更清晰的列头：

```bash
# 默认：文件名成为列头
benchstat old.txt new.txt

# 自定义标签
benchstat baseline=old.txt optimized=new.txt

# 多个版本
benchstat v1=v1.txt v2=v2.txt v3=v3.txt
```

第一个输入始终用作比较的**基线**。所有后续输入都与之比较。

## 过滤表达式语法

过滤器在分组和比较之前选择要包含的基准测试。语法为：

### 匹配运算符

| 模式 | 含义 | 示例 |
| --- | --- | --- |
| `key:value` | 精确匹配 | `goos:linux` |
| `key:"value"` | 带引号的精确匹配（允许空格、特殊字符） | `pkg:"github.com/user/repo"` |
| `key:/regexp/` | 正则表达式匹配（Go 正则语法） | `.name:/Parse\|Encode/` |
| `key:(val1 OR val2)` | 匹配列出的任意值 | `goos:(linux OR darwin)` |
| `*` | 匹配所有（全部基准测试） | `*` |

### 逻辑运算符

| 运算符 | 含义 | 示例 |
| --- | --- | --- |
| `x y` | AND——两者都必须匹配（隐式） | `goos:linux goarch:amd64` |
| `x AND y` | AND——显式形式 | `goos:linux AND goarch:amd64` |
| `x OR y` | OR——任一必须匹配 | `goos:linux OR goos:darwin` |
| `-x` | NOT——不能匹配 | `-goos:windows` |
| `(...)` | 分组/子表达式 | `(goos:linux OR goos:darwin) -pkg:/internal/` |

### 过滤键类型

| 键 | 匹配内容 | 示例 |
| --- | --- | --- |
| `.name` | 基准测试名称 | `.name:Parse` |
| `.fullname` | 包含子基准测试配置的完整名称 | `.fullname:/Parse\/size=4k/` |
| `/{name-key}` | 子基准测试参数 | `/size:4k` |
| `/gomaxprocs` | GOMAXPROCS 值 | `/gomaxprocs:16` |
| `.file` | 输入文件标签 | `.file:old.txt` |
| `.unit` | 度量单位 | `.unit:sec/op` |
| `goos` | 头部中的操作系统 | `goos:linux` |
| `goarch` | 头部中的架构 | `goarch:amd64` |
| `pkg` | 头部中的包 | `pkg:/parser/` |

### 过滤示例

```bash
# 仅 Parse 基准测试
benchstat -filter '.name:Parse' old.txt new.txt

# 仅包含 size=4096 子参数的基准测试
benchstat -filter '/size:4096' old.txt new.txt

# 排除 Parallel 基准测试
benchstat -filter '-.name:/Parallel/' old.txt new.txt

# 仅 Linux amd64
benchstat -filter 'goos:linux goarch:amd64' old.txt new.txt

# 多个基准测试名称
benchstat -filter '.name:(Parse OR Encode OR Decode)' old.txt new.txt

# 复杂：Linux 或 Darwin，不含 internal 包，仅 sec/op 度量
benchstat -filter '(goos:linux OR goos:darwin) -pkg:/internal/ .unit:sec/op' old.txt new.txt

# 正则：所有以 Bench 开头的基准测试
benchstat -filter '.name:/^Bench/' old.txt new.txt
```

## 投影示例

### 默认：前后文件比较

```bash
benchstat old.txt new.txt
# 等价于：
benchstat -table .config -row .fullname -col .file old.txt new.txt
```

为每个基准测试创建一行，为每个文件创建一列。

### 在单个文件中比较子基准测试参数

当单个基准测试文件包含多个子基准测试时（例如 `BenchmarkEncode/format=json` 和 `BenchmarkEncode/format=gob`）：

```bash
benchstat -col /format bench.txt
```

为 `/format` 的每个值创建列，相互比较。

### 简化行，仅保留基本名称

```bash
benchstat -col /format -row .name bench.txt
```

从行名中剥离子基准测试配置，使表格更紧凑。

### 控制列顺序

```bash
# 强制 gob 在前，然后 json（而不是字母顺序）
benchstat -col '/format@(gob json)' bench.txt
```

### 按 GOMAXPROCS 分组

```bash
benchstat -col /gomaxprocs bench.txt
```

在同一文件中比较不同 GOMAXPROCS 值之间的性能。

### 每个包单独成表

```bash
benchstat -table pkg old.txt new.txt
```

每个包创建一个表——在比较多个包之间的基准测试时有用。

### 忽略一个维度

```bash
# 抑制 "benchmarks vary in /gomaxprocs" 警告
benchstat -row .name -ignore /gomaxprocs bench.txt
```

### 比较三个版本

```bash
benchstat v1=v1.txt v2=v2.txt v3=v3.txt
```

显示 v2 对比 v1 和 v3 对比 v1（第一个输入始终是基线）。

### 交叉维度比较

```bash
# 行 = 基准测试名称，列 = 操作系统，每个架构单独的表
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
- 如果测量值有变化，benchstat 会发出警告
- 即使只有单次前后测量也显示比较（不需要 `-count`）

### `assume=nothing`（默认）

标准行为——使用非参数统计（中位数 + Mann-Whitney U 检验）。需要多个样本。

## 交错运行

顺序运行（先全部旧，再全部新）容易受到**系统性偏差**的影响——热节流会随时间累积，后台进程来去不定，CPU 频率缩放会自适应。交错运行可以减少这种情况：

```bash
# 预编译两个版本以避免测量编译时间
go test -c -o old.test ./pkg/parser
# ... 进行修改 ...
go test -c -o new.test ./pkg/parser

# 交错运行——交替运行减少系统性偏差
for i in $(seq 1 10); do
    ./old.test -test.bench=BenchmarkParse -test.benchmem >> old.txt
    ./new.test -test.bench=BenchmarkParse -test.benchmem >> new.txt
done

benchstat old.txt new.txt
```

使用 `go test -c` 预编译至关重要——如果不这样做，每次 `go test -bench` 调用都包含编译时间，这会变化并污染结果。

## 需要多少次运行？

| 场景 | 最小 `-count` | 原因 |
| --- | --- | --- |
| 快速本地检查 | 6 | 足以获得粗略的置信区间；快速反馈 |
| 合并前比较 | 10 | 检测中等（>5%）变化的标准置信度 |
| 检测小变化（<5%） | 20-30 | 更多样本缩小 CI；当信号相对于噪音较小时需要 |
| 嘈杂的 CI 环境 | 20+ | 共享 CI 运行器方差更高；更多运行可补偿 |

**永远不要"重试直到显著"**——反复运行基准测试直到 `~` 消失会引入选择偏差（p-hacking）。如果 10 次运行仍显示 `~`，变化可能没有意义。将运行次数增加**一次**并接受结果。

在 α=0.05 时，约 5% 的基准测试会随机报告显著性，但没有真实变化（假阳性）。这是正常的——不要追逐它们。

## 单文件摘要

在不比较的情况下分析单次运行的方差：

```bash
benchstat bench.txt
```

显示每个基准测试的中位数和置信区间。用于：

- 在进行代码更改之前检查测量稳定性
- 识别需要更多运行或更好隔离的嘈杂基准测试
- 快速获取当前性能摘要

## 常见陷阱

| 陷阱 | 为什么错误 | 修复 |
| --- | --- | --- |
| `-count=1` | 单次运行没有方差信息；benchstat 无法计算置信度 | 始终至少使用 `-count=6`，推荐 `-count=10` |
| 在笔记本上用电池运行 | CPU 节流以省电；方差爆炸 | 接通电源，禁用省电，或使用台式机/服务器 |
| 浏览器/IDE 打开时运行 | 后台进程抢占 CPU 周期；增加噪音 | 关闭不必要的应用程序，或接受更宽的 CI |
| 反复运行直到 `~` 消失 | 选择偏差（p-hacking）——你在挑选显示改进的运行 | 用高 `-count` 运行一次，接受结果 |
| 跨机器比较 | 不同的 CPU、内存、操作系统 = 不可比较的基线 | 同一机器、相同条件、两次运行 |
| 不交错运行 | 热节流、后台负载漂移带来的系统性偏差 | 用 `go test -c` 预编译两个版本，交替运行 |
| 测量编译时间 | `go test -bench` 先编译；启动开销会变化 | 用 `go test -c` 预编译，直接运行二进制文件 |
| 忽略宽 CI（± >5%） | 结果看起来显著但方差太高，不可信 | 先修复噪音，再比较；或增加 `-count` |
| 比较不同的 `-count` 值 | 不等样本量偏差比较 | 所有输入使用相同的 `-count` |

## CI 中的 benchstat

参见 [CI 回归检测](./ci-regression.md)，了解如何将 benchstat 比较集成到 CI 流水线中，配合 benchdiff、cob 和 gobenchdata 使用。
