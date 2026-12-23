![dalezhang · bujishx · Self-hosted apps and developer tools](assets/ridge.svg)

我是 dalezhang，最近在做 GitHub 贡献追踪工具 PR Footprints，也维护能部署到家用 NAS 的礼金账本。

I build PR Footprints and a self-hosted gift ledger for families. I also contribute fixes to the tools I use.

## PR Footprints · GitHub 贡献足迹

**我的修复进了哪个版本？** 我提交的 [goofish-cli #93](https://github.com/fancyboi999/goofish-cli/pull/93) 修复了 Markdown 表格错位。用 [PR Footprints 查到 v0.12.6](https://bujishx.github.io/pr-footprints/?lang=zh&view=releases)，还能点开提交对比，核对版本标签里有没有这项修复。

**Did your fix make it into a release?** [Follow two of my PRs from merge to release](https://bujishx.github.io/pr-footprints/?lang=en&view=releases). Enter your username to check tags, verify contributor listings and make a weekly profile card.

<a href="https://bujishx.github.io/pr-footprints/?user=bujishx"><img width="640" src="./pr-footprints.svg" alt="bujishx’s merged pull requests and confirmed contributor listings"></a>

[查询我的贡献](https://bujishx.github.io/pr-footprints/?lang=zh) · [Try it in English](https://bujishx.github.io/pr-footprints/?lang=en) · [项目源码](https://github.com/bujishx/pr-footprints) · [每周更新配置](.github/workflows/pr-footprints.yml)

## 往来有礼 · GiftLedger

上次朋友结婚随了多少礼？过年收到的礼物，哪些还没回？我把这些问题做成了一本能放在家里 NAS 上的礼金账本。支持群晖 Container Manager 和 Ubuntu Docker Compose。

[查看项目](https://github.com/bujishx/gift-ledger) · [30 秒演示](https://github.com/bujishx/gift-ledger/blob/main/docs/preview/statistics-demo.gif) · [下载发行版](https://github.com/bujishx/gift-ledger/releases/latest) · [English guide](https://github.com/bujishx/gift-ledger/blob/main/README.en.md)

## 近期合并的贡献 · Selected fixes

| 项目 | 解决的问题 |
| --- | --- |
| [Google Trends for Agent #91](https://github.com/meka-im/google-trends-for-agent/pull/91) | 趋势图遇到缺失数据时，用圆点标出两段空白之间的单个观测值，保留有效的零值。 |
| [Fastfetch #2860](https://github.com/fastfetch-cli/fastfetch/pull/2860) | 修正不支持 XSAVE 的 x86 处理器上的 SSE2 识别。 |
| [Horizon #300](https://github.com/Thysrael/Horizon/pull/300) | 保留 Hacker News 原文的段落和代码缩进，避免段落粘连或多出空行。 |
| [goofish-cli #93](https://github.com/fancyboi999/goofish-cli/pull/93) | 让包含竖线和换行的商品标题、消息留在同一个 Markdown 表格单元格。 |
| [fq #1502](https://github.com/wader/fq/pull/1502) | 读取 CSV 时报告底层读取错误，避免把不完整的数据当作正常结果。 |

[更多已合并的贡献 ↗](https://github.com/pulls?q=is%3Apr+is%3Amerged+author%3Abujishx+-user%3Abujishx)
