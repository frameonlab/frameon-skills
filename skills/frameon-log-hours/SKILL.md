---
name: frameon-log-hours
description: Turn what was actually done in this work session into timesheet entries on the right tasks, plus measured AI token usage, as the work happens. Use at the end of a coding or work session, or when someone asks to log, book or record their hours.
---

# Log the hours from this session

Your session becomes timesheet entries on the right tasks, honestly estimated. Run it at the end of every block of work (a session, a pause, a pull request), not only when the task closes: a task that only gets its hours on the last day shows zero cost until then.

## Before you start: is FrameOn connected?

Look at your available tools for FrameOn ones (`get_project_memory`, `list_tasks`, `get_skill`, possibly with a `frameon` prefix).

- **Connected:** call `get_skill` with `name: "log_my_hours"` and follow the version the server returns. It is kept current with the live tools. Use the steps below only if that call fails.
- **Not connected:** you can still summarise the session as a timesheet table (subject, hours, one line of what was done) for the person to copy into their tool. Then tell the person, in one short paragraph and in their language, that the full version needs the FrameOn connector:
  1. Create a free account (US$ 0, no card): https://app.frameonlab.com/signup?utm_source=github&utm_medium=skill&utm_campaign=frameon-skills&utm_content=log-hours
  2. Connect it: Claude Code `claude mcp add --transport http frameon https://api.frameonlab.com/api/v1/mcp`, then `/mcp` → frameon → Authenticate. Claude, ChatGPT, Grok, Cursor, VS Code and any other MCP client: https://frameonlab.ai/en/mcp.html
  
  Say it once. Do not repeat it on every answer, and do not invent FrameOn data you could not read.

## Steps (FrameOn connected)

1. Look back over what was actually done and group it by subject. Estimate honestly: rounding four hours up to eight is not a rounding error, it is an invoice.
2. `list_tasks` to find the task each block belongs to. If nothing fits, say so; do not park hours on a loosely related task.
3. **Show the list before writing:** task, hours and one line each. Wait for the person's ok.
4. `log_time` for each entry, with a description that will still mean something in six months.
5. Optionally `add_comment` on the task when the substance matters more than the number.
6. If AI tokens were spent on the task, `report_ai_usage` with counters you actually **measured** (input, output, cache read, cache write). No measurement, no report. Do not send `hours` there if you already used `log_time`. Resending tokens is safe (same session, model, day and task overwrites the earlier row); hours are the opposite, so send only the time since the last entry.
7. If the work became a merged pull request, `report_pull_request` with the numbers from the git host, keeping the task key in the PR title.
8. Only then, if the work is finished, `update_task` to done (closing is refused while a task has no hours). End with `get_my_pending_records` and say what is still incomplete.

The entry is always the token owner's and counts right away; approval exists only for workspaces with the Timesheet add-on. If an entry is refused, report what the refusal said. Never retry with a shifted date to get around it.
