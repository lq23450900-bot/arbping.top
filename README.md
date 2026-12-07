# ArbPing

ArbPing is a market-information filtering and alert service built for human
review. Its CEX scanner compares spot-market spreads for the same asset across
centralized exchanges and organizes available identity, network, transfer,
order-book depth, and freshness evidence. Its separate DEX scanner compares a
user-specified on-chain liquidity pool with one CEX USDT spot market; the pool
price is a reference snapshot, not an executable quote or net-profit estimate.
ArbPing also provides listing-announcement alerts.

ArbPing 是一个供人工复核的市场信息筛选与提醒服务。CEX 扫描器比较中心化交易所
之间同一资产的现货价差，并结合可获得的资产身份、共同网络、充提状态、有限盘口
深度和时效证据。独立的 DEX 扫描器比较用户指定的链上流动性池与一个 CEX USDT
现货市场；池端价格是参考快照，不是可成交报价或净收益估算。ArbPing 也提供新币
上架公告提醒。

## Product boundary / 产品边界

ArbPing:

- provides informational alerts for manual review;
- does not place orders or execute trades;
- does not custody user assets;
- does not provide investment advice;
- does not guarantee profit or execution results;
- does not collect exchange API keys to place orders.

ArbPing 提供供用户人工复核的信息提醒，不代替用户下单、不自动执行交易、不托管
资产、不提供投资建议，也不保证利润或执行结果。

## Spot alert, strategy, and bot are different

- **Spot-spread alert:** structured market information that a person must verify.
- **Arbitrage strategy:** a user's own rules for deciding whether and how to act.
- **Arbitrage bot:** software that can place or manage orders automatically.

ArbPing's CEX product is a spot-spread alert service, not an arbitrage bot.

## Public sources

- Website: <https://arbping.top>
- Products: <https://arbping.top/en/products>
- CEX Scanner: <https://arbping.top/en/products/cex-scanner>
- DEX Scanner: <https://arbping.top/en/products/dex-scanner>
- Membership plans, including listing alerts: <https://arbping.top/en/pricing>
- Methodology: <https://arbping.top/en/methodology>
- Risk disclosure: <https://arbping.top/en/risk>
- FAQ: <https://arbping.top/en/faq>
- Public changelog: <https://arbping.top/en/changelog>
- Product updates log: [docs/updates/](docs/updates/)
- Chinese website: <https://arbping.top/zh>
- Chinese CEX Scanner: <https://arbping.top/zh/products/cex-scanner>
- Chinese DEX Scanner: <https://arbping.top/zh/products/dex-scanner>
- Chinese membership plans: <https://arbping.top/zh/pricing>
- Chinese methodology: <https://arbping.top/zh/methodology>
- Chinese risk disclosure: <https://arbping.top/zh/risk>
- Chinese FAQ: <https://arbping.top/zh/faq>

## Public dataset / 公开数据集

- [Exchange listing announcement dataset](docs/listing-announcement-dataset.md):
  public new-listing announcements from official exchange channels, as CSV.
  交易所官方新币上架公告的 CSV 数据集。

Support and responsible disclosure: <support@arbping.top>

This repository contains public product documentation and the public listing
announcement dataset only. It does not contain the production scanner, private
infrastructure, credentials, user data, or live opportunity data.
