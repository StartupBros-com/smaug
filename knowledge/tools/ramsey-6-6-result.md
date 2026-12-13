---
title: "Ramsey-6-6-result"
type: tool
date_added: 2026-11-30
source: "https://github.com/Ergodex-Labs/Ramsey-6-6-result"
tags: [math, agents, swarms, proofs, github]
via: "Twitter bookmark from @ergodexlabs"
---

Ergodex Labs' repository with a computer-assisted proof that R(5,6) <= 81 and R(6,6) <= 144, with reproducible Python and C++ verification. The previous published upper bound for R(6,6) was 160. The bound was found as a side result of benchmarking medium-sized Gemini Neon agent swarms on a single cloud VM, then written up by an LLM. The authors say total cost was in the low thousands of dollars and that they are not practicing mathematicians.

The proof strengthens a flag-algebra semidefinite program (SDP) with recursive neighborhood constraints. It uses McKay's Ramsey graph catalogues and a gluing argument for neighborhoods. The README notes related unpublished work (Norin-Turcotte-Volec, Brosch-Polak) claiming 147.

## Key Features

- Six-page paper (proof.pdf, with proof.tex source) deriving R(5,6) <= 81 and then R(6,6) <= 144
- `verify.py full --workers N` replays all derived bounds and checks exact SDP certificates (Linux, Python 3.10+, C++17 compiler)
- Framed by the authors as evidence that well-orchestrated agent swarms on modest budgets can push open math problems

## Links

- [GitHub](https://github.com/Ergodex-Labs/Ramsey-6-6-result)
- [Original Tweet](https://x.com/ergodexlabs/status/2127238203958788567)
