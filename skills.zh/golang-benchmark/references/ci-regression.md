# CI 基准测试回归检测

> **仅在 CI 中运行这些工具，不要在本地机器上运行。** 本地基准测试结果由于后台进程、热节流和 CPU 频率不一致而产生噪声——本地检测到的回归不可靠，会浪费开发者时间。即使是共享 CI 运行器也可能产生显著方差（5-10%）；使用 `benchstat` 等统计方法配合多次迭代和相对对比来过滤噪声，或为关键路径投资专用基准测试运行器。

## benchdiff

在两个 git 引用上运行 Go 基准测试，并使用 `benchstat` 显示差异。缓存非工作树引用的结果，因此重新运行速度很快。基准测试期间阻止 macOS 休眠。

```bash
go install filippo.io/mostly-harmless/benchdiff@latest
```

```bash
# 对比当前工作树与 HEAD（默认）
benchdiff -- -benchmem

# 对比两个特定引用
benchdiff -base-ref main -head-ref feature-branch

# 对比特定提交或标签
benchdiff -base-ref v1.2.0

# 传递额外标志给 go test——-- 之后的内容传给 go test
benchdiff -- -benchmem -count=10 -benchtime=3s

# 过滤特定基准测试
benchdiff -- -benchmem -count=10 -bench=BenchmarkParse

# 指定目标包
benchdiff -- -benchmem -count=10 ./pkg/parser/...

# 清除缓存结果（变基后或缓存过期时有用）
benchdiff -clear-cache

# 组合：对比 main，10 次迭代，过滤关键基准测试
benchdiff -base-ref main -- -benchmem -count=10 -bench='BenchmarkParse|BenchmarkEncode'
```

最适合：git 工作流中快速 PR 对比。利用 `benchstat` 的统计严谨性，并缓存非工作树引用，因此重新运行只需重新测量工作树。

## cob

对比 HEAD 与 HEAD~1 之间的基准测试，如果性能下降超过可配置阈值（默认 20%），则使 CI 作业失败。

```bash
go install github.com/knqyf263/cob@latest
```

```bash
# 使用默认 20% 阈值运行——对比 HEAD 与 HEAD~1
cob

# 关键路径使用更严格的阈值（10% 回归 = 失败）
cob -threshold 10

# 对比特定基础提交
cob -base main

# 仅报告回归（忽略改进）
cob -only-degression

# 选择对比哪些指标（默认：ns/op,B/op）
cob -compare "ns/op,B/op,allocs/op"

# 自定义 go test 参数
cob -bench-args "test -run '^$' -bench BenchmarkParse -benchmem ./pkg/parser/..."

# 增加基准测试持续时间以获得更稳定的结果
cob -bench-args "test -run '^$' -bench . -benchmem -benchtime=3s ./..."

# 跳过特定提交的 cob 检查：在提交消息中包含 [skip cob]
```

**注意：** `cob` 内部使用 `git reset`，如果存在未提交的更改可能导致数据丢失。运行前务必提交工作。此外，`cob` 要求所有基准测试都通过；如果任何基准测试失败，它会跳过 CI 门控。为安全起见，仅在 CI 流水线中运行，不要在本地运行。注意 `cob` 进行单次对比而不使用 `benchstat` 风格的统计，因此比 `benchdiff` 更容易受到噪声影响。

最适合：CI 中简单的提交后回归门控，统计严谨性不如快速反馈重要的场景。

## gobenchdata

GitHub Action + CLI，收集基准测试结果，发布到 gh-pages 作为 JSON，并用交互式 Web 仪表板可视化。显示性能随时间的趋势。

```bash
go install go.bobheadxi.dev/gobenchdata@latest
```

### CLI 命令

