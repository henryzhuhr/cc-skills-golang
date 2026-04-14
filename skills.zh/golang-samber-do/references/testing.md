# 使用 samber/do 进行测试

## 容器克隆

克隆容器用于隔离测试：

```go
func TestUserService(t *testing.T) {
    // 通过克隆主容器创建测试容器
    testInjector := do.Clone(mainInjector)

    // 用 mock 覆盖
    mockDB := &MockDatabase{}
    do.OverrideValue(testInjector, mockDB)

    // 用 mock 依赖进行测试
    service := do.MustInvoke[UserService](testInjector)
    // ... 测试代码
}
```

## 可复用的测试辅助函数

```go
func SetupTestContainer(t *testing.T) do.Injector {
    injector := do.New()

    do.Provide(injector, func(i do.Injector) (Database, error) {
        return &MockDatabase{}, nil
    })

    return injector
}
```

## 快速参考

### 测试与覆盖

| 函数                             | 用途                          |
| -------------------------------- | ----------------------------- |
| `injector.Clone()`               | 克隆容器用于测试              |
| `injector.CloneWithOpts()`       | 带自定义选项克隆              |
| `do.Override[T]()`               | 替换服务（测试中使用）        |
| `do.OverrideNamed[T]()`          | 替换命名服务                  |
| `do.OverrideValue[T]()`          | 替换值服务                    |
| `do.OverrideNamedValue[T]()`     | 替换命名值                    |
| `do.OverrideTransient[T]()`      | 替换 transient factory        |
| `do.OverrideNamedTransient[T]()` | 替换命名 transient factory    |
