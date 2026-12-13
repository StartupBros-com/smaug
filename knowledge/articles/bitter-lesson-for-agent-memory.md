---
title: "The bitter lesson for agent memory"
type: article
date_added: 2026-12-02
source: "https://hatchery.build/blog/the-bitter-lesson-for-agent-memory"
author: "Arjun Kumar"
tags: [agent-memory, event-logs, benchmarks, agentic-search, hatchery]
via: "Twitter bookmark from @arjunkmrm"
---

Hatchery essay arguing that an agent running SQL queries over its own raw event logs reaches state of the art on all major agent-memory benchmarks, and keeps improving as the underlying model gets smarter. The captured page held only the table of contents and metadata, so this note relies on the author's tweet and the page description.

## Key Takeaways

- Agentic search over an uncompressed event log beats specialised memory systems on major benchmarks and scales with model intelligence.
- Engineered memory stores lose task-relevant information when they compress; deferring compression to query time avoids that loss.
- "Dreaming" (offline consolidation) adds no meaningful gain over raw logs on stronger models.
- Framing: the goal of memory is to raise the epistemic value of search over an event log. Proposed design is a hierarchy of derived views over an immutable event log.
- Page outline: survey of memory systems (encoding, consolidating, retrieving experience), experimental setup, results, and discussion.

## Links

- [Article](https://hatchery.build/blog/the-bitter-lesson-for-agent-memory)
- [Original Tweet](https://x.com/arjunkmrm/status/2128150195246661867)
