---
title: "Eidetic Engine (ee): long-term memory for coding agents"
type: article
date_added: 2026-11-24
source: "https://eidetic-engine.org/"
author: "Jeffrey Emanuel (@doodlestein)"
tags: [agent-memory, coding-agents, cli, rust]
via: "Twitter bookmark from @doodlestein"
---

Project site for EideticEngine (ee), an open-source local memory system for coding agents. Per the site, it stores the rules, decisions, failures and fixes agents learn, and gives each new session a context pack that fits a token budget, with every item's source and the reason it was chosen. It ships as one Rust binary with no cloud service. The site content is a JS-rendered page, so only the title and meta description were extracted; the rest comes from the tweet.

## Key Takeaways

- Agents decide what to remember and store it through the `ee` CLI, rather than relying on passive summaries like Claude Code or ChatGPT memory
- Aimed at open-ended, uncertain work (research, trading systems, tracking a public company) where a fixed plan does not fit
- Designed for agents, not humans; the `/eidetic-engine-cli` skill is the easiest way to start
- Author reports 14.5k commits and 29 releases over 7 months

## Links

- [Article](https://eidetic-engine.org/)
- [Original Tweet](https://x.com/doodlestein/status/2125406662836048030)
