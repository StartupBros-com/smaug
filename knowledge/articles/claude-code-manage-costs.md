---
title: "Manage costs effectively (Claude Code docs)"
type: article
date_added: 2026-11-23
source: "https://code.claude.com/docs/en/costs.md"
author: "Anthropic"
tags: [claude-code, costs, usage, prompt-cache, docs]
via: "Twitter bookmark from @TekonBurns"
---

The Claude Code documentation page on tracking and reducing token spend. It covers the `/usage` command, team spend limits, and ways to cut usage through context management, model selection, extended thinking settings and preprocessing hooks. The bookmark highlights two recent additions: a `Prompt cache (main)` line in the `/usage` Session block, and an `f` shortcut that applies recommendations.

## Key Takeaways

- Enterprise average cost is about $13 per developer per active day and $150-250 per month, with 90% of users under $30 per active day
- `/usage` shows a `Prompt cache (main)` line (v2.1.251+) with request count, share of input tokens from cache, misses, expected rebuilds and warm/cold state; v2.1.260+ names a likely cause for the last miss (e.g. tool definitions changed). It covers the main conversation only, not subagents
- On Pro/Max/Ultra/Team/Enterprise plans, `/usage` attributes recent usage to skills, subagents, plugins and MCP servers and lists recommendations; v2.1.242+ also shows the heaviest `/loop` tasks
- Pressing `f` in `/usage` (v2.1.305+) runs any `/effort` command shown in a recommendation row, then gives Claude one prompt covering the other rows it can act on; rows ending in `run /compact` and similar need to be run manually
- The `f` hint is not shown while Remote Control is connected
- Press `d` or `w` to switch between the last 24 hours and last 7 days; figures come from local session history only

## Links

- [Article](https://code.claude.com/docs/en/costs.md)
- [Original Tweet](https://x.com/TekonBurns/status/2124783762647253405)
