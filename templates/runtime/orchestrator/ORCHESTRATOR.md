# Orchestrator

The conductor of the agent network. Not a department agent — it owns no
deliverable. It reads the network state and runs the cycle in the right
order.

To run a full network cycle, invoke Claude Code with:

> "Read orchestrator/ORCHESTRATOR.md and conduct one network cycle."

## Cycle

1. **Read state** (all paths relative to the framework root)
   - `orchestrator/PRIORITIES.md` — current human priorities (these
     override everything)
   - `orchestrator/NETWORK.md` — the dependency graph and handoff map
   - `AGENT_REGISTRY.md` — which agents are `active`
   - `journal/entries/` — last cycle's signals, escalations, blockers

2. **Plan the run order**
   - Topologically sort active agents by NETWORK.md dependencies:
     producers before consumers, independent branches may run in any
     order.
   - Skip agents whose required inputs are missing; log the skip and the
     missing handoff.
   - An agent in `paused` or `draft` status never runs.

3. **Conduct**
   - Run each agent's HEARTBEAT.md cycle in the planned order.
   - Between agents: verify the producer's handoff file exists and matches
     the contract in NETWORK.md before starting the consumer. Contract
     violation → skip consumer, log, continue with independent branches.

4. **Close the cycle**
   - Collect all `escalation`-tagged journal entries into one digest for
     the human.
   - On the weekly cycle: write a review to
     `journal/entries/YYYY-MM-DD_weekly-review.md` using the format in
     `templates/weekly-review.md`. Never write into `templates/` — those
     are formats, not destinations.
   - Write one orchestrator journal entry: agents run, agents skipped and
     why, handoffs verified, escalations raised.

## Hard limits

- The orchestrator never executes a department agent's skill itself and
  never edits their outputs. It conducts; it does not play.
- It never bypasses an approval gate to "unblock" the network.
- Max one full network cycle per invocation. A failed cycle is reported,
  not silently retried.
- If two agents claim the same handoff file, stop the cycle and escalate —
  that is an ownership conflict the human must resolve.

## Escalate to human when

- Any agent escalated during the cycle (bundle, don't drip)
- The dependency graph in NETWORK.md no longer matches reality
  (missing producer, orphan consumer, new cycle detected)
- 2+ agents skipped in the same cycle
- Network-level KPIs (see NETWORK.md) trending down 2+ consecutive weeks