```bash
# 将 go test -bench 输出解析为 JSON
go test -bench=. -benchmem -count=5 ./... | gobenchdata --json bench.json

# 从文件解析
gobenchdata --json bench.json < bench.txt

# 为基准测试运行添加标签（例如 git 提交）
gobenchdata --json bench.json --tag "$(git rev-parse --short HEAD)" < bench.txt

# 根据检查配置评估回归检查
gobenchdata checks eval bench.txt --checks-config .gobenchdata-checks.yml

# 生成 Web 仪表板应用（静态 Vue.js 站点）
gobenchdata web generate ./dashboard-app

# 本地预览仪表板
gobenchdata web serve ./dashboard-app

# 合并多个基准测试 JSON 文件
gobenchdata merge old-bench.json new-bench.json > combined.json

# 修剪旧条目（保留最近 30 次运行）
gobenchdata prune --count 30 bench.json
```

### GitHub Action 设置

```yaml
# .github/workflows/benchmark.yml
name: Benchmark
on: [push]
jobs:
  benchmark:
    runs-on: ubuntu-latest
    steps:
      - uses: actions/checkout@v4
      - uses: actions/setup-go@v5
        with:
          go-version: stable
      - name: Run benchmarks
        run: go test -bench=. -benchmem -count=5 ./... | tee bench.txt
      - uses: bobheadxi/gobenchdata@v1
        with:
          PRUNE_COUNT: 30
          GO_TEST_PKGS: ./...
          BENCHMARKS_OUT: bench.txt
          PUBLISH: true
          PUBLISH_BRANCH: gh-pages
        env:
          GITHUB_TOKEN: ${{ secrets.GITHUB_TOKEN }}
```

### PR 回归门控

```yaml
- name: Check for regressions
  run: gobenchdata checks eval bench.txt --checks-config .gobenchdata-checks.yml
```

```yaml
# .gobenchdata-checks.yml
checks:
  - name: "No major regressions"
    package: ./...
    benchmarks: [".*"]
    thresholds:
      - metric: NsPerOp
        max: 1.2 # 如果变慢超过 20% 则失败
      - metric: AllocedBytesPerOp
        max: 1.3 # 如果分配增加超过 30% 则失败
  - name: "Critical path stability"
    package: ./pkg/parser
    benchmarks: ["BenchmarkParse.*"]
    thresholds:
      - metric: NsPerOp
        max: 1.1 # 更严格：如果变慢超过 10% 则失败
```

### 仪表板配置

```yaml
# gobenchdata-web.yml — 配置 Vue.js 仪表板
title: "My Project Benchmarks"
description: "Performance tracking dashboard"
chartGroups:
  - name: Parser
    charts:
      - name: Parse Performance
        package: myapp/pkg/parser
        benchmarks: ["BenchmarkParse.*"]
        metrics: [NsPerOp, AllocedBytesPerOp, AllocsPerOp]
  - name: Encoding
    charts:
      - name: Encode/Decode
        package: myapp/pkg/encoding
        benchmarks: ["Benchmark(Encode|Decode).*"]
        metrics: [NsPerOp, MBPerS]
```

最适合：长期趋势追踪和可视化；作为 benchdiff/cob 即时门控的补充。

## 工具选择指南

| 工具 | 统计严谨性 | 仪表板 | 最适合 |
| --- | --- | --- | --- |
| **benchdiff** | 高（使用 benchstat） | 否 | 本地开发 + CI PR 对比 |
| **cob** | 低（单次对比） | 否 | 快速 CI 门控，简单设置 |
| **gobenchdata** | 中（可配置检查） | 是（gh-pages 上的 Vue.js） | 长期趋势追踪 |
| **benchstat**（原始） | 高 | 否（CSV 导出） | 最大控制力，自定义工作流 |

## 噪声邻居缓解

云 CI 环境与其他作业共享硬件。即使在空闲机器上，也要预期 5-10% 的方差。

### 为什么 CI 基准测试有噪声

- **共享 CPU/内存**——其他 CI 作业竞争资源
- **热节流**——持续负载降低时钟频率
- **不同运行使用不同硬件**——CI 运行器可能有不同规格
- **内核调度**——上下文切换增加不可预测的延迟
- **磁盘 I/O 竞争**——共享存储影响 I/O 密集型基准测试

