---
title: "partner-skill"
type: tool
date_added: 2026-12-05
source: "https://github.com/cheese-cakee/partner-skill"
tags: [agent-skills, claude-code, parallel-agents, worktrees, flow-state]
via: "Twitter bookmark from @cheese_cakee_9"
---

A workflow skill (`SKILL.md`) paired with a zero-dependency Python gate script (`partner.py`) that keeps you focused on one engineering problem while independent, test-backed tasks run in separate git worktrees. The author built it to recover flow state when working with many coding agents. Roughly 29 stars at bookmark time.

## Key Features

- `/partner` mode: the agent reads actual files, logs and tests before agreeing or pushing back, and only interrupts immediately for P0 stops (irreversible actions, budget limits, disk evidence contradicting the plan); everything else is queued until you "pull" or "sync"
- Proves one thin end-to-end slice on main before fanning out parallel workers on disjoint file globs
- `partner.py` gate: verifies clean commits, path globs, pinned oracle files, no added test skips or silent broad excepts, diff size limits, and runs a pinned proof command with 2-strike quarantine
- Queue commands (`check`, `block`, `halt`, `can-spawn`, `pull`) with spawn backpressure when 3+ results are unpulled
- 12-case A/B eval: 12/12 with /partner vs 9/12 vanilla, at slightly higher cost and latency
- Installs via `npx skills add cheese-cakee/partner-skill`; works across Claude Code, Codex, Cursor, Gemini CLI and others

## Links

- [GitHub](https://github.com/cheese-cakee/partner-skill)
- [Original Tweet](https://x.com/cheese_cakee_9/status/2129255731451027701)
