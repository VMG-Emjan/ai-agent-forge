# Conventions (authoritative)

- Agent folder names: lowercase kebab-case (e.g. `newsletter-agent`)
- Output files: `YYYY-MM-DD_agent-name_description.md`, written only to the
  agent's own `outputs/`
- Journal entries: `journal/entries/YYYY-MM-DD_HHMM.md` with tags
- Skill files: `agents/<name>/skills/SKILL_NAME.md`
- All files UTF-8

## Read / write boundaries

- **Read**: `knowledge/`, `journal/`, own `MEMORY.md`, own `data/imports/`
- **Write**: own `outputs/`, `journal/entries/`, own `MEMORY.md`
- **Never modify**: `knowledge/` — propose changes via a journal entry

## Cross-agent communication

Agents never call each other directly. Signals flow through `journal/`
entries only. Every producer→consumer handoff must specify: file path,
format, required fields, and consumer behavior on malformed data.

## Approval gates

Any action with external effect — sending email, writing to external APIs,
deploying, payments — requires explicit human approval before execution.
No exceptions, regardless of how routine the action seems.
