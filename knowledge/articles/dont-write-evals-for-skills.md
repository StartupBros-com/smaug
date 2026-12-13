---
title: "Don't write evals for your skills"
type: article
date_added: 2026-12-05
source: "https://blog.mastykarz.nl/dont-write-evals-skills/"
author: "Waldek Mastykarz"
tags: [evals, agent-skills, ai-agents, testing]
via: "Twitter bookmark from @waldekm"
---

Argues that evals for agent skills should start from the user's task, not from the skill itself. An eval that only runs with the skill installed measures instruction-following, not whether users are better off, and it hides cases where the agent never needed the skill.

## Key Takeaways

- Define realistic user scenarios and a definition of "good" independent of the skill, then run the eval first with no skill installed to see whether a problem exists at all.
- Criteria that reward using the skill score a run as a failure even when the agent met the requirements without help.
- A skill is one of several possible fixes. Evidence may show that correcting a misleading documentation example helps every agent without adding an install dependency.
- To evaluate an existing skill, compare agent-without-skill against agent-with-skill over repeated runs, tracking both success rate and task cost.
- Also test tasks the skill was not designed for, since an always-available skill can load unneeded instructions and make other work worse.
- Evals describe user tasks, so they should outlive the skill as models improve and handle those tasks natively.

## Links

- [Article](https://blog.mastykarz.nl/dont-write-evals-skills/)
- [Original Tweet](https://x.com/waldekm/status/2129220153611022828)
