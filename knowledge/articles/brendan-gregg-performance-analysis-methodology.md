---
title: "Performance Analysis Methodology"
type: article
date_added: 2026-11-30
source: "https://www.brendangregg.com/methodology.html"
author: "Brendan Gregg"
tags: [performance, methodology, debugging, systems]
via: "Twitter bookmark from @DanielLockyer"
---

Brendan Gregg's reference page cataloguing named performance analysis methodologies, from his USENIX LISA 2012 talk, the Systems Performance book and the ACM Queue article "Thinking Methodically about Performance". It opens with anti-methods (what not to do) and then lists procedures that give a structured route to root cause instead of ad hoc metric browsing. Bookmarked as a "Yep" reply to a tweet arguing that the best performance win is simply doing less work.

## Key Takeaways

- Analysis without a methodology becomes a fishing expedition; methodologies also tell you when to give up and move on (try a week, not six months).
- Anti-methods to avoid: Blame-Someone-Else, Streetlight (only using familiar tools), Drunk Man / Random Change, Passive Benchmarking, Traffic Light (all green means fine).
- Recommended order to try: Problem Statement, Workload Characterization, USE Method, CPU Profile, Off-CPU Analysis, Time Division.
- Problem Statement asks what makes you think there is a problem, whether it ever performed well, and what changed recently.
- Workload Characterization asks who, why, what and how the load changes over time.
- Drill-Down, Process of Elimination and Time Division all narrow the target step by step until the origin of latency is found and the speedup from a fix can be quantified.
- Deeper pages cover the USE Method, TSA Method, Off-CPU Analysis and Active Benchmarking.

## Links

- [Article](https://www.brendangregg.com/methodology.html)
- [Original Tweet](https://x.com/DanielLockyer/status/2127552703371120873)
