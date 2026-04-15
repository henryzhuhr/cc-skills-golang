# Go 中的领域驱动设计（DDD）

## 何时使用

当业务领域足够复杂，需要让代码结构映射业务模型时，就应用 DDD - 通常是 5K+ 行的服务、多个限界上下文，或者富业务规则场景。不要用于简单 CRUD 应用或 CLI 工具。

## 基本构件

| 概念 | Go 映射 | 用途 |
| --- | --- | --- |
| **实体** | 带有身份字段的结构体 | 具有唯一 ID、可变状态和生命周期 |
| **值对象** | 不可变结构体，按值比较 | 没有身份 - 表示度量、数量或描述 |
| **聚合** | 实体 + 子实体/值对象 | 一致性边界 - 所有修改都通过根对象进行 |
| **仓储** | 领域中的接口，基础设施中的实现 | 聚合的持久化抽象 |
| **领域服务** | 领域包中的函数或结构体 | 跨多个聚合的逻辑 |
| **领域事件** | 描述某个已发生事实的结构体 | 解耦限界上下文 |

## 项目结构

按**限界上下文**组织，把领域、应用和适配器纵向分组。这种方式可横向扩展到多个上下文，并清晰体现所有权。

```
order-service/
├── cmd/
│   └── server/
│       └── main.go                  # Wiring only
├── internal/
│   ├── order/                       # Bounded context: Order
│   │   ├── domain/
│   │   │   ├── order.go             # Order aggregate root
│   │   │   ├── item.go              # OrderItem entity
│   │   │   ├── status.go            # OrderStatus enum
│   │   │   ├── repository.go        # OrderRepository interface
│   │   │   └── events.go            # OrderPlaced, OrderShipped events
│   │   ├── application/
│   │   │   ├── place_order.go       # PlaceOrderHandler (command)
│   │   │   └── get_order.go         # GetOrderHandler (query)
│   │   └── adapters/
│   │       ├── persistence/
│   │       │   └── postgres.go      # OrderRepository implementation
│   │       └── http/
│   │           └── handler.go       # HTTP transport
│   ├── billing/                     # Bounded context: Billing (another example)
│   │   ├── domain/
│   │   ├── application/
│   │   └── adapters/
│   ├── shared/
│   │   └── money.go                 # Value object reused across contexts
│   └── events/
│       └── publisher.go             # Shared event bus (infrastructure)
├── go.mod
└── go.sum
```

**关键原则：**

- 按**纵向**组织每个限界上下文（领域 → 应用 → 适配器），而不是按技术角色分组
- 使用 `adapters/` 而不是 `infrastructure/`，以明确体现 Hexagonal Architecture
- 让跨上下文边界显式化（参见下方 **限界上下文** 章节）
- 将共享基础设施（事件总线、日志）放在 `internal/{shared}/` 或 `internal/events/`

## 代码示例

### 值对象 - Money

```go
// internal/domain/shared/money.go
package shared

type Money struct {
    amount   int64  // cents — avoids float precision issues
    currency string
}

func NewMoney(amount int64, currency string) (Money, error) {
    if currency == "" {
        return Money{}, errors.New("currency is required")
    }
    return Money{amount: amount, currency: currency}, nil
}

func (m Money) Add(other Money) (Money, error) {
    if m.currency != other.currency {
        return Money{}, fmt.Errorf("cannot add %s to %s", other.currency, m.currency)
    }
    return Money{amount: m.amount + other.amount, currency: m.currency}, nil
}
```

### 聚合根 - Order

```go
// internal/domain/order/order.go
package order

type Order struct {
    id     string
    items  []Item
    status Status
    total  shared.Money
}

func NewOrder(id string) *Order {
    return &Order{id: id, status: StatusDraft}
}

// All mutations go through the aggregate root
func (o *Order) AddItem(item Item) error {
    if o.status != StatusDraft {
        return ErrOrderNotEditable
    }
    o.items = append(o.items, item)
    return o.recalculateTotal()
}

func (o *Order) Place() (OrderPlaced, error) {
    if len(o.items) == 0 {
        return OrderPlaced{}, ErrEmptyOrder
    }
    o.status = StatusPlaced
    return OrderPlaced{OrderID: o.id, Total: o.total}, nil
}
```

### 仓储接口 - 定义在领域中

```go
// internal/order/domain/repository.go
package domain

type Repository interface {
    Save(ctx context.Context, order *Order) error
    FindByID(ctx context.Context, id string) (*Order, error)
}
```

实现位于 `internal/order/adapters/persistence/postgres.go` 中，并依赖领域层 - 绝不能反过来。

### 应用服务 - 编排一个用例

```go
// internal/order/application/place_order.go
package application

import (
    "context"
    "fmt"

    "myapp/internal/order/domain"
)

type PlaceOrderHandler struct {
    orders domain.Repository
    events EventPublisher
}

func (h *PlaceOrderHandler) Handle(ctx context.Context, cmd PlaceOrderCommand) error {
    order, err := h.orders.FindByID(ctx, cmd.OrderID)
    if err != nil {
        return fmt.Errorf("finding order: %w", err)
    }

    evt, err := order.Place()
    if err != nil {
        return fmt.Errorf("placing order: %w", err)
    }

    if err := h.orders.Save(ctx, order); err != nil {
        return fmt.Errorf("saving order: %w", err)
    }

    return h.events.Publish(ctx, evt)
}
```

## 限界上下文

每个限界上下文都映射为 `internal/` 下的顶级包，并且拥有自己的 domain、application 和 adapters。上下文之间应通过领域事件或显式的防腐层进行通信 - 绝不能直接导入彼此的内部类型。

**防腐层示例：** 如果 `billing/` 需要消费 `order.OrderPlaced` 事件，就将它转换为 billing 专用类型：

```go
// internal/billing/adapters/events/order_events.go
package events

import (
    "myapp/internal/events"
    "myapp/internal/billing/domain"
)

type OrderPlacedSubscriber struct {
    invoices domain.InvoiceRepository
}

// Receives order.OrderPlaced, translates to billing domain
func (s *OrderPlacedSubscriber) OnOrderPlaced(evt events.OrderPlaced) error {
    // Translate and create invoice
    return s.invoices.Create(evt.OrderID, evt.Total)
}
```

这可以防止 billing 依赖 order 的内部类型。

对于大型系统，每个上下文都可以是工作区（`go.work`）中的独立 Go 模块。请参见 `samber/cc-skills-golang@golang-project-layout` 技能了解 workspace 设置。

## Wiring

使用手动构造函数注入在 `cmd/server/main.go` 中组装依赖。→ 参见 `samber/cc-skills-golang@golang-dependency-injection` 技能，了解 DI 库替代方案。
