# Vaiz Claude Code Plugin

Official Claude Code plugin marketplace for [Vaiz](https://vaiz.com). It connects Claude Code to your Vaiz workspace — tasks, boards, documents, milestones, automations, AI agents, analytics, Space Memory, and GitHub/GitLab links — over a remote MCP server with OAuth.

There is no server code in this repository. The MCP server is hosted at `https://api.vaiz.com/mcp` and authenticates through OAuth inside Claude Code. No API token belongs in this repository, and none is required to use the plugin.

Looking for another client? See the [Cursor plugin](https://github.com/vaizcom/vaiz-cursor-plugin) or the [ChatGPT and Codex plugin](https://github.com/vaizcom/vaiz-codex-plugin).

## Installation

Inside Claude Code:

```shell
/plugin marketplace add vaizcom/vaiz-claude-plugin
/plugin install vaiz@vaiz
```

Or from the terminal:

```bash
claude plugin marketplace add vaizcom/vaiz-claude-plugin
claude plugin install vaiz@vaiz
```

Then run `/mcp`, select **Vaiz**, and complete the OAuth sign-in with your Vaiz account. After that the Vaiz MCP tools and the bundled skills are available to Claude.

To update later: `/plugin marketplace update vaiz` followed by `/plugin update vaiz@vaiz`.

## What is included

| Path | Purpose |
| --- | --- |
| `plugins/vaiz/.mcp.json` | Remote MCP server definition (`type: http`) pointing at `https://api.vaiz.com/mcp` |
| `plugins/vaiz/skills/vaiz-memories` | Space Memory: task context, Devlogs, durable records, lifecycle, search |
| `plugins/vaiz/skills/vaiz-tasks` | Tasks: show/query lists, reading, creating (also from templates), editing, boards, blockers, archiving |
| `plugins/vaiz/skills/vaiz-projects-milestones` | Space setup, projects, boards, project history, milestones |
| `plugins/vaiz/skills/vaiz-documents` | Documents and comments: Markdown content, fragment edits, mentions, moving, history |
| `plugins/vaiz/skills/vaiz-files` | File upload (local or URL), attaching, and reading attachments |
| `plugins/vaiz/skills/vaiz-workspace` | Getting started, spaces, members, invitations, notifications, time tracking |
| `plugins/vaiz/skills/vaiz-code-links` | GitHub and GitLab: linking branches, PRs/MRs, and commits; querying code changes |
| `plugins/vaiz/skills/vaiz-automations` | Board automations: reading, creating, editing, deleting |
| `plugins/vaiz/skills/vaiz-agents` | Vaiz AI agents: what they do, starting them safely, their runs |
| `plugins/vaiz/skills/vaiz-analytics` | Analytics queries: breakdowns, history, lead/cycle time, tracked hours, plan vs actual |
| `plugins/vaiz/skills/vaiz-safe-changes` | Archive instead of delete, confirmations before destructive or bulk changes |
| `plugins/vaiz/skills/vaiz-help` | Built-in help articles and MCP resources |

Skills are namespaced by the plugin name, for example `/vaiz:vaiz-memories`. Claude also picks them up automatically when they are relevant.

## Manual fallback

If you prefer not to use the plugin, add the server directly:

```bash
claude mcp add --transport http Vaiz https://api.vaiz.com/mcp
```

Then run `/mcp` inside Claude Code and authenticate.

## Team setup

To make the marketplace available to everyone who trusts your repository, add it to `.claude/settings.json`:

```json
{
  "extraKnownMarketplaces": {
    "vaiz": {
      "source": { "source": "github", "repo": "vaizcom/vaiz-claude-plugin" }
    }
  },
  "enabledPlugins": {
    "vaiz@vaiz": true
  }
}
```

## Links

- Docs: https://vaiz.com/help/tutorials/how-to-connect-vaiz-to-mcp
- Privacy: https://vaiz.com/legal/privacy-policy
- Support: https://vaiz.com/support

## License

MIT — see [LICENSE](LICENSE).
