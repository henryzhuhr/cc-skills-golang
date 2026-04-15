# 插件生态

samber/ro 附带 40+ 插件，用领域特定的算子扩展核心库。插件是独立的 Go 模块 — 仅安装你需要的。

```bash
go get github.com/samber/ro/plugins/<category>/<name>
```

## 数据操作

| 插件 | 导入 | 用途 |
| --- | --- | --- |
| Bytes | `plugins/bytes` | 流上的字节切片操作 |
| Strings | `plugins/strings` | 字符串转换（split、trim、join） |
| Sort | `plugins/sort` | 有序流的排序算子 |
| Strconv | `plugins/strconv` | 类型转换（字符串 <-> 数值） |
| Iter | `plugins/iter` | Go 1.23+ 迭代器互操作 |
| SIMD（实验性） | `plugins/exp/simd` | SIMD 加速的数值转换 |

## 编码与序列化

| 插件 | 导入                    | 用途                          |
| ------ | ------------------------- | -------------------------------- |
| JSON   | `plugins/encoding/json`   | 流中的 JSON 序列化/反序列化 |
| CSV    | `plugins/encoding/csv`    | 解析/生成 CSV 行          |
| Base64 | `plugins/encoding/base64` | Base64 编码/解码             |
| Gob    | `plugins/encoding/gob`    | Go 二进制编码               |

```go
import rojson "github.com/samber/ro/plugins/encoding/json"

// 解析 JSON 流：[]byte -> MyStruct
parsed := ro.Pipe1(rawBytes, rojson.Unmarshal[MyStruct]())
```

## 调度

| 插件 | 导入         | 用途                               |
| ------ | -------------- | ------------------------------------- |
| Cron   | `plugins/cron` | 按 cron 表达式或间隔发射 |
| ICS    | `plugins/ics`  | 将 iCal 文件解析为事件流   |

```go
import rocron "github.com/samber/ro/plugins/cron"

// 每天午夜发射
daily := rocron.Schedule("0 0 * * *")
```

## 网络与 I/O

| 插件   | 导入             | 用途                                  |
| -------- | ------------------ | ---------------------------------------- |
| HTTP     | `plugins/http`     | HTTP 请求算子（GET、POST 等） |
| I/O      | `plugins/io`       | 文件读写和流读写          |
| FSNotify | `plugins/fsnotify` | 文件系统变更事件                |

```go
import rofsnotify "github.com/samber/ro/plugins/fsnotify"

// 监听目录变更
events := rofsnotify.Watch("/var/log/app/")
ro.Pipe1(events, ro.Filter(func(e fsnotify.Event) bool {
    return e.Op == fsnotify.Write
})).Subscribe(ro.OnNext(func(e fsnotify.Event) {
    log.Println("修改:", e.Name)
}))
```

## 可观测性与日志

| 插件  | 导入                          | 用途                         |
| ------- | ------------------------------- | ------------------------------- |
| Log     | `plugins/observability/log`     | 标准库 `log` 集成        |
| Zap     | `plugins/observability/zap`     | Uber Zap 结构化日志     |
| Logrus  | `plugins/observability/logrus`  | Logrus 日志                  |
| Slog    | `plugins/observability/slog`    | Go 1.21+ `log/slog` 集成 |
| Zerolog | `plugins/observability/zerolog` | Zerolog 日志                 |
| Sentry  | `plugins/observability/sentry`  | Sentry 错误追踪           |
| Oops    | `plugins/samber/oops`           | samber/oops 结构化错误   |

```go
import roslog "github.com/samber/ro/plugins/observability/slog"

// 通过 slog 记录所有流事件
ro.Pipe1(
    dataStream,
    roslog.Tap[Data](logger, slog.LevelInfo),
)
```

## 速率限制

| 插件 | 导入                     | 用途                            |
| ------ | -------------------------- | ---------------------------------- |
| Native | `plugins/ratelimit/native` | 内置令牌桶限速器 |
| Ulule  | `plugins/ratelimit/ulule`  | ulule/limiter 集成          |

## 文本处理

| 插件   | 导入             | 用途                              |
| -------- | ------------------ | ------------------------------------ |
| Regexp   | `plugins/regexp`   | 流上的正则匹配/提取 |
| Template | `plugins/template` | Go text/html 模板渲染      |

## 系统集成

| 插件  | 导入           | 用途                                    |
| ------- | ---------------- | ------------------------------------------ |
| Process | `plugins/proc`   | 进程执行算子                |
| Signal  | `plugins/signal` | OS 信号处理（SIGTERM、SIGINT 等） |

```go
import rosignal "github.com/samber/ro/plugins/signal"

// 在 SIGTERM/SIGINT 时发射的可观察对象
shutdown := rosignal.Notify(syscall.SIGTERM, syscall.SIGINT)

// 用作 TakeUntil 信号进行优雅关闭
ro.Pipe1(workStream, ro.TakeUntil[Work, os.Signal](shutdown))
```

## 验证

| 插件 | 导入 | 用途 |
| --- | --- | --- |
| Ozzo Validation | `plugins/ozzo/ozzo-validation` | 流级输入验证 |

## 测试

| 插件  | 导入            | 用途                                |
| ------- | ----------------- | -------------------------------------- |
| Testify | `plugins/testify` | 可观察流的测试断言 |

## 工具

| 插件      | 导入                | 用途                                |
| ----------- | --------------------- | -------------------------------------- |
| HyperLogLog | `plugins/hyperloglog` | 流上的基数估计      |
| Hot         | `plugins/samber/hot`  | 内存缓存集成          |
| PSI         | `plugins/samber/psi`  | 饥饿通知器 / 压力指标 |

## 插件设计规范

所有插件遵循相同模式：

1. 导入插件包
2. 在 `Pipe` 链中使用插件提供的算子
3. 插件算子返回 `func(Observable[T]) Observable[R]` — 标准算子签名
4. 无全局状态 — 每个算子实例独立

插件在各自的包目录中单独记录。查看 `pkg.go.dev/github.com/samber/ro/plugins/...` 获取 API 详情。
