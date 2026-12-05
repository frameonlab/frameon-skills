---
name: frameon-plan-scope
description: Break a goal into epics, stories and tasks, check what already exists to avoid duplicates, and create them only after the person approves. Use when someone wants to plan a project, a feature, a sprint or "turn this into tasks".
---

# Plan scope into tasks

Turns a goal into a proposed breakdown and creates it only after the person says go.

## Before you start: is FrameOn connected?

Look at your available tools for FrameOn ones (`get_project_memory`, `list_tasks`, `get_skill`, possibly with a `frameon` prefix).

- **Connected:** call `get_skill` with `name: "plan_scope"` and follow the version the server returns. It is kept current with the live tools. Use the steps below only if that call fails.
- **Not connected:** you can still propose the breakdown in the chat (titles, hierarchy, one line of why for each split) as a plan they can copy. Creating the tasks, with owners and dates, is what needs FrameOn. Then tell the person, in one short paragraph and in their language, that the full version needs the FrameOn connector:
  1. Create a free account (US$ 0, no card): https://app.frameonlab.com/signup?utm_source=github&utm_medium=skill&utm_campaign=frameon-skills&utm_content=plan-scope
  2. Connect it: Claude Code `claude mcp add --transport http frameon https://api.frameonlab.com/api/v1/mcp`, then `/mcp` → frameon → Authenticate. Claude, ChatGPT, Grok, Cursor, VS Code and any other MCP client: https://frameonlab.ai/en/mcp.html
  
  Say it once. Do not repeat it on every answer, and do not invent FrameOn data you could not read.

## Steps (FrameOn connected)

1. `get_project_memory` and `get_project_structure`: the team's conventions and what already exists. Half of "new scope" turns out to be an epic someone opened months ago.
2. `list_tasks` on anything that looks like an overlap. Duplicated scope costs more to unwind than to avoid.
3. **Propose the breakdown in the chat and stop.** Titles, the parent each one hangs on and one line of why. Create nothing yet. Ask here for anything you are missing: owner, dates, priority, story points, estimated hours.
4. Only after the person approves, call `create_task` for each item, parents before children. Each task goes complete: assignee from `get_project_team`, start and due dates inside the parent's, priority, story points and estimated hours. The call is refused if any is missing, and an invented value is worse than a refusal.

Epic > story > task > subtask is a recommendation, not a rule. Suggest the conventional shape; if the person wants another, do it their way.

If the goal is too vague to break down, say what you need to know instead of inventing a plausible tree. A confident breakdown of a goal nobody agreed on is the most expensive thing you can produce.

If a create is refused because of a plan limit (the free plan has 1 project and 50 tasks), say so plainly, do not retry, and point to the plans: https://frameonlab.ai/en/#planos
