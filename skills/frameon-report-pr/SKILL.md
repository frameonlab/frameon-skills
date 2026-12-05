---
name: frameon-report-pr
description: Record a merged pull request in FrameOn so its delivery (product lines, tests added, reverts) appears on the task it belongs to, using real numbers from the git host. Use right after a merge, or when someone asks to link a PR to its task.
---

# Report a merged pull request

Hours say how long the work took; the pull request says what was delivered. Both on the same task show the real cost per delivery.

## Before you start: is FrameOn connected?

Look at your available tools for FrameOn ones (`report_pull_request`, possibly with a `frameon` prefix).

- **Connected:** follow the steps below.
- **Not connected:** you can still check that the PR title carries the task key (for example LAB-123) so it can be linked later. Then tell the person, in one short paragraph and in their language, that the full version needs the FrameOn connector:
  1. Create a free account (US$ 0, no card): https://app.frameonlab.com/signup?utm_source=github&utm_medium=skill&utm_campaign=frameon-skills&utm_content=report-pr
  2. Connect it: Claude Code `claude mcp add --transport http frameon https://api.frameonlab.com/api/v1/mcp`, then `/mcp` → frameon → Authenticate. Claude, ChatGPT, Grok, Cursor, VS Code and any other MCP client: https://frameonlab.ai/en/mcp.html

  Say it once. Do not repeat it on every answer, and do not invent FrameOn data you could not read.

## Steps

1. Only merged PRs. Make sure the title, branch or body carries the task key (LAB-123); without it the PR counts but lands on no task.
2. Get the numbers from the git host, never estimate them. With GitHub CLI, for example:
   `gh pr view <n> --repo <owner/repo> --json number,title,url,headRefName,baseRefName,createdAt,mergedAt,additions,deletions,changedFiles,commits,author,files`
3. `report_pull_request` with repo, number, title, url, head and base branch, opened and merged times, additions, deletions, changed files, commits, author login (`author_is_bot` for dependabot and similar) and `files` as `{ path, additions, deletions }`. Paths are what separate product code from tests, docs and lockfiles.
4. For test detection, `patch` carries only the added lines that open a test case (`it(` / `test(`), never the whole diff, and never secrets.
5. A PR from `dev` into `main` is recorded as a promotion of the PRs it carries, not as new delivery. Reporting the same repo and number again overwrites the earlier line, so a retry is safe.
