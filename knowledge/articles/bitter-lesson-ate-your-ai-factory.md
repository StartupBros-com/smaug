---
title: "The Bitter Lesson Ate Your AI Factory"
type: article
date_added: 2026-12-03
source: "https://zmievsa.org/posts/the-bitter-lesson-ate-your-ai-factory/"
author: "Stanislav Zmiev"
tags: [ai, agents, bitter-lesson, workflows]
via: "Twitter bookmark from @bibryam"
---

Stanislav Zmiev argues that every AI workflow layered on top of a model (prompt engineering, harness engineering, spec-driven development, Ralph loops, software and dark factories) gets made obsolete by the next, smarter model, per Sutton's bitter lesson. He notes that many people keep using outdated workflows for months after they stop helping, and that modern models often perform worse with constraining skills and factories.

## Key Takeaways

- Domain knowledge, harnesses and workflows added above a model get outshone by larger, smarter models, as with chess search beating encoded human chess knowledge in 1997.
- Benchmarks support this: Dan Luu's test of 26 testing instructions and popular testing skills on agents implementing Zstd found "no additional instructions" did well above average, and Kun Chen measured that asking agents to do TDD makes them worse.
- On DeepSWE, a near-bare mini-swe-agent matched or beat Claude Code and Codex CLI.
- Each model generation killed a workflow: o1 made few-shot and chain-of-thought prompting irrelevant, Sonnet 3.7 made meticulous prompts irrelevant, Opus 4.5 made agentic coding viable for work, and GPT-5.4 made plan mode, spec-driven development and Ralph loops unnecessary.
- The only part of spec-driven development still useful is gathering requirements from a user, which the /grill-with-docs skill handles better.

## Links

- [Article](https://zmievsa.org/posts/the-bitter-lesson-ate-your-ai-factory/)
- [Original Tweet](https://x.com/bibryam/status/2128404873100374372)
