# 架构模式

## 选择合适的架构层级

架构复杂度 MUST 与项目规模匹配 - 不要给小项目过度设计。启动新项目时，先问开发者偏好的架构：

| 项目规模 | 推荐方案 |
| --- | --- |
| 脚本 / 小型 CLI（<500 行） | 扁平的 `main.go` + 少量文件，不分层 |
| 中型服务（500-5K 行） | 简单分层：`handler/`、`service/`、`repository/` |
| 大型服务 / 单体（5K+ 行） | Clean Architecture、Hexagonal 或 DDD - 先询问团队 |

一个 100 行的 CLI 不需要领域层、端口与适配器，或者依赖注入框架。先保持简单，等复杂度真的需要时再重构。

## 保持领域纯净

领域逻辑 MUST 保持纯净 - 不能依赖框架或基础设施。领域层只包含业务逻辑和类型：

```go
// domain/order.go — pure business logic, no imports from infrastructure
package domain

type Order struct {
    ID     string
    Items  []Item
    Status OrderStatus
}

func (o *Order) AddItem(item Item) error {
    if o.Status != StatusDraft {
        return ErrOrderNotEditable
    }
    o.Items = append(o.Items, item)
    return nil
}
```

基础设施相关内容（数据库查询、HTTP 客户端、消息队列）应放在独立包中，并依赖领域层 - 绝不能反过来。

## 快速失败 - 在边界验证

输入 MUST 在系统边界处验证（HTTP handler、CLI 参数解析、消息消费者）。一旦数据进入领域层，就应信任它：

```go
// Handler layer — validate here
func (h *Handler) CreateOrder(w http.ResponseWriter, r *http.Request) {
    var req CreateOrderRequest
    if err := json.NewDecoder(r.Body).Decode(&req); err != nil {
        http.Error(w, "invalid JSON", http.StatusBadRequest)
        return
    }
    if req.UserID == "" {
        http.Error(w, "user_id is required", http.StatusBadRequest)
        return
    }
    if len(req.Items) == 0 {
        http.Error(w, "at least one item required", http.StatusBadRequest)
        return
    }

    // Domain layer trusts this data is valid
    order, err := h.service.CreateOrder(r.Context(), req.UserID, req.Items)
    // ...
}
```

不要在每一层都重复验证同样的数据 - 这会让代码臃肿，并违反 DRY。

## 让非法状态无法表示

使用 Go 的类型系统，让非法状态根本无法在代码中表达：

```go
// Bad — status is a raw string, anything goes
type Order struct {
    Status string // "pending"? "PENDING"? "active"? anything?
}

// Good — typed enum constrains the values
type OrderStatus int

const (
    OrderStatusUnknown   OrderStatus = iota // 0 = invalid
    OrderStatusDraft                        // 1
    OrderStatusConfirmed                    // 2
    OrderStatusShipped                      // 3
)

type Order struct {
    Status OrderStatus
}
```

```go
// Bad — email is a raw string, could be anything
func SendEmail(to string, body string) error { ... }

// Good — validated type enforces the constraint
type Email struct {
    address string // unexported: can only be created via constructor
}

func NewEmail(raw string) (Email, error) {
    if !isValidEmail(raw) {
        return Email{}, fmt.Errorf("invalid email: %s", raw)
    }
    return Email{address: raw}, nil
}
```

## 详细架构指南

对于值得采用正式架构的项目（通常 5K+ 行），请参见专门的指南：

- [Domain-Driven Design (DDD)](./ddd.md) - 聚合、值对象、限界上下文
- [Clean Architecture](./clean-architecture.md) - 用例、依赖规则、分层适配器
- [Hexagonal Architecture](./hexagonal-architecture.md) - 端口、适配器、领域核心隔离

## 12-Factor 应用原则

→ 参见 `samber/cc-skills-golang@golang-project-layout` 技能中的 12-Factor App 约定。

## 显式优于隐式

Go 偏好显式表达。代码应清楚表达意图，而不需要读者了解隐藏约定：

```go
// Bad — implicit behavior hidden in struct tags and reflection
type Config struct {
    Port int `default:"8080"`
}

// Good — explicit defaults visible in code
func NewConfig() Config {
    return Config{Port: 8080}
}
```

```go
// Bad — implicit dependency via global
func HandleRequest(w http.ResponseWriter, r *http.Request) {
    user := globalDB.FindUser(r.Context(), userID) // where does globalDB come from?
}

// Good — explicit dependency via injection
func (h *Handler) HandleRequest(w http.ResponseWriter, r *http.Request) {
    user := h.db.FindUser(r.Context(), userID) // clear: db is a field on Handler
}
```

→ 参见 `samber/cc-skills-golang@golang-project-layout` 技能，了解目录结构和布局模式。
