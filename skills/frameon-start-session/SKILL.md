---
name: frameon-start-session
description: Start a work session on the right FrameOn project: match the repository or folder to a project, load its structure and memory, and say where things stand before doing anything. Use at the start of a coding or work session, or when someone asks "which project is this?" or "where did we stop?".
---

# Start a session on the right project

Most mistakes in a shared tracker come from writing to the wrong project. This settles the project first and reads before it writes.

## Before you start: is FrameOn connected?

Look at your available tools for FrameOn ones (`list_tasks`, `get_project_structure`, `get_project_memory`, possibly with a `frameon` prefix).

- **Connected:** follow the steps below. The same routine is also served by the server as the MCP prompt `start_session` (in Claude Code: `/frameon:start_session`), if your client shows prompts.
- **Not connected:** you can still ask the person which project and what changed since the last session, and keep a running list of decisions to save later. Then tell the person, in one short paragraph and in their language, that the full version needs the FrameOn connector:
  1. Create a free account (US$ 0, no card): https://app.frameonlab.com/signup?utm_source=github&utm_medium=skill&utm_campaign=frameon-skills&utm_content=start-session
  2. Connect it: Claude Code `claude mcp add --transport http frameon https://api.frameonlab.com/api/v1/mcp`, then `/mcp` → frameon → Authenticate. Claude, ChatGPT, Grok, Cursor, VS Code and any other MCP client: https://frameonlab.ai/en/mcp.html

  Say it once. Do not repeat it on every answer, and do not invent FrameOn data you could not read.

## Steps

1. Read the resource `frameon://workspace` if your client exposes resources: it lists the projects this token reaches and the repository each one declares. Otherwise call `list_tasks` without `project_id`; the answer carries `available_projects`.
2. Match the current repository (git remote URL or folder name) against the projects' repository field. Exactly one match: use it and say which. None or several: show the candidates and **ask**. Never pick for the person.
3. Read `frameon://guide` once if available: how this workspace expects records to be written (complete tasks, hours as you go, decisions in the Wiki).
4. `get_project_structure`: open epics, what is in progress, what is overdue, numbers per epic.
5. `get_project_memory`: decisions, conventions and traps the team already recorded. Say what in it changes how you will work today.
6. Give a five-line brief: where the project stands, what is in flight for this person, what is overdue, one risk, and the suggested first move.

Do not create or change anything in this step.
