# Vaiz plugin

Claude Code plugin package for [Vaiz](https://vaiz.com).

- `.mcp.json` points at the hosted Vaiz MCP server (`https://api.vaiz.com/mcp`, HTTP transport). Authentication is handled by OAuth in Claude Code (`/mcp`); no tokens are stored here.
- `skills/` holds one skill per area of the Vaiz MCP tool set:
  - `vaiz-memories` — Space Memory: task context, Devlogs, durable records, lifecycle-aware search
  - `vaiz-tasks` — tasks and boards
  - `vaiz-projects-milestones` — projects, boards, project history, milestones
  - `vaiz-documents` — documents and comments
  - `vaiz-files` — uploading, attaching, and reading files
  - `vaiz-workspace` — session, spaces, members, notifications, time tracking
  - `vaiz-github-links` — linking GitHub branches, PRs, and commits
  - `vaiz-help` — built-in help articles and MCP resources
- `assets/vaiz-logo.png` is the plugin logo.

See the [repository README](../../README.md) for installation and the manual fallback.
