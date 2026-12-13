---
title: "setup-eatmydata"
type: tool
date_added: 2026-12-02
source: "https://github.com/lockyer-labs/setup-eatmydata"
tags: [github-actions, ci, performance, sqlite, postgres, github]
via: "Twitter bookmark from @DanielLockyer"
---

setup-eatmydata is a GitHub Action that installs libeatmydata and enables it for the rest of a job, turning fsync(), fdatasync() and sync() into no-ops. Since CI runners are discarded after each job, durability buys nothing, and write-heavy tests (SQLite, MySQL, Postgres) run noticeably faster.

## Key Features

- One-line usage: `uses: lockyer-labs/setup-eatmydata@v0.1.0`
- `scope` input: `env` (LD_PRELOAD via GITHUB_ENV; sudo strips it), `system` (writes /etc/ld.so.preload so sudo, apt-get and services are covered), or `none` (install only)
- Reported benchmarks on ubuntu-24.04: SQLite 1000 inserts ~7.6x faster, MySQL ~3.2x, Postgres migrations ~2x, pgbench ~1.4x
- Limitations: Debian/Ubuntu Linux runners only; containers started with `docker run` and already-running services do not pick it up
- On self-hosted runners `system` scope persists, so remove the preload line afterwards

## Links

- [GitHub](https://github.com/lockyer-labs/setup-eatmydata)
- [Original Tweet](https://x.com/DanielLockyer/status/2128085519448117722)
