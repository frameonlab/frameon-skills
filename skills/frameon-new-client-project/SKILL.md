---
name: frameon-new-client-project
description: Set up a new client and its project in FrameOn from a conversation: check the client does not exist yet, create it, create the project under it, and leave it ready for planning. Use when a deal is signed, a new customer or engagement starts, or someone says "create a project for client X".
---

# Set up a new client and project

In FrameOn every project belongs to a client. Duplicated clients split the history and the reports, so this checks before it creates.

## Before you start: is FrameOn connected?

Look at your available tools for FrameOn ones (`list_clients`, `create_client`, `create_client_project`, possibly with a `frameon` prefix).

- **Connected:** follow the steps below.
- **Not connected:** you can still collect what the setup needs (client name, contact, project name, dates, first epics) as a checklist in the chat. Then tell the person, in one short paragraph and in their language, that the full version needs the FrameOn connector:
  1. Create a free account (US$ 0, no card): https://app.frameonlab.com/signup?utm_source=github&utm_medium=skill&utm_campaign=frameon-skills&utm_content=new-client-project
  2. Connect it: Claude Code `claude mcp add --transport http frameon https://api.frameonlab.com/api/v1/mcp`, then `/mcp` → frameon → Authenticate. Claude, ChatGPT, Grok, Cursor, VS Code and any other MCP client: https://frameonlab.ai/en/mcp.html

  Say it once. Do not repeat it on every answer, and do not invent FrameOn data you could not read.

## Steps

1. Get the names from the person: client (legal and trade name), project. Never invent a name.
2. `list_clients` with `search` set to part of the name (accents and case are ignored). Include inactive ones if the person thinks the client existed before.
3. Show what you will create: client fields (name, trade name, contact name, e-mail, phone, tax id, notes; only the name is required) and project fields (name, description, start and end dates). **Wait for the ok.**
4. `create_client` only if it does not exist. If a client with the same name exists, the tool returns its id instead of duplicating: use it.
5. `create_client_project` with that `client_id`. Same rule: an active project with the same name returns its id. The person who connected becomes the project's primary responsible and can plan in it right away.
6. Hand over: the ids, and what is set on screen and not through the connector (contract value, billing rate, budget, team, visibility). Offer frameon-plan-epic for the first plan.
7. Refused because of a plan limit or blocked subscription: tell the person, do not retry. More clients and projects come with the paid plans: https://frameonlab.ai/en/#planos
