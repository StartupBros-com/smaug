---
title: "prosode"
type: tool
date_added: 2026-12-13
source: "https://github.com/jordan-gibbs/prosode"
tags: [fine-tuning, lora, writing-style, mcp, claude-code, ai-writing]
via: "Twitter bookmark from @samclaassen"
---

Prosode trains private voice LoRA adapters on the pre-RLHF Qwen3.5-9B-Base model from 20 to 200 of your own writing samples (about 3 minutes on an H100/H200), then exposes the result over MCP. The coding agent supplies exact facts, ticket numbers and URLs in generic prose, and Prosode rewrites that draft in your voice, using NLI-based fact reranking to avoid invented numbers or claims. Bookmarked as evidence that fine-tuning on a personal writing style to pass AI-text detection is now easy.

## Key Features

- LoRA adapters on pure pre-RLHF Qwen3.5-9B-Base, trained from 20-200 writing samples
- Inference-time semantic fact reranking via cross-encoder/nli-deberta-v3-small
- Hosted Streamable HTTP MCP (Browser OAuth 2.1) or self-host on your own CUDA GPU
- Plugins for Claude Code, Codex, Cursor and Gemini CLI; MIT licensed
- Claims 100% human-written on Pangram 4.1 benchmark

## Links

- [GitHub](https://github.com/jordan-gibbs/prosode)
- [Original Tweet](https://x.com/samclaassen/status/2131152552406495566)
