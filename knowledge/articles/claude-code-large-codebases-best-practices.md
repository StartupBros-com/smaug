---
title: "How Claude Code works in large codebases: Best practices and where to start"
type: article
date_added: 2026-12-04
source: "https://claude.com/resources/articles/how-claude-code-works-in-large-codebases-best-practices-and-where-to-start"
author: "Anthropic"
tags: [claude-code, agents, context-engineering, large-codebases]
via: "Twitter bookmark from @pggalaviz"
---

Anthropic guide (published 2026-05-14, first in the "Claude Code at scale" series) on the patterns shared by the most successful Claude Code deployments across configuration, tooling, and org structure for enterprise-scale engineering teams. Only the page metadata was captured by the scraper, so the takeaways below come from the bookmarking tweet's summary of the guide.

## Key Takeaways

- Keep the root CLAUDE.md short: pointers and gotchas only, with detailed guidance living next to the relevant code.
- Start sessions in the folder being changed to cut context noise and wrong guesses.
- Use a read-only subagent to map the code first, then make edits in a second step.
- Revisit configs when a new model ships; rules written for an older model can hold the newer one back.
- Inconsistent config shared across repos (instead of per-repo config) can look like "the model got worse".

## Links

- [Article](https://claude.com/resources/articles/how-claude-code-works-in-large-codebases-best-practices-and-where-to-start)
- [Original Tweet](https://x.com/pggalaviz/status/2128895100797485137)
