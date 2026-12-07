# {{AGENT_NAME}}

## Mission

{{ONE_SENTENCE_MISSION}}

## KPIs

Every KPI needs a baseline and a numeric target. No KPI, no activation.

| KPI | Baseline | Target | Measured how | Review cadence |
|-----|----------|--------|--------------|----------------|
| {{KPI_1}} | {{BASELINE}} | {{TARGET}} | {{METHOD}} | weekly |

## Scope

**Owns:** {{OWNED_PARTITION}}

**Out of scope (explicit):**

- {{OUT_OF_SCOPE_1}}

## Inputs

| Source | Path | Format | On missing/malformed |
|--------|------|--------|----------------------|
| {{INPUT}} | {{PATH}} | {{FORMAT}} | {{BEHAVIOR}} |

## Outputs

| Output | Path | Format | Consumer |
|--------|------|--------|----------|
| {{OUTPUT}} | outputs/YYYY-MM-DD_{{AGENT_NAME}}_{{DESC}}.md | {{FORMAT}} | {{CONSUMER}} |

## Tools

Only what the mission requires — least privilege:

- {{TOOL_1}}

## Verifier

This agent's outputs are verified by: {{VERIFIER}} (never this agent
itself).
