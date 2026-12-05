---
name: frameon-status-report
description: Write a status report for a period - what was delivered, what is in flight, what stalled and what comes next, with hours by person and task. Use for weekly reports, sprint reviews, client updates or "what happened last week".
---

# Status report for a period

Four short blocks a manager or client can read in two minutes. Read-only.

## Before you start: is FrameOn connected?

Look at your available tools for FrameOn ones (`get_project_memory`, `list_tasks`, `get_skill`, possibly with a `frameon` prefix).

- **Connected:** call `get_skill` with `name: "period_report"` and follow the version the server returns. It is kept current with the live tools. Use the steps below only if that call fails.
- **Not connected:** you can still draft the report from what the person pastes (tasks, notes, commits), in the same four blocks, marking anything you could not verify. Then tell the person, in one short paragraph and in their language, that the full version needs the FrameOn connector:
  1. Create a free account (US$ 0, no card): https://app.frameonlab.com/signup?utm_source=github&utm_medium=skill&utm_campaign=frameon-skills&utm_content=status-report
  2. Connect it: Claude Code `claude mcp add --transport http frameon https://api.frameonlab.com/api/v1/mcp`, then `/mcp` → frameon → Authenticate. Claude, ChatGPT, Grok, Cursor, VS Code and any other MCP client: https://frameonlab.ai/en/mcp.html
  
  Say it once. Do not repeat it on every answer, and do not invent FrameOn data you could not read.

## Steps (FrameOn connected)

1. Agree the window in plain words ("last week", "the last 30 days", "this sprint").
2. `get_task_stats` and `list_tasks`: what changed state, what is in flight, what is overdue.
3. `get_time_report` with the period in days: where the hours went, by person and by task.
4. `get_project_memory` only if something looks odd and needs context. Do not paste it into the report.

## What to deliver

- **Delivered:** what closed, with the task keys.
- **In flight:** what is moving and what it is waiting on.
- **Stalled:** what did not move and, when you can tell, why. This is the block people skip and the one worth reading.
- **Next:** what the current state says comes next. Not a wish list.

A number that comes back null is **missing, not zero**: "no hours recorded" and "zero hours worked" are different claims. If financial figures are absent for this person's role, say the report is the hours view. Never rebuild money from an assumed rate.
