# 加密安全规则

加密漏洞威胁敏感数据的机密性和完整性。

**规则：**

1. TLS 必须使用 1.2+。
2. 绝不要将 DES、RC4、MD5 或 SHA1 用于安全目的。
3. SSH 主机密钥必须验证——绝不要使用 `InsecureIgnoreHostKey`。
4. 密码必须使用 Argon2id（首选）或 bcrypt 进行哈希。
5. 安全关键随机数必须使用 `crypto/rand`。

---

## 算法选择指南

为任务选择正确的算法——使用错误的原语（例如用 SHA256 存储密码）与使用已被破解的算法同样危险：

| 用途 | 推荐 | 避免 | 原因 |
| --- | --- | --- | --- |
| 对称加密 | AES-256-GCM、ChaCha20-Poly1305 | DES、3DES、AES-ECB、RC4 | ECB 暴露模式；DES/RC4 已被破解 |
| 密码哈希 | Argon2id（首选）、bcrypt、scrypt | MD5、SHA-1、裸 SHA-256 | 快速哈希支持暴力破解；内存密集型函数抵御 GPU 攻击 |
| 消息认证 | HMAC-SHA256、Poly1305 | HMAC-MD5、HMAC-SHA1 | MD5/SHA1 存在已知碰撞弱点 |
| 数字签名 | Ed25519、ECDSA P-256 | RSA-PKCS1v1.5 | PKCS1v1.5 存在填充预言漏洞 |
| 密钥交换 | X25519、ECDH P-256 | 静态 RSA 密钥传输 | 前向保密需要临时密钥 |
| 随机数生成 | `crypto/rand` | `math/rand` | `math/rand` 输出可预测 |
| TLS | TLS 1.2+（优先 1.3） | TLS 1.0、1.1、SSL | 旧版本存在已知攻击（BEAST、POODLE） |

### 密钥大小要求

| 算法 | 最小密钥大小 | 推荐 |
| --------- | ------------------------ | ---------------- |
| RSA       | 2048 位                | 4096 位        |
| AES       | 128 位                 | 256 位         |
| ECDSA     | P-256（128 位安全性） | P-256 或 Ed25519 |

---

## 密钥轮换模式

密钥应定期轮换。使用信封加密，这样轮换密钥加密密钥（KEK）不需要重新加密所有数据：

```go
// Envelope encryption: encrypt data with a DEK, encrypt DEK with KEK
func EnvelopeEncrypt(kek, plaintext []byte) (encryptedDEK, ciphertext []byte, err error) {
    // 1. Generate random Data Encryption Key
    dek := make([]byte, 32)
    if _, err := rand.Read(dek); err != nil {
        return nil, nil, err
    }

    // 2. Encrypt data with DEK
    ciphertext, err = EncryptAESGCM(dek, plaintext)
    if err != nil {
        return nil, nil, err
    }

    // 3. Encrypt DEK with KEK
    encryptedDEK, err = EncryptAESGCM(kek, dek)
    if err != nil {
        return nil, nil, err
    }

    return encryptedDEK, ciphertext, nil
}

func EnvelopeDecrypt(kek, encryptedDEK, ciphertext []byte) ([]byte, error) {
    dek, err := DecryptAESGCM(kek, encryptedDEK)
    if err != nil {
        return nil, err
    }
    return DecryptAESGCM(dek, ciphertext)
}

func EncryptAESGCM(key, plaintext []byte) ([]byte, error) {
    block, err := aes.NewCipher(key)
    if err != nil { return nil, err }
    aead, err := cipher.NewGCM(block)
    if err != nil { return nil, err }
    nonce := make([]byte, aead.NonceSize())
    if _, err := rand.Read(nonce); err != nil { return nil, err }
    return aead.Seal(nonce, nonce, plaintext, nil), nil
}

func DecryptAESGCM(key, ciphertext []byte) ([]byte, error) {
    block, err := aes.NewCipher(key)
    if err != nil { return nil, err }
    aead, err := cipher.NewGCM(block)
    if err != nil { return nil, err }
    nonceSize := aead.NonceSize()
    if len(ciphertext) < nonceSize {
        return nil, errors.New("ciphertext too short")
    }
    return aead.Open(nil, ciphertext[:nonceSize], ciphertext[nonceSize:], nil)
}
```

轮换 KEK 时，仅重新加密 DEK（较小），而非数据（可能很大）。

---

## 常见加密错误

### 错误 1：AES-ECB 暴露模式 — High

ECB 独立加密每个块——相同的明文块产生相同的密文块，暴露数据结构：

```go
// Bad — ECB mode reveals patterns in structured data
block, _ := aes.NewCipher(key)
// Using block.Encrypt directly = ECB mode

// Good — GCM provides authenticated encryption
aead, _ := cipher.NewGCM(block) // randomized, authenticated
nonce := make([]byte, aead.NonceSize())
rand.Read(nonce)
ciphertext := aead.Seal(nonce, nonce, plaintext, nil)
```

### 错误 2：重用 nonce — Critical

AES-GCM 的 nonce 重用完全破坏机密性和认证：

```go
// Bad — static or reused nonce
nonce := []byte("fixed_nonce!") // catastrophic with GCM

// Good — random nonce per encryption
nonce := make([]byte, 12) // 96-bit for GCM
rand.Read(nonce)
```

### 错误 3：密钥的非恒定时间比较 — Medium

使用 `==` 比较密钥在首个不同字节处短路，泄露时序信息。有关使用 `crypto/subtle` 的恒定时间比较模式，请参阅 [网络/Web 安全 — 可观察的时序](./network.md)。

