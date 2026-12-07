# Activation Checklist

An agent moves from `draft` to `active` in AGENT_REGISTRY.md only when
every item passes:

- [ ] Mission is one specific sentence
- [ ] Every KPI has a baseline and a numeric target
- [ ] Every skill maps to at least one KPI
- [ ] Every skill has an acceptance test (sample input → expected output)
- [ ] HEARTBEAT.md defines the read → assess → execute → log cycle and
      stop conditions
- [ ] RULES.md defines escalation triggers and format
- [ ] AGENT.md names an independent verifier (not the agent itself)
- [ ] Every input handoff defines malformed-data behavior
- [ ] All external-effect actions are behind human approval gates
- [ ] Tool list is least-privilege and every tool verified to exist
- [ ] Agent is listed in AGENT_REGISTRY.md
- [ ] One full dry-run cycle completed without external side effects
