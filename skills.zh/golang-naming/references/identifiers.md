# 变量、布尔值、Receiver 与缩略词

## 变量

名称长度 SHOULD 与**作用域大小成正比**。小作用域用短名称，大作用域用更具描述性的名称。

```go
// Small scope (1-7 lines): short names are fine
for i, v := range items {
    result = append(result, v.Name)
}

// Medium scope: moderately descriptive
userCount := len(users)

// Large scope / package-level: explicit and clear
var defaultHTTPTransport = &http.Transport{
    MaxIdleConns: 100,
}
```

常见的单字母约定：

| 字母 | 含义 |
| --- | --- |
| `i`, `j`, `k` | 循环索引 |
| `n` | 计数或长度 |
| `v` | 值（在 range 循环中） |
| `k` | 键（在 map range 中） |
| `r` | `io.Reader` |
| `w` | `io.Writer` |
| `b` | `[]byte` 或 buffer |
| `s` | String |
| `t` | `*testing.T` |
| `ctx` | `context.Context` |
| `err` | Error |

### 避免把类型写进名称

名称应该描述值代表什么，而不是它的类型。

```go
// Good
users := getUsers()
count := len(items)

// Bad
userSlice := getUsers()
countInt := len(items)
nameString := "hello"
```

### 避免在上下文中重复

省略那些在函数、方法或类型外层上下文中已经很明确的词。

```go
// Good — "user" is clear from the method receiver
func (u *UserService) Create(name string) error { ... }

// Bad — "user" is redundant
func (u *UserService) CreateUser(userName string) error { ... }
```

### 使用可预测的名称

同一个概念在整个代码库中 MUST 始终使用同一个名字。如果一个用户在某个函数里叫 `user`，它在别处就不应变成 `account`、`person` 或 `u`。一致性让代码更容易搜索，也能减少认知负担。

```go
// Good — same concept, same name everywhere
func CreateUser(user *User) error { ... }
func UpdateUser(user *User) error { ... }
func DeleteUser(userID string) error { ... }

// Bad — same concept, different names
func CreateUser(user *User) error { ... }
func UpdateAccount(acct *User) error { ... }   // why "acct"? it's a User
func RemovePerson(id string) error { ... }      // why "person"? why "remove"?
```

这条规则适用于变量、参数、函数和字段。为每个领域概念选定一个名称并坚持使用：`order` 不要有时写成 `order`、有时写成 `purchase`；`userID` 不要一会儿是 `userID`，一会儿是 `uid`，一会儿又变成 `userId`。

### 参数

参数在调用点同时承担文档作用。当类型本身足够有描述性时，参数名可以短一些；当类型含义模糊时，使用更长的名称来说明意图。

```go
// Good — type is descriptive, short name is fine
func AfterFunc(d Duration, f func()) *Timer
func Escape(w io.Writer, s []byte)

// Good — type is ambiguous (int64, string), longer name documents meaning
func Unix(sec, nsec int64) Time
func HasPrefix(s, prefix string) bool

// Bad — ambiguous type with cryptic name
func Unix(a, b int64) Time          // what are a and b?
func HasPrefix(a, b string) bool    // which is the prefix?
```

## 布尔值

布尔变量和字段 MUST 能自然地读成 true/false 问题。使用 `is`、`has`、`can`、`allow`、`should` 这样的前缀。这条规则同时适用于**变量和 struct 字段**。

```go
// Good — struct fields use is/has prefix
type Client struct {
    isConnected  bool  // reads as "client is connected"
    hasPermission bool // reads as "client has permission"
}

// Good — variables
isReady := true
hasPermission := user.CanEdit(doc)

// Bad — bare adjective is ambiguous
type Client struct {
    connected  bool   // could be confused with a connection object
    permission bool   // noun, not a question
}
```

对于导出的布尔方法，前缀会成为方法名的一部分：`IsValid()`、`HasPrefix()`、`CanRetry()`。非导出字段也要保留这个前缀：`isConnected` 字段对应 `IsConnected()` 方法。

## Receivers

Receiver MUST 是类型名的**1-2 个字母缩写**。同一类型的所有方法都要使用相同的 receiver 名称。

```go
// Good — short, consistent
func (s *Server) Start() error      { ... }
func (s *Server) Stop() error       { ... }
func (s *Server) Handle(r *Request) { ... }

// Bad — too long
func (server *Server) Start() error { ... }

// Bad — inconsistent names across methods
func (s *Server) Start() error      { ... }
func (srv *Server) Stop() error     { ... }

// Bad — NEVER use "this" or "self"
func (this *Server) Handle(r *Request) { ... }
```

## 缩略词与首字母词

缩略词 MUST **全大写或全小写**，绝不能混合大小写。这样才能在 MixedCaps 名称中保持可读性。

```go
// Good
URL           // all caps
url           // all lower
HTTPServer    // HTTP is all caps
xmlParser     // xml is all lower
userID        // ID is all caps
newHTTPSURL   // both HTTPS and URL all caps

// Bad
Url           // mixed case acronym
HttpServer    // mixed case
userId        // mixed case for ID
```

当导出一个小写缩略词时，要把整个缩略词都改成大写：`url` → `URL`，`grpc` → `GRPC`，`ios` → `IOS`。
