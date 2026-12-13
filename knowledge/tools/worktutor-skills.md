---
title: "WorkTutor skills ($work and $tutor)"
type: tool
date_added: 2026-12-13
source: "https://github.com/worktutor/skills"
tags: [agent-skills, ai-workflow, claude-code, codex]
via: "Twitter bookmark from @mikehostetler"
---

WorkTutor is a pair of agent skills by Mike Hostetler built around the Jidoka Work System for planning, doing, and checking AI work. `$work` takes a goal, context, limits, and a check, then carries out the task and shows evidence; `$tutor` coaches the user on how to direct and verify AI work on a real task. The author describes `$work` as an omni-skill that captures his best practices for knowledge work and agentic software engineering.

## Key Features

- `$work <goal>`: delivers a result with evidence, citing sources and listing anything it could not verify
- `$tutor`: practice-and-feedback loop for learning to check AI output; can prepare a Work prompt for the user to send
- Install via `npx skills add worktutor/skills` (supports `--skill`, `--agent`, `--global`, `--copy`)
- Also ships as a plugin for Codex and Claude Code (`/worktutor:work`, `/worktutor:tutor`)
- Follows the Agent Skills specification; no WorkTutor account or MCP connection required

## Links

- [GitHub](https://github.com/worktutor/skills)
- [Original Tweet](https://x.com/mikehostetler/status/2129683293234938330)
