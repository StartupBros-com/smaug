---
title: "weaponized-curiosity"
type: tool
date_added: 2026-11-23
source: "https://github.com/ayushrajsinghparihar/weaponized-curiosity"
tags: [agent-skills, research, autoresearch, claude-code, codex]
via: "Twitter bookmark from @PariharCodes"
---

A portable agent skill for Codex and Claude Code that does evidence-driven research, experimentation and bounded optimization. It turns a plain-language question into a research run that starts with the evidence most likely to change the answer. It was inspired by @archiexzzz's workflow of high-effort web research, debating sub-agents, small verification experiments and an autoresearch loop.

## Key Features

- Install with `npx skills add AyushRajSinghParihar/weaponized-curiosity --skill weaponized-curiosity`
- Modes: Quick, Deep (up to four independent workers whose findings are compared), Extreme, and Autoresearch (optimize a measurable target against a fixed evaluator with trial limits)
- Budgets can be set in plain English or as `searches=12 experiments=2 minutes=10`
- Saves a report, trial results and a checkpoint under `.research/<run-id>/` so runs can be resumed
- README cites a guarded optimization run that was about 41x faster but failed a memory cap, so the skill rejected it

## Links

- [GitHub](https://github.com/ayushrajsinghparihar/weaponized-curiosity)
- [Original Tweet](https://x.com/PariharCodes/status/2124987196709245394)