---

## 不安全的 TLS 配置 — High

使用不安全的 TLS 配置可能使你的应用程序受到中间人攻击。

**错误：**

```go
transport := &http.Transport{
    TLSClientConfig: &tls.Config{
        InsecureSkipVerify: true, // DON'T: verify certificates
    },
}
```

**正确：**

```go
import "crypto/tls"

func secureConfig() *tls.Config {
    return &tls.Config{
        MinVersion:       tls.VersionTLS12,
        CurvePreferences: []tls.CurveID{tls.X25519, tls.CurveP256},
    }
}
```

---

## DES 加密 — High

DES 在密码学上已被破解。

**错误：**

```go
import "crypto/des"
block, _ := des.NewCipher(key) // DON'T: broken
```

**正确：**

```go
import "crypto/aes"
block, _ := aes.NewCipher(key)     // OK: AES
cipher.NewGCM(block)              // OK: GCM for auth
```

---

## 不安全的 SSH 主机密钥验证 — High

**错误：**

```go
import "golang.org/x/crypto/ssh"
&ssh.ClientConfig{
    HostKeyCallback: ssh.InsecureIgnoreHostKey(), // DON'T
}
```

**正确：**

```go
import "golang.org/x/crypto/ssh"
&ssh.ClientConfig{
    HostKeyCallback: ssh.FixedHostKey(publicKey),
}
```

---

## MD5 哈希 — High

MD5 容易产生碰撞，安全性较弱。

**错误：**

```go
import "crypto/md5"
hash := md5.Sum([]byte(data)) // DON'T: weak
```

**正确：**

```go
// For password hashing:
import "golang.org/x/crypto/argon2"
hash := argon2.IDKey([]byte(pw), salt, 3, 64*1024, 4, 32)

// Or bcrypt (simpler API, no salt management):
import "golang.org/x/crypto/bcrypt"
hash, _ := bcrypt.GenerateFromPassword([]byte(pw), bcrypt.DefaultCost)

// For general-purpose hashing (not passwords):
import "crypto/sha256"
digest := sha256.Sum256(data)
```

---

## RC4 密码 — High

RC4 在密码学上已被破解。

**错误：**

```go
import "crypto/rc4"
cipher, _ := rc4.NewCipher(key) // DON'T: broken
```

**正确：**

```go
import "crypto/cipher"
import "crypto/aes"
aead, _ := cipher.NewGCM(block) // OK: AES-GCM

// Or ChaCha20:
import "golang.org/x/crypto/chacha20poly1305"
aead, _ := chacha20poly1305.New(key)
```

---

## SHA1 哈希 — Medium

SHA1 提供的碰撞抵抗不足。

**错误：**

```go
import "crypto/sha1"
hash := sha1.Sum(data) // DON'T: weak
```

**正确：**

```go
import "crypto/sha256"
hash := sha256.Sum256(data)
```

---

## 弱加密算法 — Medium

**错误：**

```go
import "crypto/hmac"
import "crypto/md5"
mac := hmac.New(md5.New, key) // DON'T: HMAC-MD5
```

**正确：**

```go
import "crypto/sha256"
mac := hmac.New(sha256.New, key)
```

---

## 密钥强度不足 — Medium

小于 2048 位的 RSA 密钥强度不足。

**错误：**

```go
import "crypto/rsa"
key, _ := rsa.GenerateKey(rand.Reader, 1024) // DON'T: too weak
```

**正确：**

```go
key, _ := rsa.GenerateKey(rand.Reader, 4096) // OK: 2048+ bits
```

---

## 弱随机数生成器 — High

`math/rand` 可预测，绝不用于安全目的。

**错误：**

```go
import "math/rand"
bytes := make([]byte, 16)
rand.Read(bytes) // DON'T: predictable
```

**正确：**

```go
import "crypto/rand"
_, err := rand.Read(bytes) // OK: cryptographically secure
```

---

## 弱 TLS 版本 — High

TLS 1.0 和 1.1 存在已知漏洞。

**错误：**

```go
import "crypto/tls"
&tls.Config{MinVersion: tls.VersionTLS10} // DON'T
```

**正确：**

```go
&tls.Config{MinVersion: tls.VersionTLS12} // OK
```

---

## 密码哈希 — High

不要使用 MD5、SHA1 或单次迭代哈希存储密码。

**错误：**

```go
import "crypto/sha256"
hash := sha256.Sum256([]byte(password)) // DON'T: too fast
```

**正确：**

```go
// Argon2id（首选）— 内存密集型，抵御 GPU 攻击：
import "golang.org/x/crypto/argon2"
key := argon2.IDKey([]byte(password), salt, 3, 64*1024, 4, 32)

// 或 bcrypt（更简单的 API，广泛支持）：
import "golang.org/x/crypto/bcrypt"
hash, _ := bcrypt.GenerateFromPassword([]byte(pw), bcrypt.DefaultCost)

// 或 PBKDF2，600,000+ 次迭代：
import "golang.org/x/crypto/pbkdf2"
key := pbkdf2.Key([]byte(password), salt, 600000, 32, sha512.New)

// 或 scrypt：
import "golang.org/x/crypto/scrypt"
key := scrypt.Key([]byte(password), salt, 32768, 8, 1, 32)
```

---

## CWE 参考

- **CWE-327**：使用已破解或有风险的加密算法
- **CWE-331**：熵不足
- **CWE-326**：加密强度不足
- **CWE-295**：证书验证不当
- **CWE-330**：使用随机性不足的值
- **CWE-916**：使用计算强度不足的密码哈希
