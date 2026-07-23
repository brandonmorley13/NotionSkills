# NotionSkills — Notion **MCP** skills & agents

Home for Claude skills and subagents that work with Notion through the **Notion MCP connector**
(the hosted integration — `notion-search`, `notion-fetch`, `notion-create-pages`,
`notion-update-page`, etc.). For the `ntn` **CLI** equivalent, see the companion repo
[Notion-CLI-Skills](https://github.com/brandonmorley13/Notion-CLI-Skills).

## What goes here
Any skill or agent whose Notion I/O runs through the MCP connector's tools (no local `ntn` binary,
no token file — the connector handles auth).

## Layout
- `skills/<name>/` — one folder per skill: `SKILL.md` + a `README.md` (what it does, trigger phrases,
  which MCP tools it uses, files needed to reuse).
- `agents/` — subagent definitions (`.md`) these skills invoke, one per file.

## Conventions
- Each skill folder is self-contained so it can be dropped into a project's `.claude/skills/`.
- Name the MCP tools a skill relies on in its README (e.g. `notion-query-data-sources`).
