比特币过去七个完整 UTC 日上涨 **3.31%**，但用两周周五的美股收盘时刻来比，同一个 Coinbase 现货市场反而下跌 **3.11%**；同期美股三大指数都收低。两种结果并不矛盾：上周五美股收盘后，比特币又跌了 **5.29%**，把 UTC 日线的比较起点拉低了。[Coinbase 日线](https://api.exchange.coinbase.com/products/BTC-USD/candles?granularity=86400&start=2026-12-04T00%3A00%3A00Z&end=2026-12-12T00%3A00%3A00Z) · [上周五小时成交](https://api.exchange.coinbase.com/products/BTC-USD/candles?granularity=3600&start=2026-12-04T20%3A00%3A00Z&end=2026-12-04T22%3A00%3A00Z) · [本周五小时成交](https://api.exchange.coinbase.com/products/BTC-USD/candles?granularity=3600&start=2026-12-11T20%3A00%3A00Z&end=2026-12-11T22%3A00%3A00Z)

## 两个收盘时钟，两种周涨跌

| 市场与统计口径 | 12 月 4 日 | 12 月 11 日 | 七日变化 |
| --- | ---: | ---: | ---: |
| BTC/USD：UTC 日线收盘 | 45,429.12 美元 | 46,934.52 美元 | +3.31% |
| BTC/USD：与美股收盘对齐 | 47,966.71 美元 | 46,476.25 美元 | −3.11% |
| [标普 500](https://fred.stlouisfed.org/data/SP500) | 7,297.07 点 | 7,066.17 点 | −3.16% |
| [纳斯达克综合指数](https://apnews.com/article/33be69a04075b597a0b49321d8698ea1) | 24,186.78 点 | 23,587.96 点 | −2.48% |
| [道琼斯工业平均指数](https://fred.stlouisfed.org/data/DJIA) | 50,760.79 点 | 48,993.88 点 | −3.48% |

美股本周正常交易五天，无假日或提前收盘。[纽交所日历](https://www.nyse.com/trade/hours-calendars)所列常规收盘为美东 16:00（UTC 21:00、北京时间次日 05:00）。BTC 对齐值取 Coinbase UTC 20:00–21:00 小时桶最后一笔，作为 21:00 的近似报价；UTC 日线则收在北京时间次日 08:00。两者都是七天，不是同一个七天窗口。纳指 12 月 4 日点位见 [FRED 历史表](https://fred.stlouisfed.org/data/NASDAQCOM)。

![Coinbase 比特币美元现货 UTC 日线：12 月 4 日收 45,429.12 美元，9 日收 50,438.99 美元，11 日收 46,934.52 美元](/notes/btc-week-2026-12-12.svg)

图中只画完整 UTC 日线，不把周六盘中价混入。9 日日线曾收在 50,438.99 美元，两天后已从该收盘价回落 **6.95%**。所以日线周涨不能单独当成反弹站稳，更不能据此说美股下跌时 BTC 起到了对冲作用。[Coinbase 日线](https://api.exchange.coinbase.com/products/BTC-USD/candles?granularity=86400&start=2026-12-04T00%3A00%3A00Z&end=2026-12-12T00%3A00%3A00Z)

## ETF 前四日净流入，周五仍有两只待报

按美国交易日，12 月 7 至 10 日分别为 **+2.140 亿、+4.182 亿、+1.771 亿、−0.408 亿美元**，合计净流入 **7.685 亿美元**。11 日已报部分净流出 **1.214 亿美元**，IBIT 和 BRRR 尚未出现在这一行的数值中。五日已披露部分合计净流入 **6.471 亿美元**，不是最终周净流入。ETF 只覆盖一部分买卖，不能用它直接解释美股收盘后 BTC 的涨跌。[Farside 逐日流量](https://farside.co.uk/bitcoin-etf-flow-all-data/)

## 下周看反弹能否延续，而不是先猜原因

本周[美联储加息 25 个基点至 4.00%–4.25%](https://www.federalreserve.gov/newsevents/pressreleases/monetary20261209a.htm)，随后[美国 11 月整体 CPI 环比降 0.1%，核心仍涨 0.2%](https://www.bls.gov/news.release/archives/cpi_12102026.pdf#page=1)。上一篇提出核对 CPI 公布前后同一窗口内的两年期美债、美元、美股和比特币；本期周收盘数据不能替代这项检验，仍不把涨跌归因到 CPI 或加息中的任何一项。现有资料也不足以把盘后的变动归因于现货流、杠杆或链上卖压。

下一项可验证的事件是 **北京时间 12 月 15 日 21:30** 公布的 11 月美国 PPI。[美国劳工统计局日历](https://www.bls.gov/schedule/2026/12_sched_list.htm) 先看公布前 5 分钟到公布后 30 分钟的 BTC 与两年期美债收益率，再看周二美股收盘时，同口径 BTC 是否仍高于本周五的 46,476.25 美元。如果盘初冲高但到美股收盘跌回这个基准之下，就不把盘初上涨当成反弹延续；如果缺同步报价，只记录已确认的变化。

*资料截止 2026 年 12 月 12 日 12:30（北京时间）。*
