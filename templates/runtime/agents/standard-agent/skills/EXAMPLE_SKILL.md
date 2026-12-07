# Skill: {{SKILL_NAME}}

Maps to KPI: {{KPI_NAME}} — a skill that maps to no KPI gets deleted.

## When to run

{{TRIGGER_CONDITION}}

## When NOT to run

{{NEGATIVE_CONDITION}}

## Steps

1. {{STEP_1}}
2. {{STEP_2}}
3. Write output to `outputs/YYYY-MM-DD_{{AGENT_NAME}}_{{DESC}}.md`

## Acceptance test

Sample input: {{SAMPLE_INPUT}}
Expected output: {{EXPECTED_OUTPUT}}

## Failure behavior

- Missing input → {{BEHAVIOR}}
- External source unreachable → {{BEHAVIOR}}
- Result ambiguous → skip, flag in journal entry, continue cycle
