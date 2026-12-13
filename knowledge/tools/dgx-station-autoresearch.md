---
title: "dgx-station-autoresearch"
type: tool
date_added: 2026-12-01
source: "https://github.com/tobi/dgx-station-autoresearch"
tags: [llm, inference, rust, cuda, autoresearch, github]
via: "Twitter bookmark from @tobi"
---

dgx-station-autoresearch is Tobi Lutke's Rust + SM103 CUDA LLM inference engine, hardcoded for a single NVIDIA DGX Station GB300 (plus an RTX PRO 2000 Blackwell). It was written from scratch by agents using autoresearch (repeatable experiment loops) for about $500 of tokens, and serves DeepSeek-V4.1-Flash through its `ds serve` command. There is deliberately no portability layer or alternate-machine support.

## Key Features

- Claimed benchmark vs native vLLM on the same GB300: boot 5 s vs ~250 s (~50x), decode 384-434 tok/s vs 254 tok/s, ITL 2.3-2.6 ms vs 3.9 ms, MMLU-Pro 200 parity (84.0% vs 84.5%)
- Zero-allocation hot path using bump and pinned arenas, with native Rust prompt formatting and streaming tool-call parsing
- Thread-per-core monoio io_uring server exposing OpenAI `/v1/responses` and `/v1/chat/completions` plus vLLM-compatible `/metrics`
- O(1) prefix-cached KV pool with Grace UVA tiering, and runtime expert hot-swapping without CUDA graph recapture
- Protocol verification with TLA+ specs

## Links

- [GitHub](https://github.com/tobi/dgx-station-autoresearch)
- [Original Tweet](https://x.com/tobi/status/2127894467030253948)
