# Exchange listing announcement dataset / 交易所上架公告数据集

This dataset lists public new-listing announcements that ArbPing's listing
monitor collected from official exchange channels. It is the same public
archive shown at <https://arbping.top/en/listings>, exported as CSV.

本数据集收录 ArbPing 上架公告监控从各交易所官方渠道采集的公开新币上架公告，
与 <https://arbping.top/zh/listings> 展示的公开归档一致，以 CSV 格式提供。

## Files / 文件

| File | Content |
| --- | --- |
| [`data/listing-announcements.csv`](../data/listing-announcements.csv) | One row per announcement / 每行一条公告 |
| [`data/monthly-by-exchange.csv`](../data/monthly-by-exchange.csv) | Announcement count per month and exchange / 按月、按交易所统计 |

## Columns / 字段

| Column | Meaning |
| --- | --- |
| `date_beijing` | Archive date in Beijing time (UTC+8) / 北京时间归档日期 |
| `announced_at_utc` | Announcement time, UTC / 公告时间（UTC） |
| `exchange` | Exchange name / 交易所 |
| `category` | `spot`, `futures`, `tokenized`, `stock_cfd`, `securities` or `unknown` |
| `market_type`, `underlying_type` | Classified market and underlying type / 市场与标的分类 |
| `symbols` | Tickers named in the announcement, space-separated / 公告涉及代码 |
| `quote_asset`, `trading_pairs` | Quote asset and pairs when published / 计价资产与交易对 |
| `trading_open_time_utc`, `deposit_open_time_utc`, `withdrawal_open_time_utc` | Opening times when the announcement states them / 公告给出的开放时间 |
| `title` | Announcement title as published / 公告原标题 |
| `official_url` | Link to the official announcement / 官方公告链接 |

## Coverage and limits / 覆盖范围与限制

- The monitor gained most exchanges during 2026. Rows before June 2026 are
  sparse and must not be read as complete exchange history.
  监控在 2026 年才逐步接入大部分交易所，2026 年 6 月以前的数据很稀疏，不代表
  交易所完整历史。
- Classification is automated and can be wrong; the official announcement is
  the source of truth.
  分类为自动识别，可能有误，以官方原文为准。
- The same ticker on different exchanges can be a different asset. A ticker in
  this file does not verify contract or network identity.
  不同交易所的同名代码可能是不同资产，本文件中的代码不代表合约或网络身份已核验。
- The dataset contains no user data, prices, or arbitrage opportunities.
  数据集不包含用户数据、价格或套利机会。

## Updates and license / 更新与许可

The files are refreshed after each month ends. The compilation is released
under [CC BY 4.0](https://creativecommons.org/licenses/by/4.0/); please cite
"ArbPing listing announcement dataset" with a link to <https://arbping.top>.
Announcement titles and linked pages belong to their exchanges.

文件在每月结束后更新。数据汇编以 CC BY 4.0 发布，引用时请注明
“ArbPing listing announcement dataset”并链接 <https://arbping.top>。公告标题与
原文页面的权利归各交易所所有。
