---
title: "Knowledge Wiki (Anthropic claude-quickstarts managed-agents)"
type: tool
date_added: 2026-11-28
source: "https://github.com/anthropics/claude-quickstarts/tree/main/managed-agents/knowledge-wiki"
tags: [anthropic, claude, knowledge-base, agents, markdown, haiku, cost]
via: "Twitter bookmark from @aibuilderclub_"
---

Knowledge Wiki is a knowledge-base pattern published as a quickstart in Anthropic's claude-quickstarts repo (managed-agents/knowledge-wiki). An agent reads your documents once, extracts facts, cross-checks them against each other, and files them into linked Markdown pages. Every fact keeps a pointer to its source, and when two documents disagree the wiki records the conflict instead of silently picking one.

Afterwards a small model (Haiku) answers questions from the wiki and never touches the raw files. Per the tweet's summary of Anthropic's benchmark, Haiku with the wiki scored within a point of Sonnet searching the raw docs, at roughly 1/15 the cost per answer. Note: the fetched content was only the parent repo README, so details here come from the tweet.

## Key Features

- One-time read and fact extraction into linked Markdown pages
- Per-fact source tracking and recorded conflicts between documents
- Cheap model answers repeat questions from the wiki instead of raw docs
- Best fit: repeat questions over documents that rarely change

## Links

- [GitHub](https://github.com/anthropics/claude-quickstarts/tree/main/managed-agents/knowledge-wiki)
- [Original Tweet](https://x.com/aibuilderclub_/status/2126891549716090955)
