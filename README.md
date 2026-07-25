# ArbPing

ArbPing is a market-spread information and alert service built for human review.
Its CEX scanner compares spot-market spreads for the same asset across
centralized exchanges and organizes available identity, network, transfer,
order-book depth, and freshness evidence before sending structured Telegram
alerts.

ArbPing 是一个供人工复核的市场价差信息与提醒服务。CEX 扫描器比较中心化交易所
之间同一资产的现货价差，并结合可获得的资产身份、共同网络、充提状态、有限盘口
深度和时效证据组织 Telegram 提醒。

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
- Methodology: <https://arbping.top/en/methodology>
- Risk disclosure: <https://arbping.top/en/risk>
- FAQ: <https://arbping.top/en/faq>
- Public changelog: <https://arbping.top/en/changelog>
- Chinese website: <https://arbping.top/zh>
- Chinese CEX Scanner: <https://arbping.top/zh/products/cex-scanner>
- Chinese methodology: <https://arbping.top/zh/methodology>
- Chinese risk disclosure: <https://arbping.top/zh/risk>
- Chinese FAQ: <https://arbping.top/zh/faq>

Support and responsible disclosure: <support@arbping.top>

This repository contains public product documentation only. It does not contain
the production scanner, private infrastructure, credentials, user data, or live
opportunity data.
