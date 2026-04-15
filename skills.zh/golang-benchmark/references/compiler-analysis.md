# 编译器分析参考手册

Go 编译器提供诊断标志，揭示优化决策——逃逸分析、内联、SSA 中间表示和生成的汇编。这些对于理解**为什么**一个函数分配内存或**为什么**编译器不内联它至关重要。

当 pprof 显示一个热点函数，而你需要了解编译器对该函数的决策时，使用编译器诊断。这些工具是免费的（无运行时开销）——它们在编译时进行分析。

## 逃逸分析

逃逸分析确定变量是存在于栈上（便宜——函数返回时释放）还是必须分配到堆上（昂贵——需要 GC）。"moved to heap" 意味着编译器决定该变量可能在函数返回后仍然存在。

### 命令

```bash
# 显示逃逸决策——每个逃逸变量一行
go build -gcflags="-m" ./... 2>&1 | grep "escapes to heap"
go build -gcflags="-m" ./... 2>&1 | grep "moved to heap"

# 详细模式——显示每个逃逸决策的原因
go build -gcflags="-m -m" ./...

# 过滤到特定包
go build -gcflags="-m" ./pkg/parser 2>&1 | grep "escapes"

# 过滤到特定文件
go build -gcflags="-m" ./pkg/parser/parse.go 2>&1

# 也应用于所有依赖（通常太嘈杂，但调试时有用）
go build -gcflags="all=-m" ./...

# 与 grep 组合，针对特定函数
go build -gcflags="-m" ./pkg/parser 2>&1 | grep "Parse"

# 与 grep 组合，查看哪些保留在栈上（不逃逸）
go build -gcflags="-m" ./pkg/parser 2>&1 | grep "does not escape"
```

### 解读输出

```
./pkg/parser/parse.go:15:6: can inline Parse
./pkg/parser/parse.go:42:13: &result escapes to heap
./pkg/parser/parse.go:42:13:   flow: ~r0 = &result:
./pkg/parser/parse.go:42:13:     from &result (address-of) at ./pkg/parser/parse.go:42:13
./pkg/parser/parse.go:42:13:     from return &result (return) at ./pkg/parser/parse.go:42:6
```

`-m -m`（详细）输出显示**逃逸链**——编译器为什么决定变量逃逸。在此示例中：`result` 被取地址（`&result`），并且该指针被返回，因此 `result` 必须在函数之外存活——它逃逸到堆。

### 常见的逃逸原因

| 原因 | 示例 | 为什么逃逸 |
| --- | --- | --- |
| **返回局部变量的指针** | `return &result` | 局部变量必须在函数调用后存活——调用方持有引用 |
| **接口装箱** | `var x any = myStruct` | 具体类型存储在 `interface{}` 中，在堆上分配副本 |
| **闭包捕获局部变量** | `go func() { use(localVar) }()` | goroutine 可能在封闭函数返回后运行 |
| **超出容量的 slice append** | `s = append(s, item)`（当 len == cap 时） | 触发在堆上分配新的底层数组 |
| **传递指针给无法分析的函数** | `json.Marshal(&data)` | 编译器无法证明指针不会跨包边界被保留 |
| **存储在逃逸的 struct 字段中** | `obj.Field = &local` | 如果 `obj` 是堆分配的，它指向的任何内容也必须在堆上 |
| **fmt.Sprintf 及类似函数** | `fmt.Sprintf("%d", n)` | 参数被装箱为 `any`（接口装箱）+ 结果字符串是堆分配的 |
| **在 channel 上发送指针** | `ch <- &data` | channel 接收方可能是具有不同生命周期的不同 goroutine |

**不是所有逃逸都是问题。** 仅调查 pprof 识别为分配密集型的函数中的逃逸。仅在启动时调用一次的函数可以自由逃逸。

## 内联决策

内联在调用点用函数体替换函数调用。这消除了调用开销并启用了进一步的优化（逃逸分析改善、死代码消除、常量折叠）。热路径中未被内联的函数可能受益于简化。

### 命令

```bash
# 显示哪些函数可以内联
go build -gcflags="-m" ./... 2>&1 | grep "can inline"

# 显示哪些函数不能内联（附带原因）
go build -gcflags="-m" ./... 2>&1 | grep "cannot inline"

# 显示特定包的内联决策
go build -gcflags="-m" ./pkg/handler 2>&1 | grep "inline"

# 显示内联实际被应用的位置（函数被内联到调用方）
go build -gcflags="-m" ./... 2>&1 | grep "inlining call to"

# 详细模式——显示成本预算以及为什么内联被阻止
go build -gcflags="-m -m" ./... 2>&1 | grep "inline"

# 过滤到特定函数
go build -gcflags="-m" ./pkg/handler 2>&1 | grep "HandleRequest"

# 同时显示内联和逃逸分析（它们相互影响）
go build -gcflags="-m" ./pkg/handler 2>&1 | grep -E "(inline|escape|moved to heap)"
```

### 解读输出

```
./pkg/handler/handler.go:20:6: can inline validateInput
./pkg/handler/handler.go:35:6: cannot inline HandleRequest: function too complex: cost 120 exceeds budget 80
./pkg/handler/handler.go:42:19: inlining call to validateInput
```

内联成本预算为 80（截至 Go 1.22+）。成本更高（更多 AST 节点、复杂控制流）的函数不会被内联。

### 常见的内联阻碍

