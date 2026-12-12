# WaveWise AI 回答基准：开放数据

美国买家向 AI 助手问购买问题时，AI 提到哪些品牌、排第几、引用谁的网站。我们每周用一套固定题目，在 ChatGPT、Gemini、Google AI Mode 三个平台上测 12 个品类。本仓库只放汇总结果。

**报告正本在官网**：[wavewiseintelligence.com/zh-CN/benchmarks](https://wavewiseintelligence.com/zh-CN/benchmarks)（[English](https://wavewiseintelligence.com/benchmarks)）。每个文件都链回官网对应的页面。

[English README](README.md) · [方法（英文）](METHODOLOGY.md) · [变更记录](CHANGELOG.md) · 许可证：[CC BY 4.0](LICENSE)

## 有什么

- `data/latest/`：最新一批。
- `data/<批次>/<行业>.json`：每个行业一份，字段定义见 `schema/open-snapshot.v1.schema.json`。
- `data/<批次>/brands.csv`：行业 × 平台 × 品牌，一行一个，给不写代码的人用。
- `data/<批次>/MANIFEST.json`：文件清单、大小、SHA-256，以及发布这一批的官网提交。

一批数据要等官网上线并核对过，才会出现在这里。

## 没有什么

- AI 回答原文、摘录和回答里引用的链接；
- 题目原文（只给题集编号、SHA-256 和每个场景的题数）；
- 采集代码。

## 三项指标

每个平台单独计算，不跨平台合并。

- **品牌提及率**：有效回答中提到该品牌的比例。
- **平均位置**：品牌在回答所列品牌中按首次出现的名次取平均；窗口内出现少于 10 次时为 `null`。
- **引用份额**：回答引用的链接里，指向该品牌官网域名的比例。

`null` 表示无数据（分母为 0）。

## 使用前请注意

- 这是固定题库上的观察，不代表市场份额。
- 每个平台每个行业每周约 32 条有效回答，单周提及率的 95% 区间约 ±17 个百分点；主表合并最多 4 周来收窄。
- 品牌名称和商标归各自所有者，列入本基准不代表与 WaveWise 有任何关系。

## 报告错误、申请纳入

本仓库不开 Issues。请走[官网联系表单](https://wavewiseintelligence.com/zh-CN/contact)。更正会以新批次发布，并写进变更记录；已发布的批次保持原样。

## 引用

CC BY 4.0：可以转载、改编、商用，但须署名 **WaveWise AI answer benchmark**，并链接到 [wavewiseintelligence.com/benchmarks](https://wavewiseintelligence.com/benchmarks)。

由 [WaveWise](https://wavewiseintelligence.com) 运营。
