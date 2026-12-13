---
title: "xagent"
type: tool
date_added: 2026-12-05
source: "https://github.com/atbe/xagent"
tags: [agents, claude-code, codex, mcp, subagents, cli]
via: "Twitter bookmark from @atbeme"
---

xagent is a single-binary Go CLI and MCP server that lets a coding agent delegate to subagents from different model families (claude, codex, and Antigravity's agy) using the flat-rate CLI subscriptions already logged in on the machine. The author open-sourced it as the setup behind a viral cross-model workflow where one lab's model orchestrates and another's builds.

## Key Features

- Cross-model delegation and adversarial review: a different model family reviews code instead of self-grading, catching blind spots a same-family review shares
- Subscription-first: strips shell API keys so calls use logged-in subscriptions rather than pay-per-token credits; `xagent doctor --probe` verifies this with poisoned keys
- Works with Claude Code, Codex CLI, Antigravity, and OpenCode; supports isolated worktree delegation
- Utilities such as `xagent logs -f`, `stats` (API spend avoided), SHA-256 verified self-update; TLA+ spec included

## Links

- [GitHub](https://github.com/atbe/xagent)
- [Original Tweet](https://x.com/atbeme/status/2129349146654163051)
