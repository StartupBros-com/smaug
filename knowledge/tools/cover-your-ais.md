---
title: "cover-your-ais"
type: tool
date_added: 2026-11-22
source: "https://github.com/jdpru/cover-your-ais"
tags: [prompts, agents, cost-optimization, safety, context-compaction]
via: "Twitter bookmark from @jdpruettt"
---

A small GitHub repo of copy-paste prompts for coding agents that audit your own setup for AI-related problems ("catching AI bullshit before it becomes your problem"). The bookmarked prompt, Context Compaction Cost Check, has the agent test whether NVIDIA's context compaction recipe makes your LLM agent cheaper at real prices without lowering task success, behind an off-by-default flag. The author claims potential 2x-9x cost savings without quality drop.

## Key Features

- Context Compaction Cost Check: tests NVIDIA's compaction recipe against real prices and task success, behind an off-by-default flag
- AI Codebase & Dev Environment Safety Audit: looks for production credentials, destructive commands and unsafe agent permissions
- Google Workspace Agent API Migration Check: finds REST API calls to replace before Google's Feb 1, 2027 enforcement
- Sandbox Description Check: drafts a sandbox description and gap-reporting tool based on Anthropic's Siren study
- Usage: copy a prompt's code block into your agent, start read-only, approve only fixes you understand

## Links

- [GitHub](https://github.com/jdpru/cover-your-ais)
- [Prompt](https://github.com/jdpru/cover-your-ais/blob/main/prompts/context-compaction-cost-check.md)
- [Original Tweet](https://x.com/jdpruettt/status/2124628854308474892)
