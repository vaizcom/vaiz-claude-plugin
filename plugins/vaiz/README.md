# Vaiz

Plan and track your team's work in Vaiz from a conversation with Claude: tasks, boards, projects, milestones, documents, files, and Space Memory.

## Use it

Connect your Vaiz account when Claude asks, then describe what you need. Ask Claude to show your open tasks, create or update a task, set up a project with its boards, write or edit a document, or record a decision in Space Memory. Claude can also link GitHub and GitLab branches, pull or merge requests, and commits to tasks, build board automations, work with Vaiz AI agents, and answer reporting questions such as who completed what and how many hours were tracked.

## What the Vaiz tools can change

The plugin connects Claude to the Vaiz connector, whose tools act with your own Vaiz permissions:

- Send and publish: post comments that notify mentioned people, and invite new members by email.
- Delete: permanently delete boards, documents, comments, time entries, and automations. Deleted items cannot be restored. Tasks, projects, milestones, documents, boards, and memories can also be archived and restored instead.
- Change access: change a member's role in a space and deactivate or reactivate members, which needs Manager or Owner rights.
- Start AI agents: assigning or mentioning a Vaiz AI agent starts an agent run that can edit tasks and spends AI credits.

The skills tell Claude to prefer archiving over deleting and to check with you before these changes.

## Skills

- vaiz-tasks: showing, querying, creating, and editing tasks, also from templates
- vaiz-projects-milestones: space setup, projects, boards, and milestones
- vaiz-documents: documents, fragment edits, and comments
- vaiz-files: uploading, attaching, and reading files
- vaiz-memories: Space Memory, task context, and Devlogs
- vaiz-code-links: GitHub and GitLab links and code changes
- vaiz-automations: board automations
- vaiz-agents: Vaiz AI agents and their runs
- vaiz-analytics: counts, breakdowns, cycle time, and tracked hours
- vaiz-workspace: spaces, members, notifications, and time tracking
- vaiz-safe-changes: archiving instead of deleting and confirming risky changes
- vaiz-help: built-in Vaiz help articles

## Data

The plugin sends what you ask Claude to read or change to your Vaiz account through the Vaiz connector at api.vaiz.com, and Claude sees only what your Vaiz account can see. Work created this way is stored in your Vaiz workspace like any other. The plugin stores nothing itself. Privacy policy: vaiz.com/legal/privacy-policy
