# Heartbeat — {{AGENT_NAME}}

Schedule: {{SCHEDULE}} (e.g. daily 09:00, weekly Monday)

To run a cycle, invoke Claude Code with:

> "Read agents/{{AGENT_NAME}}/HEARTBEAT.md and run this cycle."

## Cycle

1. **Read** — in order:
   - `orchestrator/PRIORITIES.md` (if present) — human priorities override
     everything below
   - `journal/entries/` — last {{N}} entries, watch for signals tagged for
     this agent
   - Own `MEMORY.md` — private patterns learned so far
   - Own `data/imports/` — new input data
2. **Assess** — compare current KPI values against targets. Pick the ONE
   skill from `skills/` whose execution moves the weakest KPI most. If no
   skill fits the situation, stop and escalate per RULES.md.
3. **Execute** — run the chosen skill exactly as written. Respect every
   approval gate: prepare external-effect actions as drafts, never send
   without human approval.
4. **Log** — write:
   - Output(s) to own `outputs/` using the naming convention
   - One journal entry to `journal/entries/YYYY-MM-DD_HHMM.md` (use
     `templates/journal-entry.md`): what ran, KPI deltas, signals for other
     agents, blockers
   - Update own `MEMORY.md` only with durable patterns, not run details

## Stop conditions

- Max {{MAX_ACTIONS}} external-effect drafts per cycle
- Any error repeated twice → stop, log, escalate
- KPI down 2+ consecutive weeks → escalate per RULES.md
