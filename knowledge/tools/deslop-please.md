---
title: "deslop-please"
type: tool
date_added: 2026-11-23
source: "https://github.com/deterministic-machines/deslop-please"
tags: [linter, code-quality, rust, agents, software-design]
via: "Twitter bookmark from @MOVNTDQ"
---

An opinionated Rust linter that flags sloppy code structure, following the "deep modules, narrow interfaces" ideas from John Ousterhout's *A Philosophy of Software Design*. It supports Rust, TypeScript/JavaScript, Go and Python through tree-sitter grammars. The author built it after watching a talk on how the Grok bot team ships quickly, and reports that it found 23 structure issues in their bbtree project and cut tokens per task because related context ended up closer together.

## Key Features

- Install with `cargo install deslop-please`; run `deslop-please` (optionally `--lang ts|rust|go|python`)
- Rules include `module-cycle`, `tangle`, `field-leak` and `shallow-module`, each with before/after diagrams in the README
- Allow-list workflow (`--update-allow` / `--allow`) to mute existing findings
- Ships an AGENTS.md snippet telling agents to fix findings from first principles rather than by mechanical moves, and to draw before/after structure diagrams

## Links

- [GitHub](https://github.com/deterministic-machines/deslop-please)
- [Original Tweet](https://x.com/MOVNTDQ/status/2124947434078155043)
