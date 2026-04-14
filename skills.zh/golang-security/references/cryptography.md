# 加密安全规则

加密漏洞威胁敏感数据的机密性和完整性。

**规则：**

1. TLS 必须使用 1.2+。
2. 绝不将 DES、RC4、MD5 或 SHA1 用于安全目的。
3. SSH 主机密钥必须验证——绝不使用 `InsecureIgnoreHostKey`。
4. 密码必须使用 Argon2id（首选）或 bcrypt 哈希。
5. 安全关键的随机性必须使用 `crypto/rand`。

---

## 算法选择指南

为任务选择正确的算法——使用错误的原语（例如用 SHA256 处理密码）与使用已破坏的一样危险：

| 用例 | 推荐 | 避免 | 原因 |
| --- | --- | --- | --- |
| 对称加密 | AES-256-GCM、ChaCha20-Poly1305 | DES、3DES、AES-ECB、RC4 | ECB 暴露模式；DES/RC4 已被攻破 |
| 密码哈希 | Argon2id（首选）、bcrypt、scrypt | MD5、SHA-1、纯 SHA-256 | 快速哈希允许暴力破解；内存密集函数抵抗 GPU 攻击 |
| 消息认证 | HMAC-SHA256、Poly1305 | HMAC-MD5、HMAC-SHA1 | MD5/SHA1 有已知碰撞弱点 |
| 数字签名 | Ed25519、ECDSA P-256 | RSA-PKCS1v1.5 | PKCS1v1.5 有填充预言漏洞 |
| 密钥交换 | X25519、ECDH P-256 | 静态 RSA 密钥传输 | 前向保密需要临时密钥 |
| 随机生成 | `crypto/rand` | `math/rand` | `math/rand` 输出可预测 |
| TLS | TLS 1.2+（首选 1.3） | TLS 1.0、1.1、SSL | 旧版本有已知攻击（BEAST、POODLE） |

### 密钥大小要求

| 算法 | 最小密钥大小 | 推荐 |
| --------- | ------------------------ | ---------------- |
| RSA       | 2048 位 | 4096 位 |
| AES       | 128 位 | 256 位 |
| ECDSA     | P-256（128 位安全） | P-256 或 Ed25519 |

---

## 密钥轮换模式

密钥应定期轮换。使用信封加密，这样轮换密钥加密密钥（KEK）不需要重新加密所有数据：

```go
// 信封加密：使用 DEK 加密数据，使用 KEK 加密 DEK
func EnvelopeEncrypt(kek, plaintext []byte) (encryptedDEK, ciphertext []byte, err error) {
    // 1. 生成随机数据加密密钥
    dek := make([]byte, 32)
    if _, err := rand.Read(dek); err != nil {
        return nil, nil, err
    }

    // 2. 使用 DEK 加密数据
    ciphertext, err = EncryptAESGCM(dek, plaintext)
    if err != nil {
        return nil, nil, err
    }

    // 3. 使用 KEK 加密 DEK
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

轮换 KEK 时，只需重新加密 DEK（很小），不需要重新加密数据（可能很大）。

---

## 常见加密错误

### 错误 1：AES-ECB 暴露模式——High

ECB 独立加密每个块——相同的明文块产生相同的密文块，暴露数据结构：

```go
// 错误——ECB 模式在结构化数据中暴露模式
block, _ := aes.NewCipher(key)
// 直接使用 block.Encrypt = ECB 模式

// 正确——GCM 提供认证加密
aead, _ := cipher.NewGCM(block) // 随机化、认证
nonce := make([]byte, aead.NonceSize())
rand.Read(nonce)
ciphertext := aead.Seal(nonce, nonce, plaintext, nil)
```

### 错误 2：重用 nonce——Critical

AES-GCM 重用 nonce 完全破坏机密性和认证：

```go
// 错误——静态或重用 nonce
nonce := []byte("fixed_nonce!") // 对 GCM 来说是灾难性的

