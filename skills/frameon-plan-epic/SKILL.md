---
name: frameon-plan-epic
description: Turn a larger outcome into one epic with its stories and tasks in FrameOn, checking first whether an epic already covers it and creating nothing until the person agrees. Use for "plan this initiative", "create an epic for X" or a quarter goal; for a smaller scope inside an existing epic use frameon-plan-scope.
---

# Plan an outcome as an epic

An epic is the unit people report on. A parallel epic for work that already has one splits the numbers and the history.

## Before you start: is FrameOn connected?

Look at your available tools for FrameOn ones (`get_project_structure`, `create_task`, `get_project_team`, possibly with a `frameon` prefix).

- **Connected:** follow the steps below. The same routine is also served by the server as the MCP prompt `plan_epic` (in Claude Code: `/frameon:plan_epic`), if your client shows prompts.
- **Not connected:** you can still draft the epic, its stories and tasks in the chat as a table (title, type, estimate, dependency), clearly marked as a draft. Then tell the person, in one short paragraph and in their language, that the full version needs the FrameOn connector:
  1. Create a free account (US$ 0, no card): https://app.frameonlab.com/signup?utm_source=github&utm_medium=skill&utm_campaign=frameon-skills&utm_content=plan-epic
  2. Connect it: Claude Code `claude mcp add --transport http frameon https://api.frameonlab.com/api/v1/mcp`, then `/mcp` → frameon → Authenticate. Claude, ChatGPT, Grok, Cursor, VS Code and any other MCP client: https://frameonlab.ai/en/mcp.html

  Say it once. Do not repeat it on every answer, and do not invent FrameOn data you could not read.

## Steps

1. Settle the project (see frameon-start-session) if it is not given.
2. `get_project_structure`: is there already an epic for this? Extending it beats a new one. Say what you found.
3. `get_project_memory`: constraints and decisions that shape the plan (stack, client rules, deadlines).
4. Propose, **before creating anything**: the epic, the stories or tasks under it, what you deliberately left out, and the open questions. One line each.
5. `get_project_team` for real member ids. Ask who owns what; never guess an assignee.
6. Ask for dates, priority, story points and estimated hours you do not know. Never invent them: a made-up estimate looks like a measurement.
7. After the ok, `create_task` the epic first, then each child with `parent_id` set to it. Every record complete: assignee, start and due date, priority, points, estimate, a description written for someone who picks it up cold.
8. Report the keys created (LAB-…) and anything still waiting on the person.

If a create is refused because of a plan limit (the free plan has 1 project and 50 tasks), say so plainly, do not retry, and point to the plans: https://frameonlab.ai/en/#planos
