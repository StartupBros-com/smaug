---
title: "polymarket-avellaneda-stoikov-market-maker (Polybot)"
type: tool
date_added: 2026-12-13
source: "https://github.com/Polytutor-AI-Labs/polymarket-avellaneda-stoikov-market-maker"
tags: [polymarket, market-making, trading, avellaneda-stoikov, black-scholes, hyperliquid, reinforcement-learning]
via: "Twitter bookmark from @polytutor"
---

Polybot is an open-source two-sided market maker for Polymarket BTC binary (YES/NO) markets. It prices each contract with a Black-Scholes cash-or-nothing formula (fair value = N(d2)), centres quotes on that fair value with an Avellaneda-Stoikov style inventory skew, and can offset the resulting BTC delta with a Hyperliquid perpetual. A PPO reinforcement-learning quoting policy trained on the same tick history is included so the heuristic can be compared against a learned rule. Live trading is off by default (`LIVE_MODE=False`, `HEDGE_DRY_RUN=True`). Bookmarked as a concrete reference for quant-style prediction-market making.

## Key Features

- Spot from the Binance BTCUSDT trade stream; volatility from the Deribit option surface, with a Kalman-filter fallback blending implied and 60-minute realised vol
- "AS-lite" quoting: inventory skew plus half-spread (default 3 cents), per-market inventory and gross-share caps, YES/NO quotes kept complementary so resting bids cannot be lifted for a locked-in profit
- Microstructure widening on book imbalance, one-sided momentum, and VPIN toxic-flow detection; optional fill-and-kill taker when model edge exceeds a threshold
- Binary delta hedge via Hyperliquid perp (`execution/hedge_manager.py`)
- PPO agent baseline and reproducible backtest on identical tick data

## Links

- [GitHub](https://github.com/Polytutor-AI-Labs/polymarket-avellaneda-stoikov-market-maker)
- [Original Tweet](https://x.com/polytutor/status/2129939195456315624)
