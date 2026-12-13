---
title: "Hops: memory for coding agents, built from the transcripts they already write"
type: article
date_added: 2026-12-11
source: "https://frontier.every.to/experiments/hops-memory-for-coding-agents-built-from-the-transcripts-they-already-write"
author: "Jannik Jung (Every Frontier)"
tags: [agents, memory, claude-code, codex, every]
via: "Twitter bookmark from @danshipper"
---

Every Frontier experiment #80 (stage: exploring) from Jannik Jung. Hops is a local memory layer for Claude Code and Codex where the raw session log remains the source of truth, with summaries and a cited wiki built on top for fast, cheap answers. It tests whether coding agents can remember past work by searching the transcripts they already write, and whether a cache of summaries plus a cited wiki beats the raw log alone. Jung reproduced Arjun Kumar's "The Bitter Lesson for Agent Memory" (searching raw logs can beat specialized memory systems) and built the cache Kumar proposed; on the same benchmark Claude answered in 8 seconds instead of 23. Most of the article body is members-only, so this note is based on the public metadata, screenshot captions and the tweet.

## Key Takeaways

- Raw transcripts stay canonical; summaries and a wiki are a derived cache, not a replacement
- Wiki pages carry numbered source citations that open the original transcript turn
- Benchmarked on a public LongMemEval chat history; answer time dropped from 23s to 8s with the cache
- A stats page tracks freshness and per-stage update cost

## Links

- [Article](https://frontier.every.to/experiments/hops-memory-for-coding-agents-built-from-the-transcripts-they-already-write)
- [Original Tweet](https://x.com/danshipper/status/2131416178601951588)
