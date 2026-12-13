---
title: "Software factory techniques (poteto AIE talk)"
type: video
date_added: 2026-12-07
source: "https://www.youtube.com/watch?v=O_zcc6Xl12g"
channel: "Unknown (AI Engineer talk by @poteto, unverified)"
tags: [agents, software-factory, testing, ci, determinism]
via: "Twitter bookmark from @RaulJuncoV"
status: needs_transcript
---

Linked from poteto's post arguing that "software factory" has become a meaningless term, and that engineers should instead use concrete techniques that push agent judgment into determinism. The post lists those techniques, extracted from the AIE talk. The video itself has not been transcribed.

## Video Info

- **Channel:** Unknown (AI Engineer talk by @poteto, unverified)
- **Title:** Software factory techniques (poteto AIE talk)
- **Why bookmarked:** @RaulJuncoV said a software factory is really types, tests and CI gates in a repo you own, and asked for more lists like poteto's.

## Technique list from the quoted post

- Codebase shape: type systems, illegal states unrepresentable, deep modules, codemods, deleting dead code and legacy APIs.
- Static analysis: type checking, custom lint rules, import-boundary and architecture checks, dead-export detection.
- Testing: integration and e2e, snapshot/golden, property-based, fuzzing, differential, contract and mutation testing.
- Formal methods: TLA+, Lean/Coq, SMT solvers, design by contract.
- Runtime: assertions, deterministic simulation testing, record and replay, observability, canary releases.
- Feedback loop: CI gates, hermetic builds, sandboxes, fast test loops, evals.
- Agent judgment (rules, skills, prompts, review) only where no tool above can decide, and evaluated with an eval suite.

## Transcript

*Pending transcription*

## Links

- [Video](https://www.youtube.com/watch?v=O_zcc6Xl12g)
- [Original Tweet](https://x.com/RaulJuncoV/status/2130060460342800610)
- [Quoted Tweet](https://x.com/poteto/status/2130046873268334977)
