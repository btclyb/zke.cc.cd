北京时间 12 月 23 日 02:49（美东 22 日下午 1:49），Anthropic 在 GitHub 公开仓库 [anthropics/crypto-notes](https://github.com/anthropics/crypto-notes)，内有编号 000001 至 000222 的 222 篇密码学研究笔记，各篇标明 “By Claude”。仓库自己把内容写成与密码学研究有关的粗略笔记和工作想法，并按原样提供。市场随后出现明显上涨：据 [Bloomberg](https://www.bloomberg.com/news/articles/2026-12-22/bitcoin-rallies-after-anthropic-puts-quantum-report-on-github) 报道，比特币在纽约午后交易中一度上涨 7.3%，至约 48,148 美元。仓库原文讨论的是研究笔记，不是比特币网络已经改规则。

## 000011 评的是 12 月 7 日草案，不是已定升级

[笔记 000011](https://github.com/anthropics/crypto-notes/blob/main/notes/000011-bitcoin-upgrade/README.md) 共 17 章，评的是 Antoine Poinsot 与九名合作者 12 月 7 日发在 [Delving Bitcoin](https://delvingbitcoin.org/t/design-for-a-bitcoin-cryptography-upgrade/3338) 的设计：日常花费走 P-521 椭圆曲线签名，另备一条基于哈希的 SHRINCS 抗量子备份路径。这接上了[12 月 4 日报道](/note?p=btc-analysis-2026-12-04)里九人要写抗量子签名草案的工作，但 000011 开篇写的是核对这套机制能否做到作者想做的事，既不是背书，也不是已经定稿的升级。[Bitcoin Magazine](https://bitcoinmagazine.com/news/anthropics-claude-publishes-notes) 和 [Crypto Briefing](https://cryptobriefing.com/anthropic-bitcoin-quantum-upgrade-risk/) 转述了笔记指出的缺口：若支付通道只给椭圆曲线路径预签、随后该路径被停用，任一方都可能冻住对方资金；钱包可以把 SHRINCS 与 P-521 的混合钥放进永久备份并公开 SHRINCS 秘密，从而绕开 Tripwire；按笔记测算，一个区块大约能装 4,728 笔 Taproot 付款，若改走无状态 SHRINCS 备份则约 321 笔。

12 月 17 日，Bitcoin Core 开发者 Pieter Wuille 已发布修订稿 [Waystone](https://delvingbitcoin.org/t/waystone-bitcoin-cryptography-upgrade-proposal/3789)。原文写明，社区对停用 P-521 路径和 Tripwire 有大量反对，没有共识和采用，迁移走不下去，因此拿掉这两项。备份 SHRINCS 分支仍可选用，但不再强制。开发者共识和协议部署仍停在早期研究与草案阶段，不是即将启用的升级。自己保管币的人，应看所用钱包和网络的正式公告，不要因“量子升级”一类说法转币或交出助记词。

## Farside 已把 ARKB 接到 TBIT

[12 月 15 日报道](/note?p=btc-analysis-2026-12-15)当时写到，Farside 仍用 ARKB 列名，12 月 14 日资金流尚未齐。现在 [Farside 历史表](https://farside.co.uk/bitcoin-etf-flow-all-data/)已把该列改名为 **TBIT**，并接到原有历史序列。12 月 14 日美国现货比特币 ETF 现已补齐：合计净流出 **2.932 亿美元**，其中 IBIT 净流出 1.539 亿美元，TBIT 净流出 420 万美元，BRRR 为零。

最近一个完整交易日是 12 月 21 日，合计净流出 **2.166 亿美元**：IBIT 净流出 1.020 亿美元，FBTC 净流出 1.008 亿美元，TBIT 净流出 2,350 万美元，BTC 净流入 870 万美元，BITB 净流入 100 万美元。12 月 22 日目前只有**已报部分**：合计净流出 **8,160 万美元**，BITB 净流出 4,500 万美元，TBIT 净流出 3,050 万美元，EZBC 净流出 1,330 万美元，MSBT 净流入 720 万美元。IBIT、FBTC 等尚未填报，这不是最终日总额。ETF 只覆盖一部分买卖，不能单独解释周二比特币的涨跌。

## 今晚看美国 11 月 PCE 和三季度 GDP 第三次估计

北京时间今晚 21:30（美东 8:30），美国经济分析局将公布 11 月个人收入与支出，其中含 PCE 物价，以及 2026 年三季度 GDP 第三次估计。[BEA 发布日历](https://www.bea.gov/news/schedule) 两项同时公布，单项对利率和风险资产的影响不容易拆开。本期资料截止时，这两份数据尚未发布。

*资料截止 2026 年 12 月 23 日 08:25（北京时间）。*
