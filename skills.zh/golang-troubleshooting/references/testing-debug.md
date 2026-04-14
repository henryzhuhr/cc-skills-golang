# 测试驱动调试

修复 bug 之前**必须**编写失败的测试。编写失败的测试通常是调试最快的路径。它给你一个可重现的、隔离的环境。

## 在测试中复现 Bug

```go
func TestBugDescription(t *testing.T) {
    // 设置：触发 bug 的精确条件
    svc := NewService(testConfig)

    // 执行：失败的操作
    result, err := svc.Process(badInput)

    // 断言：应该发生什么
    if err != nil {
        t.Fatalf("unexpected error: %v", err)
    }
    if result.Status != "ok" {
        t.Errorf("got status %q, want %q", result.Status, "ok")
    }
}
```

## 用表格测试扩展边界情况

调试时，添加边界条件来找到 bug 的边界：

```go
tests := []struct {
    name    string
    input   string
    want    time.Duration
    wantErr bool
}{
    {"valid", "5s", 5 * time.Second, false},
    {"empty", "", 0, true},
    {"negative", "-1s", -time.Second, false},
    {"zero", "0s", 0, false},
    {"overflow", "99999999h", 0, true},
    {"whitespace", " 5s ", 0, true},
}
for _, tt := range tests {
    t.Run(tt.name, func(t *testing.T) {
        got, err := ParseDuration(tt.input)
        if (err != nil) != tt.wantErr {
            t.Errorf("error = %v, wantErr %v", err, tt.wantErr)
        }
        if got != tt.want {
            t.Errorf("got %v, want %v", got, tt.want)
        }
    })
}
```

## 有用的测试标志

```bash
go test -v ./...                          # 详细输出
go test -run TestName -v ./pkg/...        # 单个测试
go test -count=1 ./...                    # 禁用缓存
go test -timeout 10s ./...                # 短超时（发现挂起）
go test -parallel 1 ./...                 # 顺序执行
go test -race ./...                       # 竞态检测器
go test -cover ./...                      # 覆盖率摘要
go test -coverprofile=c.out ./... && go tool cover -html=c.out  # 覆盖率报告
go test -failfast ./...                   # 第一次失败时停止
go test -shuffle=on ./...                # 随机化测试顺序（Go 1.17+）
```

## 调试不稳定测试

不稳定的测试（有时通过，有时失败）通常由以下原因之一导致：

1. **测试之间的共享可变状态** — 全局变量、包级 map、单例
   - 修复：在 `TestMain` 中重置状态或使用 `t.Cleanup`
2. **测试顺序依赖** — 一个测试设置了另一个测试依赖的状态
   - 诊断：`go test -run TestSuspect -count=1`（隔离运行）
   - 诊断：`go test -shuffle=on`（随机化顺序）
   - 修复：每个测试必须设置自己的前置条件
3. **时序敏感** — 测试中的 `time.Sleep`、goroutine 之间的竞态
   - 修复：使用 channel/waitgroup 同步，而非 sleep
4. **端口冲突** — 测试绑定到固定端口
   - 修复：使用端口 `0` 并读取分配的端口
5. **文件系统污染** — 测试写入共享临时目录
   - 修复：使用 `t.TempDir()` 获取每个测试独立的目录

```bash
# 通过多次运行确认不稳定性
go test -count=100 -run TestSuspect ./pkg/... -failfast

# 检查并行问题
go test -parallel 1 -count=10 ./pkg/...

# 检查顺序依赖
go test -shuffle=on ./pkg/...
```
