---
title: "marekkirejczyk/skills"
type: tool
date_added: 2026-11-25
source: "https://github.com/marekkirejczyk/skills"
tags: [agent-skills, claude-code, testing, refactoring, code-quality]
via: "Twitter bookmark from @zkMarek"
---

A collection of ten agent skills (SKILL.md format, works with Claude Code, Codex, Cursor) covering the whole life of a change: code quality, understanding code, and shipping a PR. The bookmarked tweet announces `/refactor-tests`, which rewrites a test suite to a written standard per test type, pushes each test down to the fastest level that can prove it, removes duplicates (proving each removal by breaking the code), and reports time per test category on the PR. The author reports a 10x faster suite after three runs on one project.

## Key Features

- Code quality: `/refactor-tests`, `/self-documented-code`, `/dont-repeat-yourself`, `/refactor-evals`
- Understanding: `/explain-with-video`, `/explain-with-slides`, `/eval-report`
- Workflow: `/finish-pr`, `/baby-sitting` (keeps a PR rebased, green and answered until merge)
- Installable as a Claude Code plugin or per-skill via `npx skills add`
- `/refactor-tests` assumes TypeScript, Vitest, pnpm and Playwright; big repos can take hours

## Links

- [GitHub](https://github.com/marekkirejczyk/skills)
- [Original Tweet](https://x.com/zkMarek/status/2125520741709795671)
