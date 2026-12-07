# Network Map

The authoritative topology of the agent network: who produces what for
whom. The orchestrator conducts from this file; forge-auditor audits
against it. If reality and this file disagree, fixing this file is the
first task.

## Departments

| Department | Agent(s) | Owns |
|-----------|----------|------|
| {{DEPARTMENT}} | {{AGENT_NAME}} | {{DELIVERABLE}} |

## Dependency graph

Producers left, consumers right. Must be a DAG — no cycles.

```
{{PRODUCER_AGENT}} → {{HANDOFF_FILE}} → {{CONSUMER_AGENT}}
```

## Handoff contracts

One row per arrow above:

| Producer | File (path/pattern) | Format | Required fields | Consumer on malformed |
|----------|---------------------|--------|-----------------|----------------------|
| {{AGENT}} | {{PATH}} | {{FORMAT}} | {{FIELDS}} | {{BEHAVIOR}} |

## Network-level KPIs

Cross-agent outcomes no single agent owns — the orchestrator tracks these.

| KPI | Baseline | Target | Measured how |
|-----|----------|--------|--------------|
| {{NETWORK_KPI}} | {{BASELINE}} | {{TARGET}} | {{METHOD}} |

## Run order (derived)

Topological sort of the graph above — regenerate whenever an arrow
changes:

1. {{FIRST}} (no dependencies)
2. {{SECOND}} (needs {{FIRST}}'s handoff)
