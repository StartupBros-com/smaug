---
title: "Freehand: The Bitter Lesson Comes to Agent Harnesses"
type: article
date_added: 2026-12-05
source: "https://microsoft.github.io/FreeHand/"
author: "Zezi Zeng et al. (Microsoft)"
tags: [agents, agent-harness, benchmarks, bitter-lesson]
via: "Twitter bookmark from @badlogicgames"
---

Microsoft research page arguing that heavyweight agent scaffolding has become a cage for frontier models. Freehand gives the model only a shell, its own memory and a usage meter, and lets it decide everything else. The page reports results across five benchmarks and three frontier models, claiming better, cheaper and faster runs than elaborate harnesses, with case studies. Note: only the page metadata was captured, so details below come from the abstract. Mario Zechner (@badlogicgames) recommends it as Microsoft learning the lessons of his minimal "pi" harness, with caveats.

## Key Takeaways

- Design: shell access, self-managed memory, and a cost meter; the model controls the rest
- Evaluated on five benchmarks and three frontier models; claimed gains in quality, cost and speed
- Frames harness complexity as a crutch that turns into a cage as models improve

## Links

- [Article](https://microsoft.github.io/FreeHand/)
- [Original Tweet](https://x.com/badlogicgames/status/2129298900251263188)
