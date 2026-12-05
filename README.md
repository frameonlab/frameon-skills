# FrameOn Skills

**Open-source skills that turn your AI assistant into a project manager with memory.**

Ask Claude, Claude Code, ChatGPT, Cursor or any agent that reads `SKILL.md` to diagnose a project, write the weekly status report, break a goal into tasks, log the hours from a coding session, or hand over what the team learned. The skills run on the [FrameOn](https://frameonlab.ai/en/) MCP server, where people and AI agents share the same tasks, Wiki and project memory.

[English](README.md) · [Português](README.pt-BR.md) · [Español](README.es.md)

## The skills

| Skill | What you say | What you get | Writes? |
|---|---|---|---|
| [`frameon-project-health`](skills/frameon-project-health/SKILL.md) | "How is the website project going?" | Where it stands, risks **with evidence**, the next three moves | No |
| [`frameon-status-report`](skills/frameon-status-report/SKILL.md) | "Status report for last week" | Delivered, in flight, stalled, next, with hours by person | No |
| [`frameon-plan-scope`](skills/frameon-plan-scope/SKILL.md) | "Turn the checkout redesign into tasks" | A breakdown that checks for duplicates first, created only after you approve | After your ok |
| [`frameon-log-hours`](skills/frameon-log-hours/SKILL.md) | "Log my hours for this session" | Timesheet entries on the right tasks, plus measured AI token cost | After your ok |
| [`frameon-project-memory`](skills/frameon-project-memory/SKILL.md) | "What should I know before touching billing?" | The team's decisions, conventions and traps, and what is missing | After your ok |
| [`frameon-connect`](skills/frameon-connect/SKILL.md) | "Connect FrameOn" | Free account and connector set up in about 2 minutes | No |

Every skill works in a **lite mode** without FrameOn (it drafts from what you paste into the chat). Reading and writing your real projects needs the FrameOn connector, which is included in the free plan.

## Install

### Claude Code (plugin: skills + MCP server in one step)

```
/plugin marketplace add frameonlab/frameon-skills
/plugin install frameon@frameon
```

Then run `/mcp`, choose **frameon** and **Authenticate**. Your browser opens to log in.

### Claude Code (skills only)

```bash
git clone https://github.com/frameonlab/frameon-skills
cp -r frameon-skills/skills/* ~/.claude/skills/
claude mcp add --transport http frameon https://api.frameonlab.com/api/v1/mcp
```

### Claude, ChatGPT, Cursor, VS Code and other agents

1. Connect the FrameOn MCP server: `https://api.frameonlab.com/api/v1/mcp`. Step-by-step guide for each client: [frameonlab.ai/en/mcp.html](https://frameonlab.ai/en/mcp.html).
2. Add the skill folders from `skills/` wherever your client loads Agent Skills (`SKILL.md` with `name` and `description`).

No skill support in your client? The same five workflows are served by the MCP server itself: ask your assistant to call `list_skills` and `get_skill`, or pick them from the prompt menu.

## Get a free FrameOn account

[**Create your free account →**](https://app.frameonlab.com/signup?utm_source=github&utm_medium=readme&utm_campaign=frameon-skills)

- **Free:** US$ 0, no card. 1 person, 1 project, 50 tasks, Wiki, project memory and the MCP connector.
- When you outgrow it, paid plans add people, projects and tasks, and from the Team plan up FrameOn's own AI agents. Prices in US dollars: [frameonlab.ai/en/#planos](https://frameonlab.ai/en/#planos).

## Safety, in plain words

- The AI can only do what **you** can already do on screen, with your permissions.
- **Nothing can be deleted** through the connector.
- Skills that write always show you the list first and wait for your ok.
- Access is read-only or read and write, and you can revoke it in the app at any time.
- Privacy policy: [frameonlab.ai/privacidade.html](https://frameonlab.ai/privacidade.html).

## Share your own skill

Built a workflow on top of FrameOn (sprint review, client handover, retro, onboarding)? Put it in [`community/`](community/) and open a pull request. See [CONTRIBUTING.md](CONTRIBUTING.md).

## License

[MIT](LICENSE). Use, copy, adapt and share.
