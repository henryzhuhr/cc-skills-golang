# Cobra + Viper 应用配置

→ 参见 `samber/cc-skills-golang@golang-cli` 技能，获取完整的 Cobra+Viper 设置、标志绑定、优先级规则和配置分层说明。

## 配置存放位置

```
myapp/
├── cmd/myapp/
│   ├── main.go                # 入口点
│   ├── root.go                # 根命令 + Viper 初始化
│   ├── serve.go               # 子命令，含标志
│   └── config.go              # 配置结构体 + 加载器
└── configs/
    └── config.yaml            # 默认配置文件
```

## 配置结构体

定义带有 `mapstructure` 标签的配置结构体，标签与 YAML 键名对应：

```go
// cmd/myapp/config.go
package main

import (
    "fmt"

    "github.com/spf13/viper"
)

type Config struct {
    Port     int    `mapstructure:"port"`
    Host     string `mapstructure:"host"`
    LogLevel string `mapstructure:"log-level"`
    Database struct {
        DSN     string `mapstructure:"dsn"`
        MaxConn int    `mapstructure:"max-conn"`
    } `mapstructure:"database"`
}

func loadConfig() (Config, error) {
    var cfg Config
    if err := viper.Unmarshal(&cfg); err != nil {
        return Config{}, fmt.Errorf("unmarshaling config: %w", err)
    }
    return cfg, nil
}
```

配置**必须**通过环境变量、文件或标志加载——**切勿**硬编码。敏感值**必须**来自环境变量或密钥管理器，**绝不能**来自配置文件。
