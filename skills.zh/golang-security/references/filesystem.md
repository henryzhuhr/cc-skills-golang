# 文件系统安全规则

文件系统漏洞可能导致未经授权的文件访问、数据泄露和拒绝服务攻击。

**规则：**

1. 文件路径必须针对遍历攻击（`../`）进行清理。
2. 应使用 `os.Root` 进行作用域文件访问（Go 1.24+）。
3. Zip 解压必须检查 ZipSlip 路径遍历。
4. 临时文件必须使用 `os.CreateTemp`——绝不要使用可预测的名称。
5. 文件权限必须具有足够的限制性（密钥使用 0600，目录使用 0750）。

---

## 目录遍历 — High

`../../etc/passwd` 等路径访问目标目录之外的文件。

**错误：**

```go
filepath := filepath.Join("/var/www", filename) // DON'T
http.ServeFile(w, r, filepath)
```

**正确（Go 1.24+）— 使用 `os.Root` 进行安全的目录访问限制：**

```go
root, err := os.OpenRoot("/var/www")
if err != nil { return err }
defer root.Close()
f, err := root.Open(filename) // cannot escape root directory
```

`os.Root` 在操作系统级别防止路径遍历——不需要手动路径验证。所有操作（`Open`、`Create`、`Stat`、`OpenFile` 等）都被限制在根目录内。解析到根目录之外的符号链接会被拒绝。

**正确（Go 1.24 之前的回退方案）：**

```go
fullPath := filepath.Join(baseDir, filename)
if !strings.HasPrefix(filepath.Clean(fullPath), filepath.Clean(baseDir)) {
    return errors.New("access denied")
}
```

---

## Zip 归档路径遍历 — High

恶意的 zip 文件可以逃逸出提取目录。

**错误：**

```go
for _, file := range reader.File {
    path := filepath.Join(dest, file.Name) // DON'T: No validation
    file.Create(path)
}
```

**正确（Go 1.24+）— 使用 `os.Root` 限制提取范围：**

```go
root, err := os.OpenRoot(dest)
if err != nil { return err }
defer root.Close()
for _, file := range reader.File {
    f, err := root.OpenFile(file.Name, os.O_CREATE|os.O_WRONLY, 0644)
    if err != nil { return err } // rejects paths escaping root
    // ... copy contents ...
    f.Close()
}
```

**正确（Go 1.24 之前的回退方案）：**

```go
for _, file := range reader.File {
    if strings.Contains(file.Name, "..") || strings.HasPrefix(file.Name, "/") {
        return errors.New("invalid path")
    }
    targetPath := filepath.Join(dest, file.Name)
    if !strings.HasPrefix(filepath.Clean(targetPath), filepath.Clean(dest)) {
        return errors.New("path traversal attempt")
    }
}
```

---

## 解压缩炸弹 — Medium

小型压缩文件可以扩展到 GB 级别。

**错误：**

```go
gr, _ := gzip.NewReader(f)
out, _ := os.Create(dst)
io.Copy(out, gr) // DON'T: No size limits
```

**正确：**

```go
const maxDecompressedSize = 100 * 1024 * 1024 // 100MB limit

type limitedReader struct {
    r    io.Reader
    read int64
}

func (l *limitedReader) Read(p []byte) (int, error) {
    if l.read >= maxDecompressedSize {
        return 0, io.EOF
    }
    n, err := l.r.Read(p)
    l.read += int64(n)
    return n, err
}

lr := &limitedReader{r: gr}
io.Copy(out, lr)
```

---

## 不安全的临时文件创建 — Medium

创建临时文件时没有适当的权限。

**错误：**

```go
f, _ := os.Create("/tmp/myapp.temp") // DON'T: Predictable name
f.WriteString(data)
```

**正确：**

```go
f, err := os.CreateTemp("", "myapp.*")
defer os.Remove(f.Name())
f.Chmod(0600) // Restrictive permissions
```

---

## 不安全的文件权限 — Medium

使用过度的权限打开文件。

**错误：**

```go
f, _ := os.OpenFile("config.json", os.O_CREATE, 0644) // DON'T: World-readable
```

**正确：**

```go
f, _ := os.OpenFile("config.json", os.O_CREATE, 0600) // OK: Owner only
```

---

## 不安全的 mkdir — Low

创建目录时使用过于宽松的权限。

**错误：**

```go
os.MkdirAll("/var/myapp/cache", 0777) // DON'T: World-writable
```

**正确：**

```go
os.MkdirAll("/var/myapp/cache", 0750) // OK: Group-writable
```

---

## 不安全的文件写入权限 — Medium

使用不适当的权限打开文件进行写入。

**错误：**

```go
os.OpenFile("app.log", os.O_CREATE, 0666) // DON'T: World-writable
```

**正确：**

```go
os.OpenFile("app.log", os.O_CREATE|os.O_APPEND, 0640) // OK
```

---

## 被污染的文件读取 — High

基于未验证的输入读取文件。

**错误：**

```go
func readFile(filename string) ([]byte, error) {
    return os.ReadFile(filename) // DON'T: No validation
}
```

**正确（Go 1.24+）：**

```go
const allowedDir = "/var/www/public/"

func readFile(filename string) ([]byte, error) {
    root, err := os.OpenRoot(allowedDir)
    if err != nil { return nil, err }
    defer root.Close()
    f, err := root.Open(filename) // cannot escape root directory
    if err != nil { return nil, err }
    defer f.Close()
    return io.ReadAll(f)
}
```

**正确（Go 1.24 之前的回退方案）：**

```go
const allowedDir = "/var/www/public/"

func readFile(filename string) ([]byte, error) {
    if strings.Contains(filename, "..") {
        return nil, errors.New("invalid filename")
    }
    fullPath := filepath.Join(allowedDir, filename)
    if !strings.HasPrefix(filepath.Clean(fullPath), filepath.Clean(allowedDir)) {
        return nil, errors.New("access denied")
    }
    return os.ReadFile(fullPath)
}
```

---

## CWE 参考

- **CWE-22**：路径遍历（目录遍历）
- **CWE-409**：Zip 炸弹解压缩
- **CWE-379**：不安全的临时文件创建
- **CWE-732**：文件权限不正确
