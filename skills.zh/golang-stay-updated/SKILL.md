---
name: golang-stay-updated
description: "提供保持 Golang 新闻、社区和关注人物的资源。在寻求 Go 学习资源、发现新库、查找社区渠道或跟进 Go 语言变更和发布时使用。"
user-invocable: true
license: MIT
compatibility: Designed for Claude Code or similar AI coding agents, and for projects using Golang.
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

# 保持跟进 Go 动态

一份精心整理的指南，帮助你紧跟 Go 生态系统的脉搏。

## 官方 Go 资源

| 资源 | URL |
| --- | --- |
| **go.dev** | 官方 Go 网站，包含教程和工具 |
| **pkg.go.dev** | 发现 Go 包和文档 |
| **tour.golang.org** | 交互式 Go 教程 |
| **play.golang.org** | Go 代码测试游乐场 |
| **go.dev/blog** | 官方 Go 博客 |

## 新闻通讯

| 通讯 | 描述 | 订阅 |
| --- | --- | --- |
| **Golang Weekly** | 每周精选的 Go 内容、新闻和文章 | <https://golangweekly.com/> |
| **Awesome Go Newsletter** | 新 Go 库和工具的更新 | <https://go.libhunt.com/> |

## Reddit 与社区

| 社区 | 描述 | URL |
| --- | --- | --- |
| r/golang | 主要 Go 子版块，30 万+ 成员 | <https://www.reddit.com/r/golang> |
| golang wiki | 官方 wiki，包含资源和 FAQ | <https://go.dev/wiki/> |
| gophers.slack.com | 官方 Go Slack 社区 | <https://invite.slack.golangbridge.org> |
| Go Forum | 官方 Go 讨论论坛 | <https://forum.golangbridge.org> |
| Discuss Go | 官方 Go 团队讨论 | <https://groups.google.com/g/golang-nuts> |

## 知名 Go 开发者

关注这些有影响力的 Go 开发者和贡献者：

### Go 核心团队

| 姓名 | GitHub | Twitter/X | LinkedIn | Bluesky |
| --- | --- | --- | --- | --- |
| **Rob Pike** | robpike | | | |
| **Ken Thompson** | ken | | | |
| **Russ Cox** | rsc | @\_rsc | <https://www.linkedin.com/in/swtch> | <https://bsky.app/profile/swtch.com> |
| **Brad Fitzpatrick** | bradfitz | @bradfitz | <https://www.linkedin.com/in/bradfitz/> | <https://bsky.app/profile/bradfitz.com> |
| **Andrew Gerrand** | adg | | | |
| **Robert Griesemer** | griesemer | | | |
| **Dmitry Vyukov** | dvyukov | @dvyukov | | |

### Go 工具链与基础设施

| 姓名 | GitHub | Twitter/X | LinkedIn | Bluesky |
| --- | --- | --- | --- | --- |
| **Sam Boyer** | sdboyer | @sdboyer | | |
| **Daniel Theophanes** | kardianos | @kardianos | | |
| **Matt Butcher** | technosophos | | | |
| **Jaana Dogan** | rakyll | @rakyll | <https://www.linkedin.com/in/rakyll/> | |

### 知名 Go 作者与教育者

| 姓名 | GitHub | Twitter/X | LinkedIn | Bluesky |
| --- | --- | --- | --- | --- |
| **Mat Ryer** | matryer | @matryer | <https://linkedin.com/in/matryer> | |
| **Dave Cheney** | davecheney | @davecheney | <https://linkedin.com/in/davecheney> | |
| **Katherine Cox-Buday** | kat-co | | <https://linkedin.com/in/katherinecoxbuday> | |
| **Johnny Boursiquot** | jboursiquot | @jboursiquot | <https://linkedin.com/in/jboursiquot> | |
| **Michał Łowicki** | mlowicki | @mlowicki | <https://linkedin.com/in/michał-łowicki-a60402b> | |

### 库与框架作者

| 姓名 | GitHub | Twitter/X | LinkedIn | Bluesky |
| --- | --- | --- | --- | --- |
| **Steve Francia** | spf13 | @spf13 | <https://linkedin.com/in/spf13> | |
| **Samuel Berthe** | samber | @samuelberthe | <https://linkedin.com/in/samuelberthe> | <https://bsky.app/profile/samber.bsky.social> |
| **Mitchell Hashimoto** | mitchellh | @mitchellh | <https://linkedin.com/in/mitchellh> | <https://bsky.app/profile/mitchellh.com> |
| **Matt Holt** | mholt | @mholt6 | | |
| **Tomás Senart** | tsenart | @tsenart | <https://www.linkedin.com/in/tsenart/> | |
| **Björn Rabenstein** | beorn7 | | | |

### 会议演讲者与社区领袖

| 姓名 | GitHub | Twitter/X | LinkedIn | Bluesky |
| --- | --- | --- | --- | --- |
| **Carlisia Campos** | carlisia | @carlisia | <https://linkedin.com/in/carlisia> | |
| **Erik St. Martin** | erikstmartin | @erikstmartin | | |
| **Brian Ketelsen** | bketelsen | | | @brian.dev |

## 必读博客

| 博客 | 作者 | URL |
| --- | --- | --- |
| The Go Blog | Go 团队 | <https://go.dev/blog> |
| Rob Pike's Blog | Rob Pike | <https://commandcenter.blogspot.com> |
| Dave Cheney | Dave Cheney | <https://dave.cheney.net> |
| Ardan Labs Blog | Bill Kennedy | <https://www.ardanlabs.com/blog> |

## YouTube 频道

| 频道 | 内容 | URL |
| --- | --- | --- |
| Go | 官方 Go 团队 | <https://www.youtube.com/@golang> |
| Gopher Academy | 演讲与教程 | <https://www.youtube.com/@GopherAcademy> |
| GopherCon Europe | 欧洲会议演讲 | <https://www.youtube.com/@GopherConEurope> |
| GopherCon UK | 英国会议演讲 | <https://www.youtube.com/@GopherConUK> |
| Golang Singapore | 新加坡 meetup 与会议演讲 | <https://www.youtube.com/@golangSG> |
| Ardan Labs | Go 培训与技巧 | <https://www.youtube.com/@ArdanLabs> |
| Applied Go | Go 教程 | <https://youtube.com/appliedgocode> |
| Learn Go Programming | 初学者教程 | <https://youtube.com/learn_goprogramming> |

## 保持跟进的快速建议

1. **订阅 1-2 份新闻通讯** — 不要让自己过载
2. **关注 10-20 位关键人物** 在 X/Bluesky 上定期发帖的
3. **每周查看 Go.dev/blog** 获取官方公告
4. **加入 Go Slack** 参与实时讨论
5. **收藏 pkg.go.dev** 发现新库
6. **每年参加一次 GopherCon**（线上或线下）

---

_注意：本指南定期更新。欢迎通过 GitHub issues 提交补充建议。_
