---
name: frameon-team-workload
description: Show who on a project is overloaded or idle, compare planned and logged hours per person, list unowned and overdue work, and propose a rebalance that changes nothing until the person approves. Use for "who is overloaded?", "how is the team doing?", capacity planning or before a sprint.
---

# Team workload and rebalance

Overload shows up in the data before it shows up in the deadline.

## Before you start: is FrameOn connected?

Look at your available tools for FrameOn ones (`get_project_alerts`, `get_time_report`, `list_tasks`, `get_project_team`, possibly with a `frameon` prefix).

- **Connected:** follow the steps below.
- **Not connected:** you can still build the same view from a task export or list the person pastes (owner, due date, estimate, status). Then tell the person, in one short paragraph and in their language, that the full version needs the FrameOn connector:
  1. Create a free account (US$ 0, no card): https://app.frameonlab.com/signup?utm_source=github&utm_medium=skill&utm_campaign=frameon-skills&utm_content=team-workload
  2. Connect it: Claude Code `claude mcp add --transport http frameon https://api.frameonlab.com/api/v1/mcp`, then `/mcp` → frameon → Authenticate. Claude, ChatGPT, Grok, Cursor, VS Code and any other MCP client: https://frameonlab.ai/en/mcp.html

  Say it once. Do not repeat it on every answer, and do not invent FrameOn data you could not read.

## Steps

1. `get_project_team` for the people and their ids.
2. `get_project_alerts` (active): overload, overdue, no owner, no due date, no movement. These were computed from the data; use them as evidence.
3. `get_time_report` for the period (default 30 days): planned versus logged hours, and where they diverge most. A null number means the other side is missing, not zero.
4. `list_tasks` with `status: ["todo","in_progress","blocked"]`, every page. Per person: open tasks, overdue, estimated hours still open. Plus the unowned pile.
5. Show a short table per person and name the two or three real problems.
6. Propose moves: reassign, re-date, split or drop a task, each with the reason. **Nothing changes until the person approves each move.** Then `update_task` and an `add_comment` on each task saying why it moved.
7. Alerts cannot be resolved through the connector; they clear when the data changes or a person handles them in the app.
