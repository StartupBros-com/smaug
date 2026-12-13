---
title: "The Ghosts of Polymarket: When Off-Chain Matches Meet On-Chain Reverts"
type: article
date_added: 2026-12-02
source: "https://arxiv.org/abs/2606.16852"
author: "arXiv 2606.16852 authors (not named in extracted abstract page)"
tags: [polymarket, prediction-markets, defi, security, settlement, arxiv]
via: "Twitter bookmark from @Swarajp"
---

Security paper on Polymarket's hybrid design, which matches orders off-chain and settles them on-chain later. That gap creates "Ghost Fills": an order shown as matched can still revert at settlement, so the fill is only a promise. The authors built GhostHunter to reconstruct failed settlements from on-chain traces and attribute them to attack patterns.

## Key Takeaways

- Across 2,037,304 reverted matchOrders() transactions, 994,196 reverts were attributed to four attack vectors: Nonce Bump, Balance Drain, Allowance Revoke and Proxy Trap (37 evolving variants).
- Traders use the gap as a free option. They void a matched order if the price moves against them and let it settle if it moves in their favor. This enables risk-free prediction, arbitrage-bot hunting and liquidity reward manipulation.
- Cancelled orders spared their owners an estimated $103.7M in net losses. The attacks cost the operator about 2.17M POL (roughly $162K) in gas, and up to 24.3% of transactions reverted at peak hours, a de facto DoS.
- Code derived from the flawed contract appears in 167 independent contracts across 10 chains, holding at least $23M in user funds.
- Disclosed to affected parties and only partially mitigated. The tweet thread says V2 and deposit wallets closed part of the problem and the structural gap remains. The proposed long-term fix is matching and settlement in a single atomic step, as on a fully onchain order book.

## Links

- [Article](https://arxiv.org/abs/2606.16852)
- [Original Tweet](https://x.com/Swarajp/status/2128023773790228674)
