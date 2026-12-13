---
title: "Our PRs doubled every 45 days. Here's how code review kept up."
type: article
date_added: 2026-12-13
source: "https://claude.dev/blog/our-prs-doubled-every-45-days/"
author: "Mohamed Hegazy"
tags: [code-review, claude-code, engineering, ai-agents]
via: "Twitter bookmark from @ClaudeDevs"
---

An Anthropic engineering post (published 2026-12-08) on how the Claude Code CLI and Claude apps teams kept up as PR volume doubled roughly every 45 days. From June to October they merged more than 7x as many changes while the revert rate fell by about two thirds. The approach: a tunable, deterministic approval policy (Claude Approvals, in beta), an eval built from a year of real incidents and reverts, and a model-based classifier that decides which changes need a human.

## Key Takeaways

- Adding an AI reviewer alone is not enough; if a person must approve every change, people remain the bottleneck.
- Claude Approvals runs deterministic checks and classifiers, and can detect whether a PR's intent or shape changed enough to require re-approval after a push.
- Safety was defined by outcomes (user-impacting incidents, trending public issues, reverts, fix-forwards, failed canary promotions), not subjective review comments, giving a single source of truth for evals.
- Code Review was tuned on that dataset and caught close to 80% of real incidents in the eval by end of September; it skips drafts, comments on patterns rather than instances, and avoids nits.
- A complex multi-vector risk decision tree had poor precision; a simple prompt describing the product, risks and costly areas worked better, validated on held-out historic PRs.
- Share of merged PRs landing with one human or fewer rose from about 62% to about 96%; high-risk areas (billing, user data, security, auth, compliance) still need humans.
- Risky areas prompted design changes, e.g. shrinking the CLI startup path so crashes there are isolated.

## Links

- [Article](https://claude.dev/blog/our-prs-doubled-every-45-days/)
- [Original Tweet](https://x.com/ClaudeDevs/status/2130803209757458886)
