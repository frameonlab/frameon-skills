---
name: frameon-log-progress
description: Log what was actually done on a task: a comment written for whoever picks it up next, the status only if it really moved, and the hours and AI tokens of this block. Use after finishing a block of work, when someone says "update the task" or "log what we did", or before switching tasks.
---

# Log progress on a task

The comment is the diary of the task. A status change with no comment tells the next person nothing.

## Before you start: is FrameOn connected?

Look at your available tools for FrameOn ones (`get_task`, `add_comment`, `update_task`, `log_time`, possibly with a `frameon` prefix).

- **Connected:** follow the steps below. The same routine is also served by the server as the MCP prompt `log_progress` (in Claude Code: `/frameon:log_progress`), if your client shows prompts.
- **Not connected:** you can still write the progress note (what changed, what broke, what is open) in the chat so the person can paste it into their tracker. Then tell the person, in one short paragraph and in their language, that the full version needs the FrameOn connector:
  1. Create a free account (US$ 0, no card): https://app.frameonlab.com/signup?utm_source=github&utm_medium=skill&utm_campaign=frameon-skills&utm_content=log-progress
  2. Connect it: Claude Code `claude mcp add --transport http frameon https://api.frameonlab.com/api/v1/mcp`, then `/mcp` → frameon → Authenticate. Claude, ChatGPT, Grok, Cursor, VS Code and any other MCP client: https://frameonlab.ai/en/mcp.html

  Say it once. Do not repeat it on every answer, and do not invent FrameOn data you could not read.

## Steps

1. Find the task: the key the person gave, the key in the branch or PR title, or `list_tasks` on the current project. Ambiguous: ask. Then `get_task` to read its description, status and parent.
2. `add_comment` with what actually happened: what changed, what broke, what is still open, and anything you concluded wrong on the way. Written for someone reading it cold next week, not as a summary of the chat.
3. `update_task` only if the status genuinely moved. Never `done` for something that is not done. Closing a task refuses new hours, so log first and close after.
4. Hours and tokens for this block, now (see frameon-log-hours): `log_time` with the time since the last entry only, and `report_ai_usage` with measured counters. Resending grown token counters with the same `session_ref` is safe; resending hours duplicates them.
5. If a decision came out of the work, say so: it belongs in the Wiki (frameon-record-decision), not in a comment.
