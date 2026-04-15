# 高级类型参考

这些类型不如 Option/Result/Either 常用，但在特定场景中提供强大的抽象能力。

## 类型层次

```
同步                          异步
-----------                    ------------
IO[T]     (无错误)      →     Task[T]     (无错误)     → Future[T]
IOEither[T] (含错误)    →     TaskEither[T] (含错误)   → Future[T]
```

- **IO** 包装同步副作用计算
- **Task** 包装异步副作用计算（返回 Future）
- **Future** 表示稍后可用的值
- **Either** 变体添加错误处理能力

## Future[T] —— 异步值

表示可能尚未可用的值。类似于 JavaScript 的 Promise。

### 构造函数

```go
future := mo.NewFuture(func(resolve func(int), reject func(error)) {
    // 异步执行
    result, err := expensiveComputation()
    if err != nil {
        reject(err)
    } else {
        resolve(result)
    }
})
```

### 链式调用

```go
future.
    Then(func(v int) (int, error) {
        return v * 2, nil  // 成功时转换
    }).
    Catch(func(err error) (int, error) {
        return 0, err  // 处理错误
    }).
    Finally(func(v int, err error) (int, error) {
        // 始终执行，无论成功/失败
        log.Println("Done")
        return v, err
    })
```

### 收集结果

```go
value, err := future.Collect()    // 阻塞直到 resolve
result := future.Result()          // 阻塞，返回 Result[T]
either := future.Either()          // 阻塞，返回 Either[error, T]
```

### 取消

```go
future.Cancel()  // 终止 future 链
```

## IO[T] —— 同步副作用

包装执行副作用的函数。计算是惰性的——仅在调用 `Run()` 时执行。IO 不会失败。

### 按参数数量区分的变体

```go
// 无参数
io := mo.NewIO(func() string { return "hello" })
result := io.Run()  // "hello"

// 1 个参数
io1 := mo.NewIO1(func(name string) string { return "hello " + name })
result := io1.Run("Alice")  // "hello Alice"

// 2-5 个参数（IO2、IO3、IO4、IO5）
io2 := mo.NewIO2(func(a, b int) int { return a + b })
result := io2.Run(1, 2)  // 3
```

## IOEither[T] —— 含错误的同步副作用

与 IO 类似，但计算可能失败。回调必须返回 `Either[error, R]`，而非 `(R, error)`。

```go
io := mo.NewIOEither(func() mo.Either[error, string] {
    data, err := os.ReadFile("config.yaml")
    if err != nil {
        return mo.Left[error, string](err)
    }
    return mo.Right[error, string](string(data))
})

either := io.Run()  // Either[error, string]
```

### 按参数数量区分的变体

```go
// 1 个参数
io1 := mo.NewIOEither1(func(path string) mo.Either[error, string] {
    data, err := os.ReadFile(path)
    if err != nil {
        return mo.Left[error, string](err)
    }
    return mo.Right[error, string](string(data))
})
either := io1.Run("config.yaml")  // Either[error, string]

// IOEither2 到 IOEither5 遵循相同模式
```

## Task[T] —— 异步计算

惰性异步计算——`Run()` 调用包装的函数，返回 `*Future[T]`。不会失败。

```go
task := mo.NewTask(func() *mo.Future[int] {
    return mo.NewFuture(func(resolve func(int), reject func(error)) {
        time.Sleep(time.Second)
        resolve(42)
    })
})

future := task.Run()           // 执行函数，返回 *Future[int]
value, err := future.Collect() // 阻塞直到完成
```

注意：`NewTask` 接受 `func() *Future[R]`——它包装一个产生 Future 的函数用于惰性执行。

### 从 IO 转换

```go
io := mo.NewIO(func() int { return 42 })
task := mo.NewTaskFromIO(io)  // 将 IO 包装为异步 Task
```

### 按参数数量区分的变体

```go
task1 := mo.NewTask1(func(n int) *mo.Future[int] {
    return mo.NewFuture(func(resolve func(int), reject func(error)) {
        resolve(n * 2)
    })
})
future := task1.Run(21)  // *Future[int]，解析为 42
```

## TaskEither[T] —— 含错误的异步计算

与 Task 类似，但计算可能失败。将 Task 语义与错误处理结合。

```go
te := mo.NewTaskEither(func() *mo.Future[string] {
    return mo.NewFuture(func(resolve func(string), reject func(error)) {
        resp, err := http.Get("https://api.example.com/data")
        if err != nil {
            reject(err)
            return
        }
        defer resp.Body.Close()
        body, err := io.ReadAll(resp.Body)
        if err != nil {
            reject(err)
            return
        }
        resolve(string(body))
    })
})
```

注意：与 `NewTask` 一样，`NewTaskEither` 接受 `func() *Future[R]`。区别在于返回类型上可用的方法——TaskEither 提供 `Match`、`OrElse`、`ToEither` 和 `ToTask`。

### 方法

```go
te.OrElse("fallback")                    // 阻塞，返回值或回退值
te.ToEither()                            // 阻塞，返回 Either[error, T]
te.ToTask("fallback")                    // 转换为 Task（出错时使用回退值）
te.Match(
    func(err error) mo.Either[error, string] { ... },  // 出错时
    func(v string) mo.Either[error, string] { ... },    // 成功时
)
```

## State[S, A] —— 有状态计算

表示通过一系列操作传递状态的计算。状态类型 S 在计算中流动，同时产生类型 A 的结果值。

### 构造函数

```go
// 状态计算：接收状态，返回 (结果, 新状态)
counter := mo.NewState(func(count int) (string, int) {
    return fmt.Sprintf("count=%d", count), count + 1
})

result, newState := counter.Run(0)  // ("count=0", 1)
```

### ReturnState —— 包装值而不修改状态

```go
state := mo.ReturnState[int, string]("hello")
result, s := state.Run(42)  // ("hello", 42) —— 状态不变
```

### 状态操作

```go
// Get —— 返回当前状态作为结果
getter := mo.NewState(func(s int) (int, int) { return s, s })

// Put —— 替换状态
putter := state.Put(100)
_, s := putter.Run(0)  // (_, 100)

// Modify —— 转换状态
modified := state.Modify(func(s int) int { return s * 2 })
_, s := modified.Run(5)  // (_, 10)
```

### 链式组合状态计算

State 对于在传递上下文的同时累积结果很有用：

```go
// 解析 token 同时跟踪位置
type ParseState struct {
    Input    string
    Position int
}

parseChar := mo.NewState(func(s ParseState) (byte, ParseState) {
    ch := s.Input[s.Position]
    return ch, ParseState{Input: s.Input, Position: s.Position + 1}
})
```

## 何时使用高级类型

| 类型 | 使用场景 |
| --- | --- |
| Future | 需要带链式调用的异步计算（Then/Catch/Finally） |
| IO | 希望延迟和组合同步副作用 |
| IOEither | 可能失败的延迟副作用 |
| Task | 延迟异步计算（惰性 Future） |
| TaskEither | 可能失败的延迟异步计算 |
| State | 在一系列纯计算中传递状态 |

大多数 Go 项目只需要 **Option**、**Result** 和 **Either**。当你构建函数式流水线或希望对副作用的执行时机进行显式控制时，高级类型才有价值。
