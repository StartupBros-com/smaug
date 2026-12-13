---
title: "statelyai/skills"
type: tool
date_added: 2026-11-29
source: "https://github.com/statelyai/skills"
tags: [claude-skills, xstate, statecharts, tla-plus, formal-verification, github]
via: "Twitter bookmark from @DavidKPiano"
---

Stately's collection of Claude skills for keeping code, docs, and diagrams in sync as a living source of truth readable by humans and AI agents. The `/stately` skill finds implicit state machines in application code, models them, and checks safety, liveness, and deadlock properties, now using mattzcarey's Rust-based `everystate` TLA+ model checker automatically when installed, with a built-in XState checker as a faster shortcut that skips TLA+.

## Key Features

- Skills: model-based-testing (@xstate/test 2.0 beta), readme (keeps READMEs in sync via symbolic HTML comments), state-management, stately, xstate-v5, xstate-v6
- Ships as a Claude Code plugin marketplace (`/plugin marketplace add statelyai/skills`, then `/plugin install stately@stately`) and a Codex plugin
- Bundles the hosted Stately MCP server for saving and opening models in Stately
- Local checking works without signing in

## Links

- [GitHub](https://github.com/statelyai/skills)
- [everystate](./everystate.md)
- [Original Tweet](https://x.com/DavidKPiano/status/2127059214644154855)