| 阻碍 | 为什么阻止内联 | 缓解方法 |
| --- | --- | --- |
| **函数太复杂** | 函数体成本超出预算（80） | 拆分为更小的函数；提取冷路径 |
| **`defer` 语句** | 添加使内联复杂化的清理代码 | 在小型热函数中移除 `defer`；直接调用清理 |
| **`recover()` 调用** | 强制保留栈帧 | 将 `recover()` 移到包装函数 |
| **`go` 语句** | goroutine 启动具有隐式复杂性 | 将 goroutine 体提取到单独的函数 |
| **类型切换 / 接口方法调用** | 动态分派无法在编译时解析 | 在热路径中使用具体类型 |
| **`select` 语句** | 复杂的运行时交互 | 简化热函数中的 channel 模式 |
| **大型函数体** | 大量语句累加成本 | 拆分为更小的函数——热内部函数可能被内联 |

**值接收者 vs 指针接收者：** 值接收者支持方法链的完全内联。指针接收者增加间接层，可能阻碍流畅 API 的内联。使用 `-gcflags="-m"` 检查。

## SSA 转储

SSA（静态单赋值）转储显示编译器在每个优化通道之后的中间表示——死代码消除、边界检查移除、常量折叠、寄存器分配。当你需要准确理解编译器生成什么时使用。

### 命令

```bash
# 为特定函数生成 SSA 转储——在当前目录创建 ssa.html
GOSSAFUNC=Parse go build ./pkg/parser
# 在浏览器中打开 ssa.html——并排显示每个优化通道

# 为类型上的方法生成
GOSSAFUNC='(*Parser).Parse' go build ./pkg/parser

# 为特定包中的函数生成（当名称冲突时）
GOSSAFUNC=myapp/pkg/parser.Parse go build ./...

# 与特定输出目录组合
GOSSAFUNC=Parse GOSSADIR=/tmp/ssa go build ./pkg/parser
# 创建 /tmp/ssa/ssa.html
```

### 解读 ssa.html

HTML 文件显示函数在每个编译器通道中的代码：

1. **Source**——原始 Go 代码
2. **AST**——抽象语法树
3. **Start**——初始 SSA 形式
4. **Opt**——优化通道之后（死代码、常量传播、边界检查消除）
5. **Lower**——架构特定的降级
6. **Regalloc**——寄存器分配之后
7. **Genssa**——最终生成的代码

在任何通道中点击一个值，以在所有通道中突出显示它——查看编译器如何转换它。红色值已被消除（死代码）。绿色值是新的（由通道引入）。

**关注点：**

- **剩余的边界检查**——未被消除的 `IsInBounds` 或 `IsSliceInBounds` 操作。添加显式边界检查或使用 `_ = s[n-1]` 提示可能有帮助
- **未消除的死代码**——计算但从未使用的值（应被消除；如果没有，检查副作用）
- **常量折叠**——常量上的计算应在编译时解析
- **寄存器溢出**——因寄存器不足而移至栈的值；表明寄存器压力大

## 汇编输出

查看编译器生成的实际机器代码。用于验证 SIMD 指令、边界检查、寄存器分配和微优化决策。

### 命令

```bash
# 包的完整汇编输出（非常详细）
go build -gcflags="-S" ./pkg/parser 2>&1 | head -200

# 特定函数的汇编（按函数名称 grep）
go build -gcflags="-S" ./pkg/parser 2>&1 | grep -A 50 '"".Parse'

# 所有包的汇编（包括依赖——非常详细）
go build -gcflags="all=-S" ./... 2>&1 | grep -A 50 'myapp/pkg/parser.Parse'

# 反汇编已编译的二进制文件（替代 -gcflags="-S"）
go build -o myapp ./cmd/server
go tool objdump -s Parse myapp

# 反汇编并穿插源代码
go tool objdump -S -s Parse myapp

# 反汇编特定符号
go tool objdump -s 'myapp/pkg/parser.Parse' myapp

# 反汇编特定地址范围
go tool objdump -start 0x4a3b00 -end 0x4a3c00 myapp

# 列出二进制文件中的所有符号
go tool nm myapp | grep Parse

# 交叉编译并检查不同架构的汇编
GOARCH=arm64 go build -gcflags="-S" ./pkg/parser 2>&1 | head -200
```

### 解读汇编输出

```asm
"".Parse STEXT size=240 args=0x18 locals=0x48
    0x0000 MOVQ (TLS), CX           ; goroutine stack check
    0x0009 LEAQ -64(SP), AX
    0x000e CMPQ AX, 16(CX)          ; stack overflow check
    0x0012 JLS  228                  ; jump to stack growth
    0x0018 SUBQ $72, SP             ; allocate stack frame
    0x001c MOVQ BP, 64(SP)          ; save base pointer
    0x0021 LEAQ 64(SP), BP          ; set new base pointer
    ; ... function body ...
    0x00e0 CALL runtime.makeslice(SB) ; heap allocation!
```

**关注点：**

- `CALL runtime.makeslice` 或 `CALL runtime.newobject`——热路径中的堆分配
- `CALL runtime.growslice`——slice 容量超出，触发复制
- `PCDATA` / `FUNCDATA`——GC 元数据（性能分析时忽略）
- 边界检查序列：数组/slice 访问前的 `CMPQ` + `JCC`——有时可以消除
- SIMD 指令：`VMOVDQU`、`VPSHUFB`、`VPADDB` 等——验证自动向量化或手动 SIMD
- `CALL runtime.morestack_noctxt`——栈增长（正常，但频繁调用表明深度递归）

### 优化前后比较汇编

```bash
# 更改之前
go build -gcflags="-S" ./pkg/parser 2>&1 > asm-before.txt

# 更改之后
go build -gcflags="-S" ./pkg/parser 2>&1 > asm-after.txt

# 比较汇编差异
diff asm-before.txt asm-after.txt
```
