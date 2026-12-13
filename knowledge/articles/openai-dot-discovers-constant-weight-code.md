---
title: "My OpenAI Dot made a discovery without me asking"
type: article
date_added: 2026-12-13
source: "https://echo.ls/dots-cwc/"
author: "echo.ls"
tags: [ai-agents, openai, mathematics, autonomy]
via: "Twitter bookmark from @gdb"
---

A mathematician who had been lukewarm about OpenAI's always-on "dots" agents asked his dot to monitor the internet for updates on problems he cares about. On December 4, 2026 the dot unprompted sent him a new constant-weight code with 633 words for A(32,12,15), beating the 630 listed in Brouwer's table. It had taken Drake Stapleton's 630-word code from two days earlier as a seed, enumerated the 2^20 words in its affine span, kept the weight-15 words, and searched for compatible swaps, all on ordinary CPU in its hosted JavaScript runtime. The author reconstructed and independently verified the result. Greg Brockman shared it as an example of proactive discovery.

## Key Takeaways

- The dot found a fresh result while monitoring, chose to try improving it, and ran the search on its own hosted compute
- The search reached 632 and then 633 via a three-out, four-in swap; the whole pass took about 12 seconds, with about 17 more seconds to verify
- The result is a verified lower bound, not a proof of optimality, and the author calls it low-hanging fruit
- The author notes persistent chat makes it unclear whether earlier prompts caused the initiative
- The page notes the result was later improved by others, including Aleksander Allen and Sam Altman

## Links

- [Article](https://echo.ls/dots-cwc/)
- [Original Tweet](https://x.com/gdb/status/2129079697212629083)
