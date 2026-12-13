---
title: "Persistent reasoning (OpenAI API guide)"
type: article
date_added: 2026-12-11
source: "https://developers.openai.com/api/docs/guides/persistent-reasoning"
author: "OpenAI"
tags: [openai, reasoning, api, long-running-agents]
via: "Twitter bookmark from @badlogicgames"
---

OpenAI's beta Responses API guide for "persistent mode" on GPT-6.3 Astra, a new thinking level that gives the model more time on a single task than even max reasoning effort. It lets the model question its assumptions and use what it learns from each attempt to improve the next, working for up to 24 hours on things like code migrations, game development or monitoring long-running jobs.

## Key Takeaways

- Enable with `reasoning.experimental.persistent.deadline = "24h"` (the only supported value)
- Must include the hosted `clock` tool and leave reasoning effort unset
- Intended to run with `background: true`; the API is in beta and may change
- Example given: scheduling an 11-week, 12-team soccer season with balance and conflict checks

## Links

- [Article](https://developers.openai.com/api/docs/guides/persistent-reasoning)
- [Original Tweet](https://x.com/badlogicgames/status/2131480908494741941)
