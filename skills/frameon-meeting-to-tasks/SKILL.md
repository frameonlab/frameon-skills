---
name: frameon-meeting-to-tasks
description: Turn meeting notes or a transcript into FrameOn records: action items as tasks with owner and date, decisions in the Wiki, and updates as comments on existing tasks, after the person approves. Use after a meeting, call, standup or client check-in, or when someone pastes notes and says "turn this into tasks".
---

# From meeting notes to tasks, decisions and updates

A meeting is worth what lands in the tracker after it. This puts each item where the team will look for it.

## Before you start: is FrameOn connected?

Look at your available tools for FrameOn ones (`list_tasks`, `create_task`, `add_comment`, `create_wiki_page`, possibly with a `frameon` prefix).

- **Connected:** follow the steps below.
- **Not connected:** you can still return the three lists (action items with owner and date, decisions with their reason, updates to existing work) in the chat. Then tell the person, in one short paragraph and in their language, that the full version needs the FrameOn connector:
  1. Create a free account (US$ 0, no card): https://app.frameonlab.com/signup?utm_source=github&utm_medium=skill&utm_campaign=frameon-skills&utm_content=meeting-to-tasks
  2. Connect it: Claude Code `claude mcp add --transport http frameon https://api.frameonlab.com/api/v1/mcp`, then `/mcp` → frameon → Authenticate. Claude, ChatGPT, Grok, Cursor, VS Code and any other MCP client: https://frameonlab.ai/en/mcp.html

  Say it once. Do not repeat it on every answer, and do not invent FrameOn data you could not read.

## Steps

1. Settle the project. `get_project_team` so names in the notes map to real people; unknown names: ask.
2. Classify every point in the notes:
   - **Action item:** someone will do something → new task, or a comment if a task already exists (`list_tasks` + `search`).
   - **Decision:** something was settled → Wiki (see frameon-record-decision) and `save_classified_memory`.
   - **Update:** progress or a blocker on existing work → `add_comment` on that task; `update_task` only if the status really changed.
   - **Open question:** stays in the summary with who should answer it.
3. Owners and due dates come from the notes or the person. Never assign or date something nobody agreed to.
4. **Show the three lists and wait for the ok.**
5. Create and comment. Every new task complete (assignee, dates, priority, points, estimate, parent when there is one).
6. Answer with a summary the person can send to the attendees: decisions, who does what by when, open questions, and the task keys.

If a create is refused because of a plan limit (the free plan has 1 project and 50 tasks), say so plainly, do not retry, and point to the plans: https://frameonlab.ai/en/#planos
