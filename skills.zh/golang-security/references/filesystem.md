# 文件系统安全规则

文件系统漏洞可导致未授权文件访问、数据泄露和拒绝服务攻击。

**规则：**

1. 文件路径必须清理以防止遍历（`../`）。
2. 作用域文件访问应使用 `os.Root`（Go 1.24+）。
3. Zip 解压必须检查 ZipSlip 路径遍历。
4. 临时文件必须使用 `os.CreateTemp`——绝不使用可预测的名称。
5. 文件权限必须严格（密钥使用 0600，目录使用 0750）。

---

## 目录遍历——High

`../../etc/passwd` 等路径访问预期目录之外的文件。

**错误：**

```go
filepath := filepath.Join("/var/www", filename) // 不要
http.ServeFile(w, r, filepath)
```

**正确（Go 1.24+）——使用 `os.Root` 进行安全的作用域目录访问：**

```go
root, err := os.OpenRoot("/var/www")
if err != nil { return err }
defer root.Close()
f, err := root.Open(filename) // 无法逃逸根目录
```

`os.Root` 在操作系统层面防止路径遍历——无需手动路径验证。所有操作（`Open`、`Create`、`Stat`、`OpenFile` 等）都限定在根目录内。解析到根目录之外的符号链接会被拒绝。

**正确（Go 1.24 之前的回退方案）：**

```go
fullPath := filepath.Join(baseDir, filename)
if !strings.HasPrefix(filepath.Clean(fullPath), filepath.Clean(baseDir)) {
    return errors.New("access denied")
}
```

---

## Zip 存档路径遍历——High

恶意 zip 文件可以逃逸解压目录。

**错误：**

```go
for _, file := range reader.File {
    path := filepath.Join(dest, file.Name) // 不要：无验证
    file.Create(path)
}
```

**正确（Go 1.24+）——使用 `os.Root` 限定解压范围：**

```go
root, err := os.OpenRoot(dest)
if err != nil { return err }
defer root.Close()
for _, file := range reader.File {
    f, err := root.OpenFile(file.Name, os.O_CREATE|os.O_WRONLY, 0644)
    if err != nil { return err } // 拒绝逃逸根目录的路径
    // ... 复制内容 ...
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

## 解压炸弹——Medium

小型压缩文件可膨胀至 GB 级别。

**错误：**

```go
gr, _ := gzip.NewReader(f)
out, _ := os.Create(dst)
io.Copy(out, gr) // 不要：无大小限制
```

**正确：**

```go
const maxDecompressedSize = 100 * 1024 * 1024 // 100MB 限制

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

## 不安全的临时文件创建——Medium

创建临时文件时未设置适当权限。

**错误：**

```go
f, _ := os.Create("/tmp/myapp.temp") // 不要：可预测的名称
f.WriteString(data)
```

**正确：**

```go
f, err := os.CreateTemp("", "myapp.*")
defer os.Remove(f.Name())
f.Chmod(0600) // 限制性权限
```

---

## 不安全的文件权限——Medium

打开文件时使用过多权限。

**错误：**

```go
f, _ := os.OpenFile("config.json", os.O_CREATE, 0644) // 不要：全局可读
```

**正确：**

```go
f, _ := os.OpenFile("config.json", os.O_CREATE, 0600) // 可以：仅所有者
```

---

## 不安全的 mkdir——Low

创建目录时使用过于宽松的权限。

**错误：**

```go
os.MkdirAll("/var/myapp/cache", 0777) // 不要：全局可写
```

**正确：**

```go
os.MkdirAll("/var/myapp/cache", 0750) // 可以：组可写
```

---

## 不安全的文件写入权限——Medium

打开文件进行写入时使用不适当的权限。

**错误：**

```go
os.OpenFile("app.log", os.O_CREATE, 0666) // 不要：全局可写
```

**正确：**

```go
os.OpenFile("app.log", os.O_CREATE|os.O_APPEND, 0640) // 可以
```

---

## 被污染的文件读取——High

基于未验证输入读取文件。

**错误：**

```go
func readFile(filename string) ([]byte, error) {
    return os.ReadFile(filename) // 不要：无验证
}
```

**正确（Go 1.24+）：**

```go
const allowedDir = "/var/www/public/"

func readFile(filename string) ([]byte, error) {
    root, err := os.OpenRoot(allowedDir)
    if err != nil { return nil, err }
    defer root.Close()
    f, err := root.Open(filename) // 无法逃逸根目录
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
- **CWE-409**：Zip 炸弹解压
- **CWE-379**：不安全的临时文件创建
- **CWE-732**：文件权限不正确