// 正确——每次加密使用随机 nonce
nonce := make([]byte, 12) // GCM 使用 96 位
rand.Read(nonce)
```

### 错误 3：对密钥进行非恒定时间比较——Medium

使用 `==` 比较密钥在第一个不同字节处短路，泄露时序信息。恒定时间比较模式参考 [网络/Web 安全——可观察时序](./network.md)，使用 `crypto/subtle`。

---

## 不安全的 TLS 配置——High

使用不安全的 TLS 配置可能使你的应用暴露于中间人攻击。

**错误：**

```go
transport := &http.Transport{
    TLSClientConfig: &tls.Config{
        InsecureSkipVerify: true, // 不要：跳过证书验证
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

## DES 加密——High

DES 在密码学上已被攻破。

**错误：**

```go
import "crypto/des"
block, _ := des.NewCipher(key) // 不要：已被攻破
```

**正确：**

```go
import "crypto/aes"
block, _ := aes.NewCipher(key)     // 可以：AES
cipher.NewGCM(block)              // 可以：GCM 用于认证
```

---

## 不安全的 SSH 主机密钥验证——High

**错误：**

```go
import "golang.org/x/crypto/ssh"
&ssh.ClientConfig{
    HostKeyCallback: ssh.InsecureIgnoreHostKey(), // 不要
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

## MD5 哈希——High

MD5 易发生碰撞，安全性弱。

**错误：**

```go
import "crypto/md5"
hash := md5.Sum([]byte(data)) // 不要：安全性弱
```

**正确：**

```go
// 密码哈希：
import "golang.org/x/crypto/argon2"
hash := argon2.IDKey([]byte(pw), salt, 3, 64*1024, 4, 32)

// 或 bcrypt（更简单的 API，无需盐管理）：
import "golang.org/x/crypto/bcrypt"
hash, _ := bcrypt.GenerateFromPassword([]byte(pw), bcrypt.DefaultCost)

// 通用哈希（非密码）：
import "crypto/sha256"
digest := sha256.Sum256(data)
```

---

## RC4 密码——High

RC4 在密码学上已被攻破。

**错误：**

```go
import "crypto/rc4"
cipher, _ := rc4.NewCipher(key) // 不要：已被攻破
```

**正确：**

```go
import "crypto/cipher"
import "crypto/aes"
aead, _ := cipher.NewGCM(block) // 可以：AES-GCM

// 或 ChaCha20：
import "golang.org/x/crypto/chacha20poly1305"
aead, _ := chacha20poly1305.New(key)
```

---

## SHA1 哈希——Medium

SHA1 提供的碰撞抵抗力不足。

**错误：**

```go
import "crypto/sha1"
hash := sha1.Sum(data) // 不要：安全性弱
```

**正确：**

```go
import "crypto/sha256"
hash := sha256.Sum256(data)
```

---

## 弱加密算法——Medium

**错误：**

```go
import "crypto/hmac"
import "crypto/md5"
mac := hmac.New(md5.New, key) // 不要：HMAC-MD5
```

**正确：**

```go
import "crypto/sha256"
mac := hmac.New(sha256.New, key)
```

---

## 密钥强度不足——Medium

小于 2048 位的 RSA 密钥强度不足。

**错误：**

```go
import "crypto/rsa"
key, _ := rsa.GenerateKey(rand.Reader, 1024) // 不要：太弱
```

**正确：**

```go
key, _ := rsa.GenerateKey(rand.Reader, 4096) // 可以：2048+ 位
```

---

## 弱随机数生成器——High

`math/rand` 可预测，绝不用于安全目的。

**错误：**

```go
import "math/rand"
bytes := make([]byte, 16)
rand.Read(bytes) // 不要：可预测
```

**正确：**

```go
import "crypto/rand"
_, err := rand.Read(bytes) // 可以：密码学安全
```

---

## 弱 TLS 版本——High

TLS 1.0 和 1.1 有已知漏洞。

**错误：**

```go
import "crypto/tls"
&tls.Config{MinVersion: tls.VersionTLS10} // 不要
```

**正确：**

```go
&tls.Config{MinVersion: tls.VersionTLS12} // 可以
```

---

## 密码哈希——High

不要对密码使用 MD5、SHA1 或单次迭代哈希。

**错误：**

```go
import "crypto/sha256"
hash := sha256.Sum256([]byte(password)) // 不要：太快
```

**正确：**

```go
// Argon2id（首选）——内存密集，抵抗 GPU 攻击：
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

- **CWE-327**：使用已损坏或有风险的加密算法
- **CWE-331**：熵不足
- **CWE-326**：加密强度不足
- **CWE-295**：证书验证不当
- **CWE-330**：使用不够随机的值
- **CWE-916**：使用计算 effort 不足的密码哈希
