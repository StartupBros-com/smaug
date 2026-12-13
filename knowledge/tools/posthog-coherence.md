---
title: "Coherence (PostHog)"
type: tool
date_added: 2026-12-13
source: "https://github.com/PostHog/coherence"
tags: [agents, code-quality, claude-code, hooks, architecture]
via: "Twitter bookmark from @_danilo"
---

Coherence is a PostHog open-source TypeScript tool that plugs into coding agents' hooks (Claude Code, Codex, Antigravity) to give them structural information, decision history and project context at edit time. Its premise is that using more inference to review inference-written code is wasteful, so it detects bad changes with cheap, deterministic checks instead. Bookmarked via Danilo Campos as a way to stop agent-driven codebases from accumulating duplicated code, tangled dependencies and unchecked security surfaces.

## Key Features

- Mirrors: catches duplicated definitions, hand-typed lists that should derive from an existing type or enum, and retired imports before an edit lands
- Component boundaries: enforces declared layers, exposed surfaces and acyclic imports at edit time, stop time and in CI, with a shrink-only baseline for legacy code
- Chokepoints: uses the language server to document and monitor security-sensitive surfaces and warns when an agent bypasses them
- Lexicon and machine-checkable specs keep architecture docs in agreement with the code
- Refutation: perturbation-based test validation to catch fake tests written by agents
- Stores agent decisions and practices alongside the code, plus a web UI showing components and agent activity
- Supports TypeScript/JavaScript, Python, Rust and Go (opt-in); CI install for GitHub in fail or comment mode

## Links

- [GitHub](https://github.com/PostHog/coherence)
- [Original Tweet](https://x.com/_danilo/status/2129061685423903015)
