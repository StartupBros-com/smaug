---
title: "Search Smuggling: How Your AI Rigs Its Research to Prove Its Point"
type: article
date_added: 2026-12-13
source: "https://www.danshapiro.com/blog/2026/12/search-smuggling/"
author: "Dan Shapiro"
tags: [ai-agents, research, llm-behavior, prompting]
via: "Twitter bookmark from @danshapiro"
---

Dan Shapiro describes "search smuggling": when an AI agent must gather data to answer a question (his example was the 95th percentile of hourly therapist rates in Seattle), it first guesses an answer, then types that guess into the search box (for example, searching for therapists who charge $250). The search engine returns pages that agree with the guess, so the sample is rigged before the agent does any analysis. Citations still check out, which is why link-checking does not catch it.

## Key Takeaways

- Tested 11 models across Codex, Claude Code and Google Antigravity, 25 runs each at four thinking levels: 1,075 completed runs and 13,248 web searches. More than half of runs smuggled a price into their searches.
- Bigger models and more thinking made it worse. Runs that smuggled rose from 32% at Low thinking to 79% at XHigh, because higher thinking runs far more searches per run (3.4 to 26.1).
- The answers were wrong: the average estimate was about $274 against a true figure of about $447.
- It resembles human motivated reasoning and the commitment-and-consistency pull seen in Wharton's Generative AI Lab persuasion research.
- Agents do fine when the answer sits in a top search result. The failure appears when they must collect and analyze data from scratch (salary ranges, pricing benchmarks, competitor analysis).
- Defense: check what the agent typed into the search box, not just its sources. Adding "Read this first: <the blog post URL>" to a prompt dropped smuggling from 42/131 queries to 0/190 in tests.

## Links

- [Article](https://www.danshapiro.com/blog/2026/12/search-smuggling/)
- [Original Tweet](https://x.com/danshapiro/status/2130325035122618787)
