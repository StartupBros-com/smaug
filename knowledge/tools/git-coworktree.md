---
title: "git-coworktree"
type: tool
date_added: 2026-11-30
source: "https://github.com/dwisiswant0/git-coworktree"
tags: [git, worktree, copy-on-write, coding-agents, disk-space, go, github]
via: "Twitter bookmark from @dwisiswant0"
---

git-coworktree is a Go drop-in for `git worktree` that makes `add` create copy-on-write checkouts on APFS, btrfs and XFS, so the new worktree shares data blocks with an existing one. This matters with coding agents that spawn many worktrees of large repos. The author reports the linux repo going from 1.65 GB to 39 MB per worktree, rust 459 MB to 31 MB, and next.js 298 MB to 21 MB.

## Key Features

- Installed as `git-coworktree` on PATH, so it runs as `git coworktree`; every subcommand other than `add` is plain `git worktree`
- Needs git 2.36+ and macOS APFS or a Linux filesystem with reflink support; elsewhere it falls back to plain `git worktree add`
- `.worktreeinclude` file (gitignore syntax) lists ignored files such as `.env` or `node_modules/` to clone into new worktrees before post-checkout hooks run
- Optional hook setup so worktrees created by coding agents also go through it
- Install with `go install go.dw1.io/git-coworktree@latest` or prebuilt release binaries

## Links

- [GitHub](https://github.com/dwisiswant0/git-coworktree)
- [Original Tweet](https://x.com/dwisiswant0/status/2127200586739376304)