### 策略

**统计严谨性**——使用 `-count=10` 或更多次运行，并用 `benchstat` 对比。单次运行毫无意义。benchstat 的 p 值检验过滤噪声引起的假阳性。

**同一作业中的相对对比**——在同一 CI 作业的同一台机器上运行基线和头部基准测试，而不是与历史绝对值对比。这消除了机器间的差异。`benchdiff` 等工具通过检出两个 git 引用来自动完成这一点。

**专用基准测试运行器**——对于关键路径基准测试，使用无其他工作负载的自托管 CI 运行器。这完全消除噪声邻居，但需要更多基础设施成本。

**保守阈值**——在共享 CI 上设置更高的回归阈值（20%+），而专用运行器上设置更低（10%）。嘈杂环境中的严格阈值会产生假阳性，侵蚀信任。GitHub 托管运行器在最佳情况下显示约 2-3% 的变异系数；要保证假阳性率 <1%，你需要 7%+ 的性能门控。

**绝不要"重试直到通过"**——反复重跑基准测试直到通过会引入选择偏差。如果基准测试不稳定，修复噪声来源（更多迭代、专用运行器、更宽阈值），而不是重试。

## 自托管运行器的系统调优

> **警告：这些命令会修改内核和 CPU 设置。仅在专用 CI 运行器上应用，绝不要在开发者机器或共享服务器上使用。**

当你控制 CI 硬件时，这些设置通过消除主要的非确定性来源显著减少基准测试方差。

### 禁用 CPU 频率缩放

可变的 CPU 频率使基准测试时间失去意义——相同的代码根据负载和温度以不同速度运行：

```bash
# 将所有 CPU 设置为 "performance" 调控器（固定最高频率）
echo performance | sudo tee /sys/devices/system/cpu/cpu*/cpufreq/scaling_governor
```

### 禁用 Turbo Boost

Turbo Boost 暂时提高时钟频率，但在持续负载下降频，在基准测试运行的开始和结束之间产生方差：

```bash
# Intel
echo 1 | sudo tee /sys/devices/system/cpu/intel_pstate/no_turbo

# AMD
echo 0 | sudo tee /sys/devices/system/cpu/cpufreq/boost
```

### 将基准测试固定到特定 CPU 核心

防止操作系统在核心之间迁移基准测试进程，这会导致缓存抖动（L1/L2 缓存是每个核心的）：

```bash
# 固定到核心 2 和 3（为核心 0-1 留给操作系统和其他进程）
taskset -c 2,3 go test -bench=. -count=10 ./...
```

### 禁用 SMT（超线程）

SMT 在同一物理核心上的逻辑核心之间共享执行单元，导致不可预测的竞争：

```bash
# 系统范围禁用 SMT
echo off | sudo tee /sys/devices/system/cpu/smt/control

# 或禁用单个兄弟核心（检查 /sys/devices/system/cpu/cpu*/topology/thread_siblings_list）
echo 0 | sudo tee /sys/devices/system/cpu/cpu1/online  # 如果 cpu0 和 cpu1 是兄弟核心
```

### 组合 CI 设置脚本

```bash
#!/bin/bash
# benchmark-setup.sh — 在自托管 CI 运行器上基准测试前运行
set -euo pipefail

echo "=== Configuring CPU for stable benchmarks ==="
echo performance | sudo tee /sys/devices/system/cpu/cpu*/cpufreq/scaling_governor
echo 1 | sudo tee /sys/devices/system/cpu/intel_pstate/no_turbo 2>/dev/null || true
echo off | sudo tee /sys/devices/system/cpu/smt/control 2>/dev/null || true

echo "=== Running benchmarks on isolated cores ==="
taskset -c 2,3 go test -bench=. -benchmem -count=10 ./... | tee bench.txt
```
