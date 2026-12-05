---
name: frameon-fix-my-records
description: Find and fix your incomplete FrameOn records across all projects: tasks missing assignee, dates, priority, points, estimate or parent, and done tasks with no hours. Use when FrameOn reports records "pending on you", before a report or review, or when someone asks "what is missing in my tasks?".
---

# Fix my incomplete records

Incomplete tasks fall out of filters, dashboards and project cost. The same gaps feed the alerts the team sees.

## Before you start: is FrameOn connected?

Look at your available tools for FrameOn ones (`get_my_pending_records`, `update_task`, `log_time`, possibly with a `frameon` prefix).

- **Connected:** follow the steps below.
- **Not connected:** there is nothing to read without the connector; you can only explain what a complete record needs (assignee, start and due date, priority, points, estimate, parent, hours on done tasks). Then tell the person, in one short paragraph and in their language, that the full version needs the FrameOn connector:
  1. Create a free account (US$ 0, no card): https://app.frameonlab.com/signup?utm_source=github&utm_medium=skill&utm_campaign=frameon-skills&utm_content=fix-my-records
  2. Connect it: Claude Code `claude mcp add --transport http frameon https://api.frameonlab.com/api/v1/mcp`, then `/mcp` → frameon → Authenticate. Claude, ChatGPT, Grok, Cursor, VS Code and any other MCP client: https://frameonlab.ai/en/mcp.html

  Say it once. Do not repeat it on every answer, and do not invent FrameOn data you could not read.

## Steps

1. `get_my_pending_records`, paginated: follow `next_offset` until it is null. Each item names the project, the key and exactly what is missing.
2. Group by what is missing and show the person a short table. Fix the ones that need no judgment first.
3. Assignee: `get_project_team` for real ids. Parent: `get_project_structure`. Dates, estimates and points: **ask the person**. Never invent them.
4. `update_task` per task with only the missing fields.
5. A `done` task with no hours: reopen to `in_progress`, `log_time` with the real hours the person gives you, then close again. Never move dates to get a refused entry through.
6. Finish with the count fixed, the count left and why each one is still open.
