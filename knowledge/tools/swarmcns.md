---
title: "SwarmCNS (EOS) - Git-native Central Nervous System for AI coding agents"
type: tool
date_added: 2026-12-05
source: "https://github.com/swarmcns/swarmcns"
tags: [agents, multi-agent, coding-agents, mcp, git, orchestration]
via: "Twitter bookmark from @novaspivack"
---

SwarmCNS (the repo behind Nova Spivack's "EOS", Epic Operating System) is a Fair Source (FSL-1.1-Apache-2.0), Python 3.10+ stdlib plus PyYAML coordination layer that keeps project plans, task cards, decisions and evidence as Git-versioned Markdown and YAML. It lets Claude Code, Codex, Antigravity, Cursor/Grok Build and other agents share one repo without context loss, status drift, stale "done" claims or collisions. No database, no SaaS, no LLM calls in the core. Bookmarked as a worked-out answer to multi-agent coordination on large, multi-week projects.

## Key Features

- Atomic card claim/release (POSIX flock compare-and-swap) plus declared file-scope locks so multiple agents and IDEs never double-claim work
- Claimed-card immutability: humans queue follow-on cards or leave directives in an owner inbox instead of editing running work
- Tamper-evident SHA-256 verification receipts, hash-bound evidence that goes stale when files change, and `validate --strict` guardrails (dependency cycles, broken spec links, edited append-only decisions)
- Optional cross-model review (Writer != Auditor), blind holdout scenarios, formal Lean 4 / TLA+ invariants, and an agent-immutable constitution with a kill switch for autopilot
- Zero-CDN local Mission Control dashboard (kanban, dependency graph, knowledge graph, evidence ledger) and an MCP server
- Works with any MCP or ACP client; ~175 stars at time of bookmarking

## Links

- [GitHub](https://github.com/swarmcns/swarmcns)
- [Write-up](https://www.novaspivack.com/technology/introducing-eos-epic-operating-system)
- [Original Tweet](https://x.com/novaspivack/status/2129264332483776961)
