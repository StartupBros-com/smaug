---
title: "imsgcrawl"
type: tool
date_added: 2026-12-05
source: "https://github.com/openclaw/imsgcrawl"
tags: [imessage, cli, agents, local-first, sqlite]
via: "Twitter bookmark from @steipete"
---

imsgcrawl is a Go CLI from the openclaw org that takes a temporary read-only SQLite snapshot of the Apple Messages database and syncs it into a local archive. It gives people, scripts, and agents bounded commands for checking status, listing chats, reading and searching messages, and exporting phone contacts, so an agent can read iMessage without computer-use automation.

## Key Features

- Reads `~/Library/Messages/chat.db` via a read-only snapshot and keeps everything on the local machine (archive at `~/.imsgcrawl/archive.db`)
- Commands for status, sync, chat listing, message reading, text search, and contact export, with `--json` output for agents
- Prebuilt signed and notarized macOS binaries plus Linux builds; needs Full Disk Access on macOS

## Links

- [GitHub](https://github.com/openclaw/imsgcrawl)
- [Original Tweet](https://x.com/steipete/status/2129329840520339954)
