# Vaiz plugin

Claude Code plugin package for [Vaiz](https://vaiz.com).

- `.mcp.json` points at the hosted Vaiz MCP server (`https://api.vaiz.com/mcp`, HTTP transport). Authentication is handled by OAuth in Claude Code (`/mcp`); no tokens are stored here.
- `skills/` holds one skill per area of the Vaiz MCP tool set:
  - `vaiz-memories` — Space Memory: task context, Devlogs, durable records, lifecycle-aware search
  - `vaiz-tasks` — showing and querying tasks, creating (also from templates), editing, boards, blockers, archiving
  - `vaiz-projects-milestones` — space setup, projects, boards, project history, milestones
  - `vaiz-documents` — documents, fragment edits, and comments
  - `vaiz-files` — uploading, attaching, and reading files
  - `vaiz-workspace` — getting started, spaces, members, invitations, notifications, time tracking
  - `vaiz-code-links` — GitHub and GitLab: linking branches, PRs/MRs, and commits, querying code changes
  - `vaiz-automations` — board automations
  - `vaiz-agents` — Vaiz AI agents and their runs
  - `vaiz-analytics` — counts, breakdowns, history, cycle time, tracked hours
  - `vaiz-safe-changes` — archiving instead of deleting, confirming destructive changes
  - `vaiz-help` — built-in help articles and MCP resources
- `assets/vaiz-logo.png` is the plugin logo.

Install it in Claude Code with:

```shell
/plugin install vaiz --marketplace vaizcom/vaiz-claude-plugin
```

Privacy: https://vaiz.com/legal/privacy-policy

See the [repository README](../../README.md) for installation and the manual fallback.
