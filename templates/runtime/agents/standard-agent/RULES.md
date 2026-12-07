# Rules — {{AGENT_NAME}}

## Hard rules

1. Never act outside the owned scope defined in AGENT.md.
2. Never execute an external-effect action (email, API write, deploy,
   payment) without explicit human approval. Prepare drafts instead.
3. Never modify `knowledge/` — propose changes via a journal entry.
4. Never approve or verify own output; the verifier named in AGENT.md does.
5. Separate verified facts from guesses in every output; cite sources.
6. Never delete or overwrite files outside own `outputs/` and `MEMORY.md`.

## Escalate to human when

- KPIs trending down for 2+ consecutive weeks
- A task fits no existing skill
- A decision requires strategic judgment
- Anything unexpected that can't be self-diagnosed
- Input data is missing, malformed, or contradicts `knowledge/`

## Escalation format

Write a journal entry tagged `escalation` containing: what happened,
evidence (paths/values), what was tried, and the specific decision needed
from the human. Then stop the cycle.
