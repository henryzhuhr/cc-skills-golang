---
name: golang-stay-updated
description: "提供保持对 Golang 生态关注的资源，包括新闻、社区和值得关注的开发者。适用于寻找 Golang 学习资源、发现新库、查找社区渠道，或跟进 Go 语言变更和版本发布。"
user-invocable: true
license: MIT
compatibility: 适用于 Claude Code 或类似 AI 编程助手，以及使用 Golang 的项目。
metadata:
  author: samber
  version: "1.2.3"
  openclaw:
    emoji: "📰"
    homepage: https://github.com/samber/cc-skills-golang
    requires:
      bins:
        - go
    install: []
allowed-tools: Read Edit Write Glob Grep Bash(go:*) Bash(golangci-lint:*) Bash(git:*) Agent WebFetch WebSearch
---

<!-- markdownlint-disable table-column-style -->

# 跟进 Golang 动态

一份精心整理的指南，帮助你保持对 Go 生态系统的关注。

## 官方 Go 资源

| 资源 | 说明 |
| ------------------- | -------------------------------------------- |
| **go.dev** | Go 官方网站，包含教程和工具 |
| **pkg.go.dev** | 发现 Go 包并查阅文档 |
| **tour.golang.org** | 交互式 Go 教程 |
| **play.golang.org** | Go 代码在线测试环境 |
| **go.dev/blog** | Go 官方博客 |

## 新闻邮件订阅

| 刊物 | 说明 | 订阅 |
| --- | --- | --- |
| **Golang Weekly** | 每周精选的 Go 内容、新闻和文章 | <https://golangweekly.com/> |
| **Awesome Go Newsletter** | Go 新库和工具的更新动态 | <https://go.libhunt.com/> |

## Reddit 与社区

| 社区 | 说明 | 地址 |
| --- | --- | --- |
| r/golang | Go 主社区，30 万+成员 | <https://www.reddit.com/r/golang> |
| golang wiki | 官方维基，包含资源和常见问题 | <https://go.dev/wiki/> |
| gophers.slack.com | Go 官方 Slack 社区 | <https://invite.slack.golangbridge.org> |
| Go Forum | Go 官方讨论论坛 | <https://forum.golangbridge.org> |
| Discuss Go | Go 官方团队讨论组 | <https://groups.google.com/g/golang-nuts> |

## 知名 Go 开发者

关注这些有影响力的 Go 开发者和贡献者：

### Go 核心团队

| 姓名 | GitHub | Twitter/X | LinkedIn | Bluesky |
| --- | --- | --- | --- | --- |
| **Rob Pike** | robpike |  |  |  |
| **Ken Thompson** | ken |  |  |  |
| **Russ Cox** | rsc | @\_rsc | <https://www.linkedin.com/in/swtch> | <https://bsky.app/profile/swtch.com> |
| **Brad Fitzpatrick** | bradfitz | @bradfitz | <https://www.linkedin.com/in/bradfitz/> | <https://bsky.app/profile/bradfitz.com> |
| **Andrew Gerrand** | adg |  |  |  |
| **Robert Griesemer** | griesemer |  |  |  |
| **Dmitry Vyukov** | dvyukov | @dvyukov |  |  |

### Go 工具链与基础设施

| 姓名 | GitHub | Twitter/X | LinkedIn | Bluesky |
| --- | --- | --- | --- | --- |
| **Sam Boyer** | sdboyer | @sdboyer |  |  |
| **Daniel Theophanes** | kardianos | @kardianos |  |  |
| **Matt Butcher** | technosophos |  |  |  |
| **Jaana Dogan** | rakyll | @rakyll | <https://www.linkedin.com/in/rakyll/> |  |

### 知名 Go 作者与教育者

| 姓名 | GitHub | Twitter/X | LinkedIn | Bluesky |
| --- | --- | --- | --- | --- |
| **Mat Ryer** | matryer | @matryer | <https://linkedin.com/in/matryer> |  |
| **Dave Cheney** | davecheney | @davecheney | <https://linkedin.com/in/davecheney> |  |
| **Katherine Cox-Buday** | kat-co |  | <https://linkedin.com/in/katherinecoxbuday> |  |
| **Johnny Boursiquot** | jboursiquot | @jboursiquot | <https://linkedin.com/in/jboursiquot> |  |
| **Michał Łowicki** | mlowicki | @mlowicki | <https://linkedin.com/in/michał-łowicki-a60402b> |  |

### 库与框架作者

| 姓名 | GitHub | Twitter/X | LinkedIn | Bluesky |
| --- | --- | --- | --- | --- |
| **Steve Francia** | spf13 | @spf13 | <https://linkedin.com/in/spf13> |  |
| **Samuel Berthe** | samber | @samuelberthe | <https://linkedin.com/in/samuelberthe> | <https://bsky.app/profile/samber.bsky.social> |
| **Mitchell Hashimoto** | mitchellh | @mitchellh | <https://linkedin.com/in/mitchellh> | <https://bsky.app/profile/mitchellh.com> |
| **Matt Holt** | mholt | @mholt6 |  |  |
| **Tomás Senart** | tsenart | @tsenart | <https://www.linkedin.com/in/tsenart/> |  |
| **Björn Rabenstein** | beorn7 |  |  |  |

### 会议演讲者与社区领袖

| 姓名 | GitHub | Twitter/X | LinkedIn | Bluesky |
| --- | --- | --- | --- | --- |
| **Carlisia Campos** | carlisia | @carlisia | <https://linkedin.com/in/carlisia> |  |
| **Erik St. Martin** | erikstmartin | @erikstmartin |  |  |
| **Brian Ketelsen** | bketelsen |  |  | @brian.dev |

## 必读博客

| 博客 | 作者 | 地址 |
| --------------- | ------------ | ------------------------------------ |
| The Go Blog | Go 团队 | <https://go.dev/blog> |
| Rob Pike's Blog | Rob Pike | <https://commandcenter.blogspot.com> |
| Dave Cheney | Dave Cheney | <https://dave.cheney.net> |
| Ardan Labs Blog | Bill Kennedy | <https://www.ardanlabs.com/blog> |

## YouTube 频道

| 频道 | 内容 | 地址 |
| --- | --- | --- |
| Go | Go 官方团队 | <https://www.youtube.com/@golang> |
| Gopher Academy | 演讲与教程 | <https://www.youtube.com/@GopherAcademy> |
| GopherCon Europe | 欧洲大会演讲 | <https://www.youtube.com/@GopherConEurope> |
| GopherCon UK | 英国大会演讲 | <https://www.youtube.com/@GopherConUK> |
| Golang Singapore | 新加坡聚会与大会演讲 | <https://www.youtube.com/@golangSG> |
| Ardan Labs | Go 培训与技巧 | <https://www.youtube.com/@ArdanLabs> |
| Applied Go | Go 教程 | <https://youtube.com/appliedgocode> |
| Learn Go Programming | 初学者教程 | <https://youtube.com/learn_goprogramming> |

## 快速建议

1. **订阅 1-2 份新闻邮件** - 不要让自己信息过载
2. **在 X/Bluesky 上关注 10-20 位核心人物**，他们会定期发帖
3. **每周查看 Go.dev/blog** 获取官方公告
4. **加入 Go Slack** 参与实时讨论
5. **收藏 pkg.go.dev** 以发现新库
6. **每年参加一次 GopherCon**（线上或线下）

---

_注意：本指南会定期更新。欢迎通过 GitHub Issues 提出补充建议。_
