---
title: "pstack: Recipes and Pitfalls guide"
type: tool
date_added: 2026-11-29
source: "https://github.com/cursor/plugins/blob/main/pstack/docs/guide/10-recipes-and-pitfalls.md"
tags: [cursor, plugins, pstack, agents, skills, workflow]
via: "Twitter bookmark from @cu30rry_"
---

Chapter 10 of the pstack guide inside the cursor/plugins repo (see also the pstack tool note). @cu30rry_ summarized it in Japanese as "10 things not to do with pstack", all of which waste tokens or get in the agent's way.

## Key Features

- Do not list skills in the prompt (e.g. "/architect -> /arena -> /interrogate"); it overrides the playbook's order. State only the goal and constraints.
- Give a concrete done condition (a command that passes or fails, or an artifact); "make it better" gives /loop nothing to check.
- Do not hand the agent a root-cause hypothesis first; it only searches where you point. Have it restate the problem first.
- Do not decide on the first design; get several via prototype or /architect and choose on evidence.
- Do not polish plans that have no code; prototype first, then review the result.
- One worktree per parallel agent, or use cloud agents, otherwise they overwrite each other.
- Do not run /loop without verification; run a verification skill first.
- Do not trust unmeasured numbers; run /benchmark-checklist.
- Fix repeated mistakes in the repo with /correct, not by hand in chat.
- Do not accept "build passed" as success; demand the actual command, action, and stored value as evidence.

## Links

- [GitHub](https://github.com/cursor/plugins/blob/main/pstack/docs/guide/10-recipes-and-pitfalls.md)
- [Original Tweet](https://x.com/cu30rry_/status/2126983256562118935)
