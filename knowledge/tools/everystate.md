---
title: "everystate"
type: tool
date_added: 2026-11-28
source: "https://github.com/mattzcarey/everystate"
tags: [formal-verification, tla-plus, model-checker, rust, agent-skill, claude-code]
via: "Twitter bookmark from @dok2001"
---

A TLA+ model checker written in Rust with no Java dependency, by @mattzcarey. It reads ordinary .tla specs and TLC .cfg files, checks every reachable state, and prints results in TLC's format. It ships with a formal-verification agent skill so a coding agent can model code (for example load/save race conditions), run the checker and report counterexample traces. Bookmarked because @dok2001 used it, following Tobi Lutke's advice to find implicit state machines in a codebase, and found 8 bugs in a personal repo (including leaked Durable Object containers) with checks running in under a second.

## Key Features

- Safety and liveness checking, fairness, symmetry, VIEW and ALIAS
- TLC-compatible text output, exit codes (12 on violation), -tool framing and -dump; -json output for scripts and agents
- Random simulation (-simulate) with seeded, reproducible runs for models too large to enumerate
- Trace conformance (everystate conform) to check a log of the real system against the spec
- Parallel search (-workers N) with results identical to one worker
- PlusCal translator (everystate pcal) matching the Java translator's output
- Standard and community modules built in; native binary or WebAssembly for Node, Bun and workers
- Install via npm, Homebrew or cargo

## Links

- [GitHub](https://github.com/mattzcarey/everystate)
- [Original Tweet](https://x.com/dok2001/status/2126884754423189627)
