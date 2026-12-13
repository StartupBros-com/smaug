---
title: "Anneal (google/anneal)"
type: tool
date_added: 2026-12-09
source: "https://github.com/google/anneal"
tags: [rust, formal-verification, lean4, unsafe-rust, verification]
via: "Twitter bookmark from @GeoffreyHuntley"
---

Anneal is Google's formal verifier for Rust, built on Lean 4 (about 4.5k stars, alpha quality). It aims to extend Rust's "if it compiles, it works" promise beyond safe Rust to `unsafe` code and beyond memory safety to developer-defined correctness properties. You supply a program, a specification of intended behavior, and a proof; Anneal checks them against each other and emits a human-readable receipt listing what was proven, what is assumed, and what is not correct. Bookmarked via Geoffrey Huntley, who noted that a similar trusted Rust verification chain had existed on GitHub for months.

## Key Features

- `cargo anneal verify` as the analogue of `cargo check`, with guarantees that verified code is UB-free and meets its stated specifications
- Separates finding a proof from checking it: untrusted tactics do the work, Lean 4's small kernel checks every proof term, keeping the trusted computing base small and auditable
- Specifications currently live in Lean modules, with an untrusted Rust-syntax lowering tool; inline Rust spec syntax is on the roadmap
- Receipt plus TCB audit log as the human review surface, in place of reviewing every `unsafe` block
- Code outside the Rust Abstract Machine (FFI, inline asm) must be axiomatized

## Links

- [GitHub](https://github.com/google/anneal)
- [Original Tweet](https://x.com/GeoffreyHuntley/status/2130654960266141829)
