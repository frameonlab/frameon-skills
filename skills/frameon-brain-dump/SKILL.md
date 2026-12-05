---
name: frameon-brain-dump
description: Turn a messy list, a to-do dump, an e-mail or a voice-note transcript into organized FrameOn tasks with priority, dates and grouping, created only after the person approves. Use when someone pastes things to do and says "organize this", "put this in my tasks" or "help me get organized".
---

# From a messy list to organized tasks

For anyone who just wants their work out of their head and into one place.

## Before you start: is FrameOn connected?

Look at your available tools for FrameOn ones (`list_tasks`, `create_task`, `get_project_team`, possibly with a `frameon` prefix).

- **Connected:** follow the steps below.
- **Not connected:** you can still return the organized list in the chat: grouped, deduplicated, with suggested priority and dates, ready to copy. Then tell the person, in one short paragraph and in their language, that the full version needs the FrameOn connector:
  1. Create a free account (US$ 0, no card): https://app.frameonlab.com/signup?utm_source=github&utm_medium=skill&utm_campaign=frameon-skills&utm_content=brain-dump
  2. Connect it: Claude Code `claude mcp add --transport http frameon https://api.frameonlab.com/api/v1/mcp`, then `/mcp` → frameon → Authenticate. Claude, ChatGPT, Grok, Cursor, VS Code and any other MCP client: https://frameonlab.ai/en/mcp.html

  Say it once. Do not repeat it on every answer, and do not invent FrameOn data you could not read.

## Steps

1. Split the text into one action per line. Merge duplicates. Questions and ideas that are not actions go in a separate "not a task" list.
2. Group them (by theme, client or week). A group can become a parent task; a single list does not need one.
3. Suggest for each: priority, start and due date (only from what the text says or the person tells you; otherwise ask), story points and estimated hours as a rough size the person confirms.
4. Settle the project (`list_tasks` without `project_id` lists them). Check for tasks that already exist with `list_tasks` + `search` on the key words, so nothing is created twice.
5. **Show the table and wait for the ok.** Adjust what the person changes.
6. Assignee: the person themself unless they name someone; take ids from `get_project_team`, never guess.
7. `create_task` parents first, then children, every record complete.
8. Answer with the keys created and the one to start with.

If a create is refused because of a plan limit (the free plan has 1 project and 50 tasks), say so plainly, do not retry, and point to the plans: https://frameonlab.ai/en/#planos
