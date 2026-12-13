---
title: "quantum-safe"
type: tool
date_added: 2026-12-05
source: "https://github.com/DrCintas/quantum-safe"
tags: [agent-skills, claude-code, security, cryptography, post-quantum]
via: "Twitter bookmark from @dr_cintas"
---

quantum-safe is an open-source (MIT) agent skill that migrates a codebase to post-quantum cryptography without breaking it. Pointed at an existing app by Claude Code or any Agent Skills-compatible agent, it inventories weak crypto, prioritizes by how long data must stay secret, migrates, verifies with tests, and writes a report. It is a migration assistant, not a certification or audit.

## Key Features

- Bundled stdlib-only scanner finds RSA, ECDH/X25519, ECDSA/EdDSA, legacy ciphers, and TLS/SSH settings that block PQ key exchange
- Prioritizes "harvest now, decrypt later" exposure first
- Migrates key exchange to hybrid ML-KEM (X25519MLKEM768) and signatures to ML-DSA / SLH-DSA behind a crypto-agile module
- Verifies with backward-compatibility tests and live TLS handshake checks; writes QUANTUM_SAFE.md and adds rules to CLAUDE.md/AGENTS.md
- Install: `/plugin marketplace add DrCintas/quantum-safe`

## Links

- [GitHub](https://github.com/DrCintas/quantum-safe)
- [Original Tweet](https://x.com/dr_cintas/status/2129362955443622151)
