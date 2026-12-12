# WaveWise AI answer benchmark: open data

How often AI assistants mention, rank and cite brands when US buyers ask them purchase questions. Each week we ask a fixed set of questions in 12 product and service categories on three AI platforms: ChatGPT, Gemini and Google AI Mode. This repository holds the aggregate results.

**The report lives on the official site:** [wavewiseintelligence.com/benchmarks](https://wavewiseintelligence.com/benchmarks) ([中文](https://wavewiseintelligence.com/zh-CN/benchmarks)). Every file here links back to its page there.

[中文说明](README.zh-CN.md) · [Methodology](METHODOLOGY.md) · [Changelog](CHANGELOG.md) · License: [CC BY 4.0](LICENSE)

## What is here

```
data/latest/                 the newest batch
data/<stamp>/<industry>.json one file per industry, e.g. data/20261212T033240Z/c01.json
data/<stamp>/brands.csv      one row per industry × platform × brand (window totals)
data/<stamp>/MANIFEST.json   files, sizes, SHA-256, the site commit that published the batch
schema/open-snapshot.v1.schema.json
```

A batch is published here only after the same numbers are live on the official site.

## What is not here

- The AI answers themselves, excerpts of them, or the links they cite.
- The question texts. Each file carries the question set's id and SHA-256 and the number of questions per topic.
- The collection code.

## Industries

| Id | Industry | 行业 |
| --- | --- | --- |
| C01 | Household robot vacuums | 家用扫地机器人 |
| C02 | Portable power stations | 便携储能电源 |
| C03 | USB-C GaN wall chargers | USB-C GaN 墙充 |
| C04 | Smart long-throw home projectors | 家用长焦智能投影仪 |
| C05 | Personal desktop FDM 3D printers | 个人/家庭桌面 FDM 3D 打印机 |
| C06 | Ergonomic home-office chairs | 家庭办公人体工学椅 |
| P01 | Sheet-metal fiber laser cutting machines | 金属板材光纤激光切割机 |
| P02 | Collaborative robot arms | 协作机械臂 |
| P03 | Commercial three-phase string PV inverters | 工商业三相组串式光伏逆变器 |
| P04 | Commercial autonomous floor-cleaning robots | 商用自主地面清洁机器人 |
| S01 | US ecommerce warehousing and fulfillment | 美国电商仓储履约 |
| S02 | Enterprise application development services for US buyers | 面向美国企业的应用软件开发服务 |

Eight benchmark brands per industry.

## The three numbers

Each is computed per platform, never combined across platforms.

- **Mention rate** (`mention_rate`): the share of valid answers that mention the brand.
- **Average position** (`avg_position`): the brand's mean rank by first appearance among the brands an answer names. It is `null` when the brand appeared fewer than 10 times in the window.
- **Citation share** (`citation_share`): links to the brand's own domain, as a share of all links the answers cite.

`null` means no data: the denominator was zero. Full definitions are in [METHODOLOGY.md](METHODOLOGY.md).

## Read this before using the numbers

- These numbers come from a fixed set of questions. They are not market share.
- Each platform gives about 32 valid answers per industry per week. For one week, the 95% interval of a mention rate is about ±17 percentage points; the main numbers pool up to 4 weeks to narrow it.
- Brand names and trademarks belong to their owners. Being listed implies no relationship with WaveWise.

## Corrections, inclusion requests

This repository does not take issues. To report an error or ask for a brand to be included, use the [contact form on the official site](https://wavewiseintelligence.com/contact). Corrections are published as a new batch and recorded in the [changelog](CHANGELOG.md); earlier batches are kept as they were.

## Citing

CC BY 4.0: you may share and adapt the data, including commercially, if you credit **WaveWise AI answer benchmark** and link to [wavewiseintelligence.com/benchmarks](https://wavewiseintelligence.com/benchmarks). See [CITATION.cff](CITATION.cff).

Run by [WaveWise](https://wavewiseintelligence.com).
