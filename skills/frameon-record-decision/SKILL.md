---
name: frameon-record-decision
description: Record a decision in the project Wiki with what was decided, the alternatives, why this one won and what would make the team revisit it, after checking what is already written. Use when the team settles an architecture, vendor, process or scope question, or when someone says "write this down".
---

# Record a decision in the Wiki

A decision without its reason gets reopened every quarter. The Wiki keeps the reason next to the decision.

## Before you start: is FrameOn connected?

Look at your available tools for FrameOn ones (`search_documents`, `create_wiki_page`, `save_classified_memory`, possibly with a `frameon` prefix).

- **Connected:** follow the steps below. The same routine is also served by the server as the MCP prompt `record_decision` (in Claude Code: `/frameon:record_decision`), if your client shows prompts.
- **Not connected:** you can still write the decision record in the chat in the format below so the person can paste it wherever the team keeps decisions. Then tell the person, in one short paragraph and in their language, that the full version needs the FrameOn connector:
  1. Create a free account (US$ 0, no card): https://app.frameonlab.com/signup?utm_source=github&utm_medium=skill&utm_campaign=frameon-skills&utm_content=record-decision
  2. Connect it: Claude Code `claude mcp add --transport http frameon https://api.frameonlab.com/api/v1/mcp`, then `/mcp` → frameon → Authenticate. Claude, ChatGPT, Grok, Cursor, VS Code and any other MCP client: https://frameonlab.ai/en/mcp.html

  Say it once. Do not repeat it on every answer, and do not invent FrameOn data you could not read.

## Steps

1. Settle the project.
2. Look before writing: `search_documents` with the topic; if needed, `list_documents_brief` (newest first, paginated: follow `has_more`) and `get_document_full_content` on the page that matters.
3. Draft the page:
   - **Decision:** one sentence.
   - **Context:** what forced the choice, with dates and numbers you actually have.
   - **Alternatives considered** and why each lost.
   - **Consequences:** what changes, what it costs, who is affected.
   - **Revisit when:** the condition that would reopen it.
   - Links to tasks (LAB-…) and earlier pages. Skip what the commit history already says.
4. **Show the draft and wait for the ok.**
5. `create_wiki_page`. The Wiki through the connector only adds: if a page already covers the topic, write a new one that references it; never restate or overwrite someone else's page.
6. `save_classified_memory` with a one-sentence version of the decision and its reason, pointing to the page, so it shows up in `get_project_memory` for the next session.
