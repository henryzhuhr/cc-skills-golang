# testify/mock — 参考

通过 mock 接口来隔离被测单元。嵌入 `mock.Mock`，通过 `m.Called()` 实现方法，始终使用 `AssertExpectations(t)` 进行验证。

## 快速示例

```go
type MockSender struct { mock.Mock }

func (m *MockSender) Send(ctx context.Context, to string, msg Message) error {
    return m.Called(ctx, to, msg).Error(0)
}

func TestOrderService_Place(t *testing.T) {
    is := assert.New(t)
    m := new(MockSender)
    m.On("Send", mock.Anything, "buyer@example.com", mock.AnythingOfType("Message")).Return(nil)

    err := NewOrderService(m).Place(context.Background(), order)

    is.NoError(err)
    m.AssertExpectations(t)
}
```

## 定义 mock

```go
type NotificationSender interface {
    Send(ctx context.Context, to string, msg Message) error
    BatchSend(ctx context.Context, recipients []string, msg Message) (int, error)
}

type MockNotificationSender struct { mock.Mock }

func (m *MockNotificationSender) Send(ctx context.Context, to string, msg Message) error {
    return m.Called(ctx, to, msg).Error(0)
}

func (m *MockNotificationSender) BatchSend(ctx context.Context, recipients []string, msg Message) (int, error) {
    args := m.Called(ctx, recipients, msg)
    return args.Int(0), args.Error(1)
}
```

## 参数匹配器

```go
// mock.Anything — 匹配任意值
m.On("Send", mock.Anything, mock.Anything, mock.Anything).Return(nil)

// mock.AnythingOfType — 按类型名称匹配
m.On("Send", mock.Anything, mock.AnythingOfType("string"), mock.Anything).Return(nil)

// mock.MatchedBy — 自定义谓词函数
m.On("Send", mock.Anything, mock.MatchedBy(func(to string) bool {
    return strings.HasSuffix(to, "@example.com")
}), mock.Anything).Return(nil)
```

## 调用修饰器

```go
m.On("Send", mock.Anything, mock.Anything, mock.Anything).Return(nil).Once()     // 恰好调用 1 次
m.On("Send", mock.Anything, mock.Anything, mock.Anything).Return(nil).Times(3)   // 恰好调用 3 次
m.On("Send", mock.Anything, mock.Anything, mock.Anything).Return(nil).Maybe()    // 可选调用

// 副作用
m.On("Send", mock.Anything, mock.Anything, mock.Anything).
    Run(func(args mock.Arguments) {
        msg := args.Get(2).(Message)
        t.Logf("mock received: %s", msg.Subject)
    }).Return(nil)
```

## 每次调用返回不同值

```go
// 第一次调用返回错误，第二次成功（用于测试重试逻辑）
m.On("Send", mock.Anything, mock.Anything, mock.Anything).Return(errors.New("timeout")).Once()
m.On("Send", mock.Anything, mock.Anything, mock.Anything).Return(nil).Once()
```

## 移除期望

```go
call := m.On("Send", mock.Anything, mock.Anything, mock.Anything).Return(nil)
call.Unset()
m.On("Send", mock.Anything, mock.Anything, mock.Anything).Return(errors.New("fail"))
```

## 验证

```go
m.AssertExpectations(t)                                                          // 验证所有期望
m.AssertCalled(t, "Send", mock.Anything, "buyer@example.com", mock.Anything)     // 验证特定调用已发生
m.AssertNotCalled(t, "BatchSend", mock.Anything, mock.Anything, mock.Anything)   // 验证特定调用未发生
m.AssertNumberOfCalls(t, "Send", 2)                                              // 精确调用次数
```
