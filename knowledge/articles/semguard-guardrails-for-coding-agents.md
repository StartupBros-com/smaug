---
title: "semguard: guardrails for coding agents"
type: article
date_added: 2026-12-07
source: "https://semguard.leostera.dev/"
author: "Leo (leostera)"
tags: [ai-agents, guardrails, static-analysis, datalog]
via: "Twitter bookmark from @leostera"
---

semguard is a fast, deterministic semantic guardrail tool for coding agents. Project rules (code quality, safety, product guidelines, domain invariants, team conventions) are expressed as checks that run over a graph of facts extracted from tree-sitter ASTs, evaluated by a streaming parallel Datalog engine. When an edit breaks a rule, the agent is shown which line to fix and why. The same checks run locally at every agent turn and in CI.

## Key Takeaways

- Pipeline: tree-sitter parsers, a fact graph over all ASTs, then Datalog rules (`.semguard/rules/*.dl`) run in a streaming parallel engine
- Fast enough to run on every agent turn, so prose guidelines in AGENTS.md become enforced checks instead of suggestions
- Ships built-in rule packs (Swift, YAML/GitHub Actions, Rust, TypeScript) plus project-specific rules such as "never rename over someone else's work" or "examples use the public API"
- Onboarding is one prompt: the agent follows `install.md` and offers to migrate existing agent rules while leaving the original guides unchanged
- Works with Claude Code, Codex, OpenCode, and Pi; there is also an in-browser try page and an llms.txt

## Links

- [Article](https://semguard.leostera.dev/)
- [Original Tweet](https://x.com/leostera/status/2129959114742661446)
