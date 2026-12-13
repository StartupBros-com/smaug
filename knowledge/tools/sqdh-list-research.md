---
title: "sqdh-list-research"
type: tool
date_added: 2026-12-03
source: "https://github.com/tuxxy/sqdh-list-research"
tags: [cryptography, secp256k1, lean, research]
via: "Twitter bookmark from @__tux"
---

Research notes and Lean proofs on the Square Diffie-Hellman problem: recovering [a^2]G from P = [a]G in a prime-order cyclic group. The repo claims an asymmetric factor-base construction with expected work q^(2/(m+2)+o(1)) for fixed arity m >= 3 (q^(2/5) at m = 3) versus the symmetric 1/2 exponent, conditional on a charged weighted contraction cost of q^o(1). The author tweeted that this may put secp256k1 near 2^102.4 bits of security. It is unverified, speculative work with several parts still lacking cost proofs.

## Key Features

- Asymmetric construction: two large factor bases form a bipartite graph, and short cycles cancel columns, leaving sparse recovery.
- Lean checks the conditional work bound for the stated trial model, including integer hash thresholds.
- Lean also covers the affine seed and readout bridge, graph batch theorem, residual equations and Gram range.
- Open gaps: indexed graph construction cost, randomized scalar recurrence recovery, full charged trial, and a finite-size runtime estimate for secp256k1.

## Links

- [GitHub](https://github.com/tuxxy/sqdh-list-research)
- [Original Tweet](https://x.com/__tux/status/2128497348288315824)
