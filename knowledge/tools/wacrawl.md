---
title: "wacrawl"
type: tool
date_added: 2026-12-05
source: "https://github.com/openclaw/wacrawl"
tags: [whatsapp, cli, agents, local-first, sqlite]
via: "Twitter bookmark from @steipete"
---

wacrawl is a Go CLI from the openclaw org that snapshots the macOS WhatsApp Desktop databases read-only and imports chats, contacts, messages, and media metadata into a local SQLite archive. It offers fast local search, structured exports, a private localhost web viewer, and encrypted Git backups, without connecting to WhatsApp's network protocol.

## Key Features

- Snapshots `ChatStorage.sqlite` and `ContactsV2.sqlite`, merging by stable source identity and preserving edits and deletions as revisions or tombstones
- `wacrawl doctor`, `sync`, `status`, `search`, and `web` commands; optional `--copy-media`
- Encrypted Git backups; release builds for macOS, Linux, and Windows can work from an existing archive
- Installable via Homebrew (`openclaw/tap/wacrawl`) or `go install`

## Links

- [GitHub](https://github.com/openclaw/wacrawl)
- [Original Tweet](https://x.com/steipete/status/2129329840520339954)
