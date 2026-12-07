[← Back to README](../README.md)

# Usage


1. Open the client project in Claude Code.
2. Run `/forge-plan "what the system should achieve"`.
   - `forge-scout` sweeps the project read-only (conventions, data,
     available tools, security boundaries — everything cited).
   - `forge-architect` partitions the work semantically and designs the
     minimum viable agent roster: owners, verifiers, handoff contracts,
     orchestration, verification plan, exact file manifest.
3. Review the PLAN report. Nothing has been written yet.
4. Run `/forge-apply`. `forge-installer` writes exactly the manifest —
   with diffs shown for any existing file — then `forge-auditor`
   independently scores the result.
5. Later, run `/forge-audit` on any project to health-check an installed
   (or hand-built) framework.
