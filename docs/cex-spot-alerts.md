# CEX Spot-Spread Alerts for Manual Review

## What the alert represents

An ArbPing CEX alert represents a detected spot-market spread that matched the
service's information-filtering conditions at a particular observation time. It
is not an executable quote, a completed trade, or proof of profit.

The service may organize available evidence such as:

- asset and contract identity;
- a common transfer network;
- visible deposit and withdrawal status;
- limited order-book depth information;
- route and snapshot freshness information.

Evidence availability can vary. Missing evidence must not be treated as a
positive confirmation.

## What a person must still verify

Before making an independent decision, a user should check current prices,
available depth, fees, slippage, transfer status, exchange maintenance, account
limits, timing, and applicable legal requirements.

Market data and transfer conditions can change before a user reviews an alert.
An apparent spread can disappear or become unusable.

## Alert versus strategy versus bot

| Term | Meaning | ArbPing role |
| --- | --- | --- |
| Spot-spread alert | Information about an observed cross-exchange spot spread | Provided for human review |
| Arbitrage strategy | Rules chosen by a user for evaluating and acting on information | Not provided by ArbPing; users define their own decision and execution rules |
| Arbitrage bot | Software that automatically places or manages orders | ArbPing does not do this |

## 中文说明

ArbPing 的 CEX 提醒表示某个观察时点检测到的跨交易所现货价差信息，不是可成交
报价、已完成交易或盈利证明。用户仍需自行核对当前价格、盘口深度、费用、滑点、
充提状态、交易所维护、账户限制、时间和当地法律要求。

ArbPing 提供的是人工复核提醒，不是套利策略，也不是自动下单的套利机器人。

Official source: <https://arbping.top/en/products/cex-scanner>
