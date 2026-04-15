# 内存安全规则

内存安全漏洞可能导致崩溃、数据损坏和安全泄露。

**规则：**

1. 必须在边界处检查整数溢出——绝不要信任未经验算的外部输入算术运算。
2. `unsafe` 绝不得用于应用程序代码——仅限经过严格审查的底层库使用。
3. 必须使用 `-race` 标志在 CI 中检测数据竞争。

---

## 整数溢出 — 高

整数溢出可能导致意外行为和崩溃。

**错误：**

```go
func allocateBuffer(rows, cols int) []byte {
    size := rows * cols  // 不要：可能溢出
    return make([]byte, size)
}
```

**正确：**

```go
import "math"

func safeMultiply(a, b int) (int, error) {
    if a == 0 || b == 0 {
        return 0, nil
    }
    if a > math.MaxInt64/b {
        return 0, errors.New("integer overflow")
    }
    result := a * b
    if result/b != a {
        return 0, errors.New("overflow detected")
    }
    return result, nil
}

func allocateBuffer(rows, cols int) ([]byte, error) {
    size, err := safeMultiply(rows, cols)
    if err != nil {
        return nil, err
    }
    const maxBufferSize = 100 * 1024 * 1024 // 100MB 限制
    if size > maxBufferSize {
        return nil, errors.New("buffer size exceeds limit")
    }
    return make([]byte, size), nil
}
```

---

## math/big.Rat 问题 — 低

如果分母无限制增长，Rat 可能消耗大量内存。

**错误：**

```go
import "math/big"

func unsafeFraction(operations int) *big.Rat {
    r := big.NewRat(1, 1)
    for i := 0; i < operations; i++ {
        r.Mul(r, big.NewRat(int64(i+1), int64(i+2)))  // 不要
    }
    return r  // 可能导致内存密集型
}
```

**正确：**

```go
const maxRatNumBits = 1000

func safeFraction(operations int) (*big.Rat, error) {
    r := big.NewRat(1, 1)
    for i := 0; i < operations; i++ {
        r.Mul(r, big.NewRat(int64(i+1), int64(i+2)))
        if r.Num().BitLen() > maxRatNumBits || r.Denom().BitLen() > maxRatNumBits {
            return nil, errors.New("fraction precision too large")
        }
    }
    return r, nil
}
```

---

## 内存别名漏洞 — 中

内存别名可能导致数据损坏和竞争条件。

**错误：**

```go
func reverseBytes(data []byte) {
    for i, j := 0, len(data)-1; i < j; i, j = i+1, j-1 {
        data[i], data[j] = data[j], data[i]  // 如果切片有别名则不要这样做
    }
}
```

**正确：**

```go
import "unsafe"

func checkOverlap(a, b []byte) bool {
    if len(a) == 0 || len(b) == 0 {
        return false
    }
    aStart := uintptr(unsafe.Pointer(&a[0]))
    aEnd := aStart + uintptr(len(a))
    bStart := uintptr(unsafe.Pointer(&b[0]))
    bEnd := bStart + uintptr(len(b))
    return aStart < bEnd && bStart < aEnd
}

func safeCopy(dest, src []byte) {
    if checkOverlap(dest, src) {
        temp := make([]byte, len(src))
        copy(temp, src)
        copy(dest, temp)
    } else {
        copy(dest, src)
    }
}
```

---

## unsafe 包的使用 — 高

unsafe 包绕过了 Go 的类型安全和内存安全。

**错误：**

```go
import "unsafe"

func UnsafeStringToBytes(s string) []byte {
    return (*[0x7fffffff]byte)(unsafe.Pointer(
        (*reflect.StringHeader)(unsafe.Pointer(&s)).Data,
    ))[:len(s):len(s)]  // 不要：存在内存损坏风险
}

func TypePun(value uint64) float64 {
    return *(*float64)(unsafe.Pointer(&value))  // 不要
}
```

**正确：**

```go
// 安全的字符串编码
func StringToBytes(s string) []byte {
    return []byte(s)
}
func BytesToString(b []byte) string {
    return string(b)
}

// 安全的类型转换
import "encoding/binary"
func Uint64ToFloat64(value uint64) float64 {
    buf := make([]byte, 8)
    binary.LittleEndian.PutUint64(buf, value)
    bits := binary.LittleEndian.Uint64(buf)
    return math.Float64frombits(bits)
}
```

---

## 数据竞争 — 高

Go 的竞争检测器是你的主要防御手段。

**错误：**

```go
type Counter struct {
    value int
}

func (c *Counter) Increment() {
    c.value++  // 不要：没有同步机制的数据竞争
}
```

**正确：**

```go
import "sync"

type Counter struct {
    value int
    mu    sync.Mutex
}

func (c *Counter) Increment() {
    c.mu.Lock()
    defer c.mu.Unlock()
    c.value++
}

// 或者简单场景使用原子操作
import "sync/atomic"
type AtomicCounter struct {
    value int64
}
func (c *AtomicCounter) Increment() {
    atomic.AddInt64(&c.value, 1)
}
```

## 始终运行竞争检测器

```bash
go test -race ./...
go build -race
```

---

## CWE 参考

- **CWE-190**：整数溢出或环绕
- **CWE-119**：边界内操作的不当限制
- **CWE-125**：越界读取
- **CWE-787**：越界写入
- **CWE-362**：竞争条件
- **CWE-367**：检查时使用-使用时（TOCTOU）
