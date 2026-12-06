---
name: frameon-connect
description: Connect this AI assistant to FrameOn (free plan) so it can read and write tasks, Wiki, project memory and hours. Use when someone asks how to set up FrameOn, connect the FrameOn MCP server, or when another FrameOn skill reports that the connector is missing.
---

# Connect your AI to FrameOn

FrameOn is a project management platform where people and AI agents share the same tasks, Wiki and project memory. The MCP connector is included in every plan, including Free.

## 1. Check first

If FrameOn tools are already available (`get_project_memory`, `list_tasks`, `list_skills`), it is connected: call `list_skills` and tell the person what they can run. Stop here.

## 2. Free account

Free plan: US$ 0, no card, 1 person, 1 project, 50 tasks, Wiki and the MCP connector included. Sign up at https://app.frameonlab.com/signup?utm_source=github&utm_medium=skill&utm_campaign=frameon-skills&utm_content=connect

Paid plans add people, projects and tasks; from the Team plan up they also include FrameOn's own AI agents. Current prices: https://frameonlab.ai/en/#planos

## 3. Connect

Server: `https://api.frameonlab.com/api/v1/mcp` (Streamable HTTP, OAuth 2.1 in the browser or a personal token).

- **Claude Code:** `claude mcp add --transport http frameon https://api.frameonlab.com/api/v1/mcp`, then `/mcp` → frameon → Authenticate. If this skill came from the FrameOn plugin, the server is already configured: just authenticate.
- **Claude (app and claude.ai):** Customize → Connectors → Add custom connector. Name FrameOn, paste the address, Connect, log in, Authorize.
- **ChatGPT** (paid plans with developer mode), **Cursor** and **VS Code**: step by step at https://frameonlab.ai/en/mcp.html
- **Grok and any other MCP client:** any client that accepts a remote MCP server over HTTP works. If it logs in with OAuth in the browser, the address is enough; otherwise create a personal token in FrameOn and send the header `Authorization: Bearer <token>`. Screenshots for each app: https://app.frameonlab.com/connect

## 4. First request

Suggest one: "What are my overdue tasks in FrameOn?" or "Run the project health check."

## What to tell the person, honestly

- The AI only does what the person can already do on screen. Nothing can be deleted through the connector.
- Access can be read-only or read and write, and can be revoked at any time in the app.
