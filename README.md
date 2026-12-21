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

Website and product pages:

- Website: <https://arbping.top>
- Products: <https://arbping.top/en/products>
- CEX Scanner: <https://arbping.top/en/products/cex-scanner>
- DEX Scanner: <https://arbping.top/en/products/dex-scanner>
- Supported exchanges and transfer networks: <https://arbping.top/en/exchanges>
- Listing alerts: <https://arbping.top/en/products/listing-alerts>
- Listing announcement radar (free archive): <https://arbping.top/en/listings>
- Membership plans: <https://arbping.top/en/pricing>
- Listing alert pricing: <https://arbping.top/en/pricing/listing-alerts>

Reference pages:

- About ArbPing: key facts, coverage and boundaries: <https://arbping.top/en/about>
- CEX and DEX spread alert methodology: <https://arbping.top/en/methodology>
- Risk disclosure: <https://arbping.top/en/risk>
- Same ticker is not the same asset: <https://arbping.top/en/same-ticker>
- Exchange deposit times by chain: <https://arbping.top/en/transfer-times>
- Monthly listing announcement data: <https://arbping.top/en/listing-monthly>
- FAQ: <https://arbping.top/en/faq>
- Glossary: <https://arbping.top/en/glossary>
- Docs: <https://arbping.top/en/docs>
- Contact support: <https://arbping.top/en/contact>
- Terms of service: <https://arbping.top/en/terms>
- Privacy policy: <https://arbping.top/en/privacy>
- Refunds and cancellation: <https://arbping.top/en/refund-cancellation>
- Public changelog: <https://arbping.top/en/changelog>
- Product updates log: [docs/updates/](docs/updates/)

Chinese website / 中文网站:

- 中文网站: <https://arbping.top/zh>
- 产品总览: <https://arbping.top/zh/products>
- 跨交易所现货套利提醒: <https://arbping.top/zh/products/cex-scanner>
- 链上 DEX 与 CEX 套利提醒: <https://arbping.top/zh/products/dex-scanner>
- 支持的现货交易所与转账网络: <https://arbping.top/zh/exchanges>
- 交易所上架公告自动提醒: <https://arbping.top/zh/products/listing-alerts>
- 交易所上架公告雷达: <https://arbping.top/zh/listings>
- 会员方案与价格: <https://arbping.top/zh/pricing>
- 上架提醒价格与开通: <https://arbping.top/zh/pricing/listing-alerts>
- 关于 ArbPing：核心事实、覆盖范围与服务边界: <https://arbping.top/zh/about>
- CEX 与 DEX 价差提醒机制与核验方法: <https://arbping.top/zh/methodology>
- 风险说明: <https://arbping.top/zh/risk>
- 同名币风险：代码相同不等于资产相同: <https://arbping.top/zh/same-ticker>
- 交易所充值到账时间表: <https://arbping.top/zh/transfer-times>
- 上架公告数据月报: <https://arbping.top/zh/listing-monthly>
- 常见问题: <https://arbping.top/zh/faq>
- 术语表: <https://arbping.top/zh/glossary>
- 文档: <https://arbping.top/zh/docs>
- 联系支持: <https://arbping.top/zh/contact>
- 服务条款: <https://arbping.top/zh/terms>
- 隐私政策: <https://arbping.top/zh/privacy>
- 退款与取消: <https://arbping.top/zh/refund-cancellation>
- 更新日志: <https://arbping.top/zh/changelog>

## Public dataset / 公开数据集

- [Exchange listing announcement dataset](docs/listing-announcement-dataset.md):
  public new-listing announcements from official exchange channels, as CSV.
  交易所官方新币上架公告的 CSV 数据集。

Support and responsible disclosure: <support@arbping.top>

This repository contains public product documentation and the public listing
announcement dataset only. It does not contain the production scanner, private
infrastructure, credentials, user data, or live opportunity data.
