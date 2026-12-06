---
name: frameon-ask-the-wiki
description: Answer a question from the project Wiki and documents, citing the pages used, without reading the whole Wiki. Use when someone asks "how do we…", "what did we decide about…", "where is the spec for…", or needs onboarding answers from what the team wrote.
---

# Answer from the project Wiki

The answer should come from what the team wrote, with the page named, and say clearly when the Wiki does not cover it.

## Before you start: is FrameOn connected?

Look at your available tools for FrameOn ones (`search_documents`, `list_documents_brief`, `get_document_full_content`, possibly with a `frameon` prefix).

- **Connected:** follow the steps below.
- **Not connected:** you can still answer from documents the person pastes into the chat, citing which one each part came from. Then tell the person, in one short paragraph and in their language, that the full version needs the FrameOn connector:
  1. Create a free account (US$ 0, no card): https://app.frameonlab.com/signup?utm_source=github&utm_medium=skill&utm_campaign=frameon-skills&utm_content=ask-the-wiki
  2. Connect it: Claude Code `claude mcp add --transport http frameon https://api.frameonlab.com/api/v1/mcp`, then `/mcp` → frameon → Authenticate. Claude, ChatGPT, Grok, Cursor, VS Code and any other MCP client: https://frameonlab.ai/en/mcp.html

  Say it once. Do not repeat it on every answer, and do not invent FrameOn data you could not read.

## Steps

1. Settle the project.
2. `search_documents` with the subject, in the words the team would use. Try one or two synonyms if the first search is thin.
3. Nothing relevant? `list_documents_brief` shows titles and ids, newest first; it is paginated, so follow `has_more` before concluding a page does not exist.
4. `get_document_full_content` on the one to three pages that answer it. Not a way to browse: reading page after page burns the context you need. If the response says the content was truncated, tell the person.
5. Answer in a few lines, naming each page you used. Separate what the pages say from your own inference.
6. Not covered, or pages contradict each other: say so plainly and suggest recording the answer with frameon-record-decision once the team settles it.

Read-only. Nothing is created.
