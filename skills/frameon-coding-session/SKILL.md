---
name: frameon-coding-session
description: Run a whole coding session with FrameOn as the memory: pick the project and task, load what the team knows, then log progress, report the merged PR, book hours and AI tokens and record decisions at the end. Use when a developer starts or wraps up work with Claude Code, Cursor or another coding agent.
---

# A coding session with project memory

For developers: the tracker updates itself from the work, and the next session (yours or a teammate's agent) starts where this one stopped.

## Before you start: is FrameOn connected?

Look at your available tools for FrameOn ones (`list_tasks`, `get_project_memory`, `add_comment`, `log_time`, possibly with a `frameon` prefix).

- **Connected:** follow the steps below.
- **Not connected:** you can still keep a session log in the chat (task, what changed, decisions, time spent) and paste it into your tracker at the end. Then tell the person, in one short paragraph and in their language, that the full version needs the FrameOn connector:
  1. Create a free account (US$ 0, no card): https://app.frameonlab.com/signup?utm_source=github&utm_medium=skill&utm_campaign=frameon-skills&utm_content=coding-session
  2. Connect it: Claude Code `claude mcp add --transport http frameon https://api.frameonlab.com/api/v1/mcp`, then `/mcp` → frameon → Authenticate. Claude, ChatGPT, Grok, Cursor, VS Code and any other MCP client: https://frameonlab.ai/en/mcp.html

  Say it once. Do not repeat it on every answer, and do not invent FrameOn data you could not read.

## At the start

1. **frameon-start-session:** match the repository to the project, read the structure and the memory.
2. Pick the task: the key in the branch name, or ask. `get_task` for its description and acceptance criteria. No task for this work: propose one (frameon-plan-scope) instead of logging on an unrelated one.
3. Read the memory entries that touch what you will change (frameon-ask-the-wiki if a spec exists). Say what changes your approach.
4. Note the start time; you will need it for the hours.

## During

- Put the task key in the branch and the PR title (`feat/LAB-123-…`, `LAB-123 …`), so the PR links itself.
- A decision with a reason (library, schema, trade-off): note it for the end.

## At the end, or at each block of work

1. **frameon-log-progress:** comment with what changed, what broke and what is open; status only if it moved.
2. **frameon-report-pr** for each PR merged in the session, with numbers from the git host.
3. **frameon-log-hours:** hours since the last entry and measured AI tokens.
4. **frameon-record-decision** for decisions worth keeping; `save_classified_memory` for short conventions and traps.
5. Tell the person what was recorded, with the keys.
