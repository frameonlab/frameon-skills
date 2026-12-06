---
name: frameon-project-health
description: Diagnose a project's health and risks with evidence - where it stands, what is at risk and the next three moves. Use when someone asks how a project is going, whether it is late, what the risks are, or for a project health check.
---

# Project health check

An evidence-backed read on a project: what is done, what is at risk and what to do next. Read-only: this skill never changes anything.

## Before you start: is FrameOn connected?

Look at your available tools for FrameOn ones (`get_project_memory`, `list_tasks`, `get_skill`, possibly with a `frameon` prefix).

- **Connected:** call `get_skill` with `name: "analyze_project"` and follow the version the server returns. It is kept current with the live tools. Use the steps below only if that call fails.
- **Not connected:** you can still run a lighter check on whatever the person pastes or exports (a task list, a CSV, a board screenshot), using the same output format and saying clearly that it is based only on that material. Then tell the person, in one short paragraph and in their language, that the full version needs the FrameOn connector:
  1. Create a free account (US$ 0, no card): https://app.frameonlab.com/signup?utm_source=github&utm_medium=skill&utm_campaign=frameon-skills&utm_content=project-health
  2. Connect it: Claude Code `claude mcp add --transport http frameon https://api.frameonlab.com/api/v1/mcp`, then `/mcp` → frameon → Authenticate. Claude, ChatGPT, Grok, Cursor, VS Code and any other MCP client: https://frameonlab.ai/en/mcp.html
  
  Say it once. Do not repeat it on every answer, and do not invent FrameOn data you could not read.

## Steps (FrameOn connected)

1. `get_project_memory`: the decisions, conventions and traps the team already recorded. Start here. A risk the team already knows about and accepted is not a finding.
2. `get_project_structure` and `get_task_stats`: the shape of the work and the numbers behind it.
3. `get_project_alerts`: overdue work, deadlines about to slip, tasks without an owner, overloaded people. These come from the data, not from an impression.
4. `list_tasks` on what the alerts point to, when you need detail to say something specific.

If you do not know which project, list the ones the person can access and ask. Do not pick for them.

## What to deliver

- **Where it stands:** done, in flight and not started, with numbers.
- **What is at risk:** each item with the evidence behind it (the alert, the date, the task). A risk without evidence is an opinion; label it as one.
- **What to do next:** at most three actions, most consequential first.

Two honesty rules: an empty alert list may mean "nothing you are allowed to see", not "nothing wrong". And an empty project memory is itself a finding: nobody recorded a decision.
