# 注入安全规则

注入漏洞允许攻击者执行任意代码、查询或命令。

**规则：**

1. SQL 查询必须使用参数化占位符——绝不拼接用户输入。
2. 命令执行必须使用 `exec.Command` 配合独立参数——绝不使用 shell 插值。
3. HTML 输出必须使用 `html/template` 进行自动转义。
4. SSRF：出站 URL 必须针对白名单进行验证。

---

## SQL 注入——Critical

通过拼接用户输入构建 SQL 查询。始终使用带占位符的预编译语句。

**错误：**

```go
query := fmt.Sprintf("SELECT * FROM users WHERE name = '%s'", input)
query := "SELECT * FROM users WHERE id = " + id
query := "DELETE FROM orders WHERE id = " + strconv.Itoa(orderID) // 安全但不一致——各处都使用占位符
```

**正确：**

```go
// 占位符语法因驱动而异：$1（pgx/lib/pq）、?（MySQL/SQLite）
db.QueryRow("SELECT * FROM users WHERE name = $1", input)
db.Exec("DELETE FROM orders WHERE id = $1", orderID)
```

### 动态 IN 子句

绝不通过拼接用户字符串构建 `IN (...)`。生成编号占位符。

**错误：**

```go
query := fmt.Sprintf("SELECT * FROM users WHERE id IN (%s)", strings.Join(ids, ","))
```

**正确：**

```go
// 构建占位符：$1, $2, $3, ...
placeholders := make([]string, len(ids))
args := make([]any, len(ids))
for i, id := range ids {
    placeholders[i] = fmt.Sprintf("$%d", i+1)
    args[i] = id
}
query := fmt.Sprintf("SELECT * FROM users WHERE id IN (%s)", strings.Join(placeholders, ","))
rows, err := db.Query(query, args...)
```

使用 `sqlx`：

```go
query, args, err := sqlx.In("SELECT * FROM users WHERE id IN (?)", ids)
query = db.Rebind(query) // 将 ? 转换为 $1,$2,... 用于 postgres
rows, err := db.Query(query, args...)
```

### 动态列名和 ORDER BY

占位符仅适用于**值**，不适用于标识符（表/列名）或 SQL 关键字。显式白名单标识符。

**错误：**

```go
query := fmt.Sprintf("SELECT * FROM users ORDER BY %s", sortCol) // SQL 注入
```

**正确：**

```go
allowed := map[string]string{
    "name": "name", "created": "created_at", "email": "email",
}
col, ok := allowed[sortCol]
if !ok {
    col = "created_at"
}
query := fmt.Sprintf("SELECT * FROM users ORDER BY %s", col) // 安全：col 来自白名单
```

### 动态 WHERE 过滤器

增量构建查询；参数化每个用户提供的值。

```go
var conditions []string
var args []any
idx := 1

if name != "" {
    conditions = append(conditions, fmt.Sprintf("name = $%d", idx))
    args = append(args, name)
    idx++
}
if minAge > 0 {
    conditions = append(conditions, fmt.Sprintf("age >= $%d", idx))
    args = append(args, minAge)
    idx++
}

query := "SELECT * FROM users"
if len(conditions) > 0 {
    query += " WHERE " + strings.Join(conditions, " AND ")
}
rows, err := db.Query(query, args...)
```

### 优先使用 `sqlx` 或 `pgx` 而非原始 `database/sql`

`sqlx` 和 `pgx` 等库提供更安全的体验（命名参数、`IN` 子句展开、结构体扫描），同时底层仍使用预编译语句。它们减少了对复杂查询回退到字符串拼接的诱惑。

---

## XPath 注入——High

XPath 注入允许操作 XML 数据查询。

**错误：**

```go
xpathQuery := "//user[@username='" + username + "']" // 存在漏洞
```

**正确：**

```go
// 使用数字 ID
xpathQuery := fmt.Sprintf("//user[@id='%d']", userID)

// 或不使用 XPath 解析 XML
```

---

## 代码注入——Critical

从未经验证的用户输入生成代码。

**错误：**

```go
template := "func handle" + resourceName + "() {...}" // 不要
```

**正确：**

```go
// 验证资源名是否匹配白名单
if !allowedResources[resourceName] {
    return errors.New("invalid resource")
}
// 使用预定义的模板
```

---

## 命令注入——Critical

将未验证的输入传递给 shell 命令。

**错误：**

```go
cmd := exec.Command("sh", "-c", "rm -f /tmp/"+filename) // 不要
```

**正确：**

```go
cmd := exec.Command("rm", "-f", filepath.Join("/tmp", filename))

// 更好：验证文件名
if filepath.Base(filename) != filename {
    return errors.New("invalid filename")
}
```

---

## 模板注入——High

在模板中使用不受信任的输入。

**错误：**

```go
data := r.URL.Query().Get("user") // 不受信任的输入
t.Execute(w, data)
```

**正确：**

```go
// 验证输入
user := strings.TrimSpace(r.URL.Query().Get("user"))
if !allowedRoles[role] {
    role = "user"
}
t.Execute(w, data)
```

---

## 跨站脚本（XSS）——High

XSS 允许攻击者执行恶意脚本。

**错误：**

```go
w.Write([]byte(fmt.Sprintf("<div>%s</div>", data))) // 不要
```

**正确：**

```go
import "html/template"
t := template.Must(template.New("safe").Parse("<div>{{.}}</div>"))
t.Execute(w, data) // 自动转义
```

---

## HTML 标签注入——High

通过未验证输入注入 HTML 标签。

**错误：**

```go
fmt.Fprintf(w, "<div>Welcome, %s!</div>", input) // 不要
```

**正确：**

```go
import "html"
escaped := html.EscapeString(input)
fmt.Fprintf(w, "<div>Welcome, %s!</div>", escaped)
```

---

## 服务端请求伪造（SSRF）——High

迫使服务器向非预期的端点发出请求。

**错误：**

```go
url := r.URL.Query().Get("url")
resp, _ := http.Get(url) // 不要：无验证
```

**正确：**

```go
u, err := url.Parse(targetURL)
// 阻止非 HTTP/S 协议
if u.Scheme != "http" && u.Scheme != "https" {
    return errors.New("invalid scheme")
}
// 阻止内部主机
if isInternalIP(u.Hostname()) {
    return errors.New("internal host not allowed")
}
// 阻止元数据端点
if strings.Contains(u.Hostname(), "metadata.") {
    return errors.New("metadata endpoint blocked")
}
```

---

## 不安全的反序列化——Critical

反序列化不受信任的输入可导致远程代码执行。

**错误：**

```go
dec := gob.NewDecoder(r.Body) // 不要：gob 可执行代码
var user interface{}
dec.Decode(&user)
```

**正确：**

```go
import "encoding/json"
dec := json.NewDecoder(r.Body)
var user User
dec.Decode(&user) // JSON 不执行代码
// 验证字段
```

---

## CWE 参考

- **CWE-78**：OS 命令注入
- **CWE-89**：SQL 注入
- **CWE-94**：代码注入
- **CWE-79**：跨站脚本（XSS）
- **CWE-918**：服务端请求伪造（SSRF）
- **CWE-502**：不受信任数据的反序列化
- **CWE-20**：输入验证不当
