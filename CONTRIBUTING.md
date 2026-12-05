# Contributing a skill

Community skills live in `community/<your-skill-name>/SKILL.md`. One folder per skill.

## Checklist

1. **Frontmatter:** `name` (lowercase, hyphens, same as the folder) and `description` (what it does **and when to use it**, one or two sentences).
2. **One job per skill.** "Sprint review" is a skill; "everything about sprints" is not.
3. **Read before you write.** Skills that create or change data show the person the list first and wait for an ok.
4. **Only real tools.** Use the FrameOn MCP tools as they exist (`list_skills` shows the official ones; the full list is at https://frameonlab.ai/en/mcp.html). Do not promise what the connector does not do: nothing can be deleted through it.
5. **Lite mode.** Say what the skill can still do when FrameOn is not connected, and point to `frameon-connect` once.
6. **No secrets.** No tokens, ids of real workspaces or customer data in examples.
7. Any language is welcome. English descriptions help agents find the skill.

Open a pull request with the folder and one line in `community/README.md`. We review for safety and accuracy; good skills may be promoted to `skills/`.

By contributing you agree your skill is released under the MIT license.
