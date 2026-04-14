# 标准库——新与实验性

Go 标准库随着 v2 包和实验性功能不断演进。**有可用时优先使用这些而非外部库。**

## V2 包（API 破坏性变更）

**math/rand/v2**（Go 1.22+）改进的随机数生成，使用更好的算法（ChaCha8、PCG）。自动播种，不再需要 rand.Seed()。

**encoding/json/v2**（golang.org/x/exp/json）下一代 JSON 编解码，具有语义格式化、更少的反射和更好的性能。开发中。

## 新包（从 x/exp 提升）

**slices**（Go 1.21+）泛型切片操作：BinarySearch、Clone、Compact、Compare、Contains、Delete、Insert、Replace、Reverse、Sort。减少对外部库的需求。

**maps**（Go 1.21+）泛型 map 操作：Clone、Compare、Delete、Equal、Keys、Values。类型安全的 map 工具。

**cmp**（Go 1.21+）比较工具：Compare、Or、Ordered。与 slices/maps 包配合使用。

**iter**（Go 1.23+）序列的迭代器支持。启用 range-over 函数并与 slices/maps 方法集成。

**unique**（Go 1.23+）值规范化与驻留。高效去重可比较值。

**log/slog**（Go 1.21+）标准库的结构化日志。在许多用例中替代外部日志库。

**weak**（Go 1.24+）用于垃圾回收的弱引用。对缓存和观察者有用。

**structs**（Go 1.23+）结构体布局控制和内省。

## golang.org/x（官方扩展）

**golang.org/x/oauth2** OAuth2 客户端实现。支持多个提供商（Google、GitHub 等）。官方 OAuth2 客户端。

**golang.org/x/crypto** 额外的加密算法：bcrypt、blowfish、scrypt、ssh、acme（Let's Encrypt）、pbkdf2。

**golang.org/x/net** 网络工具：websocket、context、proxy、trace、http2、ipv4/ipv6、netutil。

**golang.org/x/text** 文本处理：encoding、unicode、cases、search、language（语言标签解析和匹配）。

**golang.org/x/sync** 扩展同步：errgroup、singleflight、semaphore。

**simd/archsimd**（golang.org/x/arch）SIMD 操作的 CPU 架构检测。AVX、AVX2、AVX512、NEON 等的运行时特性检测。
