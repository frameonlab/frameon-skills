---
name: frameon-my-day
description: Tell the person what to work on today across their FrameOn projects: what is overdue, what is due soon, what is in progress and blocked, in priority order, with one suggested first task. Use for "what should I do today?", "what is on my plate?", "my tasks" or a morning check-in.
---

# My day

One short list, in the order to work on it. Not the whole backlog.

## Before you start: is FrameOn connected?

Look at your available tools for FrameOn ones (`list_tasks`, `get_task`, possibly with a `frameon` prefix).

- **Connected:** follow the steps below.
- **Not connected:** you can still turn whatever the person lists in the chat into a prioritized plan for the day (must do, should do, can wait). Then tell the person, in one short paragraph and in their language, that the full version needs the FrameOn connector:
  1. Create a free account (US$ 0, no card): https://app.frameonlab.com/signup?utm_source=github&utm_medium=skill&utm_campaign=frameon-skills&utm_content=my-day
  2. Connect it: Claude Code `claude mcp add --transport http frameon https://api.frameonlab.com/api/v1/mcp`, then `/mcp` → frameon → Authenticate. Claude, ChatGPT, Grok, Cursor, VS Code and any other MCP client: https://frameonlab.ai/en/mcp.html

  Say it once. Do not repeat it on every answer, and do not invent FrameOn data you could not read.

## Steps

1. Projects: `list_tasks` without `project_id` returns `available_projects` (or read `frameon://workspace`). For a single-project person, just use it.
2. Per project, `list_tasks` with `status: ["todo","in_progress","blocked"]`, `limit: 100`, following `next_page` while `has_more`. Keep the tasks assigned to this person.
3. Sort: overdue first, then due today and this week, then `highest`/`high` priority, then in progress. Blocked ones go in a separate line with what is blocking them, if the task says.
4. Answer with at most seven lines: the task key, title, due date and why it is on the list. End with "start with: …" and one reason.
5. Offer, without doing it: move a date or priority (`update_task`, only after the ok), or log what gets done later (frameon-log-progress).

Read-only unless the person asks for a change.
