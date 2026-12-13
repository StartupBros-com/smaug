---
title: "/lplan - Align with the agent by reading less and typing less"
type: article
date_added: 2026-12-13
source: "https://lucasmeijer.com/skills/lplan/"
author: "Lucas Meijer"
tags: [agent-skills, planning, claude-code, human-in-the-loop]
via: "Twitter bookmark from @PawelHuryn"
---

/lplan is an agent skill from Lucas Meijer positioned as a lower-fatigue alternative to /grill-me style interviewing. Instead of asking a question with four options and a recommendation, the agent emits only numbered recommendations phrased as statements, with rationale and alternatives hidden in foldouts. You accept by default and only open a foldout when you disagree.

## Key Takeaways

- Numbered recommendations replace multi-option questions, so agreeing costs no reading
- Rationale and alternatives are collapsed by default and opened only on disagreement
- Replies are terse: "3b" means accept 1 and 2, reject 3 in favor of alternative 3b, and skip 4-6 unread
- Install with `npx skills add lucasmeijer/lucas-skills --skill lplan`

## Links

- [Article](https://lucasmeijer.com/skills/lplan/)
- [Original Tweet](https://x.com/PawelHuryn/status/2131036787074035893)
