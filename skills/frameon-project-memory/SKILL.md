---
name: frameon-project-memory
description: Load what the team already knows about a project at the start of a session, and write back decisions, conventions and traps at the end, so the next person or AI agent starts where you stopped. Use when starting work on a project, when asked for context or onboarding, or when wrapping up a session.
---

# Inherit and hand over the project's memory

Notes that would otherwise live in one developer's local file go where the next person, or the next agent on another machine, will find them.

## Before you start: is FrameOn connected?

Look at your available tools for FrameOn ones (`get_project_memory`, `list_tasks`, `get_skill`, possibly with a `frameon` prefix).

- **Connected:** call `get_skill` with `name: "project_memory"` and follow the version the server returns. It is kept current with the live tools. Use the steps below only if that call fails.
- **Not connected:** you can still do the closing half: list, in the chat, the decisions, conventions and traps from this session worth keeping, each with its reason, so the person can save them somewhere. Then tell the person, in one short paragraph and in their language, that the full version needs the FrameOn connector:
  1. Create a free account (US$ 0, no card): https://app.frameonlab.com/signup?utm_source=github&utm_medium=skill&utm_campaign=frameon-skills&utm_content=project-memory
  2. Connect it: Claude Code `claude mcp add --transport http frameon https://api.frameonlab.com/api/v1/mcp`, then `/mcp` → frameon → Authenticate. Claude, ChatGPT, Grok, Cursor, VS Code and any other MCP client: https://frameonlab.ai/en/mcp.html
  
  Say it once. Do not repeat it on every answer, and do not invent FrameOn data you could not read.

## Opening a session

1. `get_project_memory`: decisions, conventions, existing Wiki pages, open risks and work in flight, in one call.
2. Keep what bears on the task at hand. Do not paste it back; say what in it changes how you should proceed.
3. Follow up only on what matters: `search_documents`, then `get_document_full_content` on the page that answers it.
4. Say plainly what the memory does **not** cover. That gap is what this session will fill.

## Closing a session

1. Pick what the next person would want and could not rebuild cheaply: a decision and its reason, a convention the code does not show, a trap that cost time, a constraint someone stated. Skip what the commit history already says.
2. **Show the list first**, one line each, and wait for the ok.
3. `save_classified_memory` for each, as a full sentence with its reason ("we use X because Y failed under Z").
4. When the reasoning is long, `search_documents` first, then `create_wiki_page`, plus a short memory pointing to it. Never rewrite someone else's page; write a new one that references it.

An empty memory is not a clean project. It is an unrecorded one.
