# Package、文件与 Import 别名

## Packages

Package 名 MUST **小写、单个单词**，不能有下划线，也不能使用 MixedCaps。它们应当简短、凝练，并能唤起职责含义。允许带数字（`oauth2`、`k8s`）。

```go
// Good
package json
package http
package tabwriter
package oauth2

// Bad
package httpServer    // no MixedCaps
package http_server   // no underscores
package util          // too generic
package common        // meaningless
package helpers       // what does it help with?
package base          // says nothing
package model         // too vague
```

绝不要使用 `util`、`helper`、`common`、`base`、`model` 这类泛化 package 名。它们无法表达职责，也容易导致 import 冲突。如果你下意识想写 `util`，通常说明这个函数应该属于一个更具体的 package。

Package 名 SHOULD 使用**单数**而不是复数，例如 `net/url` 而不是 `net/urls`，`go/token` 而不是 `go/tokens`。

### 目录名与 Package 名

目录名在可能的情况下 SHOULD **与 package 名一致**。多词目录使用**连字符**，但由于 package 名不能包含连字符，因此 package 名需要去掉它们。

```
// Good — directory matches package
httputil/          → package httputil
middleware/        → package middleware
auth/              → package auth

// Good — hyphenated directory, package drops hyphens
user-service/      → package userservice
rate-limit/        → package ratelimit
go-chi/            → package chi

// Good — special directories
cmd/api/           → package main       (cmd/ subdirectories are always main)
internal/auth/     → package auth       (internal/ restricts visibility)

// Bad
user_service/      → package user_service  (underscores in both)
UserService/       → package UserService   (no MixedCaps in directories)
myPackage/         → package mypackage     (directory has caps, package doesn't)
```

某些特殊目录在 Go toolchain 中有固定语义，因此不遵循普通命名规则：

- `cmd/` — 可执行入口点，每个子目录都是 `package main`
- `internal/` — 将导入可见性限制在父模块内
- `testdata/` — 被 Go 工具忽略
- `vendor/` — vendored dependencies

Package 名 SHOULD NOT 与导出名称重复。用户看到的是 `bufio.Reader`，而不是 `bufio.BufReader`。请从调用点来思考。

## 文件

文件名 MUST **全小写**，多个单词之间使用**下划线**分隔。

```
user_handler.go
string_converter.go
http_client_test.go
```

特殊后缀：

- `_test.go` — 测试文件（不会参与生产构建）
- `_linux.go`、`_amd64.go` — 特定 OS/架构 文件（build constraints）

## Import 别名

Import 别名 SHOULD 只在名称冲突时使用。确实需要别名时，请使用简短且有描述性的名称。

```go
// Good — no alias needed
import "github.com/go-chi/chi/v5"

// Good — alias resolves collision
import (
    "crypto/rand"
    mrand "math/rand"
)

// Good — conventional alias for generated code
import pb "myapp/proto/userpb"

// Bad — unnecessary alias
import f "fmt"
```
