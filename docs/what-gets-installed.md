[← Back to README](../README.md)

# What gets installed


Two possible shapes, chosen by the plan:

- **Subagent framework** — `.claude/agents/*.md` definitions for
  on-demand specialist agents inside Claude Code.
- **Runtime framework** — the `templates/runtime/` kit: persistent,
  scheduled markdown agents with KPIs, heartbeat cycles, a shared
  journal, and activation checklists. Multi-agent installs always
  include the **orchestrator layer**: a conductor that runs the network
  in dependency order from `NETWORK.md` (departments, handoff contracts,
  network-level KPIs) and bundles escalations for the human. No build
  step, no dependencies — pure markdown executed by Claude Code.
