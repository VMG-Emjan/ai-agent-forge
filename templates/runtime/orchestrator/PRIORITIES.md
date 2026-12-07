# Priorities

Human-set priorities for the whole network. The orchestrator and every
agent read this first; it overrides journal signals and default schedules.

Format: numbered, most important first, each with an expiry or review
date. Stale priorities (past date) are ignored and flagged.

1. {{PRIORITY_1}} — review by {{DATE}}

## Standing rules

- No external-effect action (email, API write, deploy, payment) without
  human approval, regardless of priority.
