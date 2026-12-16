# Changelog

## 1.2.3

- The plugin README now says in plain words what the Vaiz tools can change: send comments and invitations, permanently delete boards, documents, comments, time entries, and automations, change member roles and deactivate members, and start AI agents. It no longer promises that Claude always confirms first.

## 1.2.2

- Rewrote the plugin README for the Claude directory listing: what the plugin does, how to use it, and what data it sends, with no install or sign-in commands.

## 1.2.1

- The `vaiz-files` skill no longer names example image files, so the Claude directory review counts only the plugin icon.

## 1.2.0

Version aligned with the Vaiz ChatGPT/Codex and Cursor plugins.

- Skills follow the current Vaiz MCP tool names:
  - `get_tasks` → `show_tasks` (widget for the user) and `query_tasks` (rows for the agent);
  - `list_members` → `show_members` / `query_members`, `list_milestones` → `show_milestones` / `query_milestones`;
  - GitHub tools → code tools with GitLab support: `get_code_repositories`, `search_code_entities`, `link_code_entity`, `get_code_links`, `unlink_code_entity`, plus `query_code_changes`;
  - `create_devlog` takes `relatedCodeEntities` and `linkCodeEntitiesToRelatedTasks`.
- Renamed the `vaiz-github-links` skill to `vaiz-code-links`.
- New skills: `vaiz-automations`, `vaiz-agents`, `vaiz-safe-changes`, and `vaiz-analytics`.
- Covered new tools: `get_started`, `search_knowledge_base`, `setup_space`, project and board setup and configuration, archive and delete tools, multi-board tasks, followers, document fragment edits and moves, comment editing, member management, notifications, time entries, automations, AI agents, task templates, and `execute_analytics_query`.
- Skills tell Claude that Vaiz tools may be deferred and must be loaded through tool search, explain sign-in for Claude Code (`/mcp`) and for claude.ai and Cowork (Settings → Connectors), and forbid falling back to the browser or computer use.

## 1.0.0

- Initial Claude Code plugin marketplace: remote Vaiz MCP (https://api.vaiz.com/mcp) over HTTP with OAuth
- Skills: vaiz-memories, vaiz-tasks, vaiz-projects-milestones, vaiz-documents, vaiz-files, vaiz-workspace, vaiz-github-links, vaiz-help
