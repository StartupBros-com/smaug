---
title: "mcpfs"
type: tool
date_added: 2026-12-04
source: "https://github.com/openai/mcpfs"
tags: [mcp, agents, filesystem, rust, fuse]
via: "Twitter bookmark from @mathieu_brglt"
---

OpenAI's mcpfs exposes one or more MCP servers as a read-only filesystem, mountable locally via Linux FUSE or served to a Linux guest over vhost-user virtio-fs. Agents discover capabilities with `ls`, read resources and skills with `cat`, and run each mounted tool as a shell command with named options or JSON input, so tool definitions no longer need to be loaded into context upfront. Written in Rust; the README calls it a developer demo, not production ready, and says to mount only trusted servers.

## Key Features

- Tools appear as executable scripts under `tools/`, resources as files, skills as directories with `SKILL.md`
- Mounts Streamable HTTP servers or local stdio servers, with optional bearer token via `MCPFS_BEARER_TOKEN`
- Multi-server mounts merge `tools/`, `resources/`, `skills/` and prefix names on collision (e.g. `docs:search`)
- Three binaries: `mcpfs-fusefs` (local mounts), `mcpfs-virtiofs` (VM backend), `mcpfs` (guest helper)
- No changes to the underlying MCP protocol; composes with Unix pipes

## Links

- [GitHub](https://github.com/openai/mcpfs)
- [Original Tweet](https://x.com/mathieu_brglt/status/2128986533965525300)
