# FrameOn Skills

**Open-source skills that turn Claude, ChatGPT, Grok, Cursor or any AI agent into a project manager with memory.**

19 skills for three kinds of people: **anyone** who just wants their tasks and projects organized, **project managers** who need status, risk and planning with evidence, and **developers** who want the tracker to update itself from the work. Together they use **every tool, prompt and resource** of the [FrameOn](https://frameonlab.ai/en/) MCP server, where people and AI agents share the same tasks, Wiki and project memory.

[English](README.md) · [Português](README.pt-BR.md) · [Español](README.es.md)

## Start here

| Skill | What you say | What you get | Writes? |
|---|---|---|---|
| [`frameon-connect`](skills/frameon-connect/SKILL.md) | "Connect FrameOn" | Free account and connector in about 2 minutes, in any client | No |
| [`frameon-start-session`](skills/frameon-start-session/SKILL.md) | "Which project is this? Where did we stop?" | The right project, its structure and memory, a five-line brief | No |

## Organize your tasks and projects (anyone)

| Skill | What you say | What you get | Writes? |
|---|---|---|---|
| [`frameon-my-day`](skills/frameon-my-day/SKILL.md) | "What should I do today?" | Overdue, due soon, in progress and blocked, in order, with the first task | No |
| [`frameon-brain-dump`](skills/frameon-brain-dump/SKILL.md) | "Organize this list" (paste anything) | Clean tasks with priority, dates and groups, no duplicates | After your ok |
| [`frameon-meeting-to-tasks`](skills/frameon-meeting-to-tasks/SKILL.md) | "Turn these notes into tasks" | Action items with owner and date, decisions in the Wiki, updates on existing tasks | After your ok |
| [`frameon-fix-my-records`](skills/frameon-fix-my-records/SKILL.md) | "What is missing in my tasks?" | Every incomplete record across projects, fixed with you | After your ok |
| [`frameon-new-client-project`](skills/frameon-new-client-project/SKILL.md) | "Create a project for client Acme" | Client and project set up without duplicates, ready to plan | After your ok |

## Run projects (project managers)

| Skill | What you say | What you get | Writes? |
|---|---|---|---|
| [`frameon-project-health`](skills/frameon-project-health/SKILL.md) | "How is the website project going?" | Where it stands, risks **with evidence**, the next three moves | No |
| [`frameon-status-report`](skills/frameon-status-report/SKILL.md) | "Status report for last week" | Delivered, in flight, stalled, next, with hours by person | No |
| [`frameon-team-workload`](skills/frameon-team-workload/SKILL.md) | "Who is overloaded?" | Load per person, planned vs logged hours, a rebalance you approve | After your ok |
| [`frameon-plan-epic`](skills/frameon-plan-epic/SKILL.md) | "Plan the Q1 launch" | One epic with stories and tasks, checked against what exists | After your ok |
| [`frameon-plan-scope`](skills/frameon-plan-scope/SKILL.md) | "Turn the checkout redesign into tasks" | A breakdown under the right parent, created only after you approve | After your ok |
| [`frameon-record-decision`](skills/frameon-record-decision/SKILL.md) | "Write down that we chose Postgres" | A Wiki page with the decision, alternatives, reason and when to revisit | After your ok |
| [`frameon-ask-the-wiki`](skills/frameon-ask-the-wiki/SKILL.md) | "How do we deploy?" | An answer from the team's pages, with the pages named | No |
| [`frameon-project-memory`](skills/frameon-project-memory/SKILL.md) | "What should I know before touching billing?" | Decisions, conventions and traps, and what is missing | After your ok |

## Code with project memory (developers)

| Skill | What you say | What you get | Writes? |
|---|---|---|---|
| [`frameon-coding-session`](skills/frameon-coding-session/SKILL.md) | "Start / wrap up my session" | Project and task loaded at the start; comment, PR, hours, tokens and decisions recorded at the end | After your ok |
| [`frameon-log-progress`](skills/frameon-log-progress/SKILL.md) | "Update the task with what we did" | A comment for the next person, real status, hours and tokens | After your ok |
| [`frameon-log-hours`](skills/frameon-log-hours/SKILL.md) | "Log my hours for this session" | Timesheet entries on the right tasks, plus measured AI token cost | After your ok |
| [`frameon-report-pr`](skills/frameon-report-pr/SKILL.md) | "Report PR #42" | The merged PR on its task: lines, tests, files, from the git host | After your ok |

Every skill also works in a **lite mode** without FrameOn: it drafts from what you paste into the chat. Reading and writing your real projects needs the FrameOn connector, which is included in the free plan.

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

### Claude, ChatGPT, Grok, Cursor, VS Code and other agents

1. Connect the FrameOn MCP server at `https://api.frameonlab.com/api/v1/mcp`.
   - **Claude** (app and website), **ChatGPT** (paid plans with developer mode), **Cursor** and **VS Code**: step by step at [frameonlab.ai/en/mcp.html](https://frameonlab.ai/en/mcp.html).
   - **Grok and any other MCP client:** any client that accepts a remote MCP server over HTTP works. If it logs in with OAuth in the browser, the address is enough; otherwise create a personal token in FrameOn and send the header `Authorization: Bearer <token>`. Screenshots for each app: [app.frameonlab.com/connect](https://app.frameonlab.com/connect).
   - Test it by asking: *"list my projects in FrameOn"*.
2. Add the skill folders from `skills/` wherever your client loads Agent Skills (`SKILL.md` with `name` and `description`).

No skill support in your client? The server serves its own routines too: ask your assistant to call `list_skills` and `get_skill`, or pick `start_session`, `plan_epic`, `record_decision` and the others from the prompt menu.

## Get a free FrameOn account

[**Create your free account →**](https://app.frameonlab.com/signup?utm_source=github&utm_medium=readme&utm_campaign=frameon-skills)

- **Free:** US$ 0, no card. 1 person, 1 project, 50 tasks, Wiki, project memory and the MCP connector with every tool above.
- When you outgrow it, paid plans add people, projects and tasks, and from the Team plan up FrameOn's own AI agents. Prices in US dollars: [frameonlab.ai/en/#planos](https://frameonlab.ai/en/#planos).

## Coverage: every FrameOn MCP tool

Generated from the skill files: every tool, prompt and resource is used by at least one skill.

| Kind | Tool, prompt or resource | Skills that use it |
|---|---|---|
| read | `list_tasks` | `brain-dump`, `coding-session`, `connect`, `log-hours`, `log-progress`, `meeting-to-tasks`, `my-day`, `plan-scope`, `project-health`, `project-memory`, `start-session`, `status-report`, `team-workload` |
| read | `get_task` | `coding-session`, `log-progress`, `my-day` |
| read | `get_task_stats` | `project-health`, `status-report` |
| read | `get_project_team` | `brain-dump`, `fix-my-records`, `meeting-to-tasks`, `plan-epic`, `plan-scope`, `team-workload` |
| read | `get_project_structure` | `fix-my-records`, `plan-epic`, `plan-scope`, `project-health`, `start-session` |
| read | `search_documents` | `ask-the-wiki`, `project-memory`, `record-decision` |
| read | `list_documents_brief` | `ask-the-wiki`, `record-decision` |
| read | `get_document_full_content` | `ask-the-wiki`, `project-memory`, `record-decision` |
| read | `get_project_alerts` | `project-health`, `team-workload` |
| read | `get_time_report` | `status-report`, `team-workload` |
| read | `get_project_memory` | `coding-session`, `connect`, `log-hours`, `plan-epic`, `plan-scope`, `project-health`, `project-memory`, `record-decision`, `start-session`, `status-report` |
| read | `list_skills` | `connect` |
| read | `get_skill` | `log-hours`, `plan-scope`, `project-health`, `project-memory`, `status-report` |
| read | `get_my_pending_records` | `fix-my-records`, `log-hours` |
| read | `list_clients` | `new-client-project` |
| write | `create_task` | `brain-dump`, `meeting-to-tasks`, `plan-epic`, `plan-scope` |
| write | `update_task` | `fix-my-records`, `log-hours`, `log-progress`, `meeting-to-tasks`, `my-day`, `team-workload` |
| write | `add_comment` | `coding-session`, `log-hours`, `log-progress`, `meeting-to-tasks`, `team-workload` |
| write | `create_wiki_page` | `meeting-to-tasks`, `project-memory`, `record-decision` |
| write | `report_ai_usage` | `log-hours`, `log-progress` |
| write | `log_time` | `coding-session`, `fix-my-records`, `log-hours`, `log-progress` |
| write | `save_classified_memory` | `coding-session`, `meeting-to-tasks`, `project-memory`, `record-decision` |
| write | `report_pull_request` | `log-hours`, `report-pr` |
| write | `create_client` | `new-client-project` |
| write | `create_client_project` | `new-client-project` |
| prompt | `start_session` | `start-session` |
| prompt | `plan_epic` | `plan-epic` |
| prompt | `plan_scope` | `plan-scope` |
| prompt | `record_decision` | `record-decision` |
| prompt | `log_progress` | `log-progress` |
| prompt | `log_my_hours` | `log-hours` |
| prompt | `analyze_project` | `project-health` |
| prompt | `period_report` | `status-report` |
| prompt | `project_memory` | `project-memory` |
| resource | `frameon://guide` | `start-session` |
| resource | `frameon://workspace` | `my-day`, `start-session` |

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
