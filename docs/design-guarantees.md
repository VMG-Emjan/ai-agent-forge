[← Back to README](../README.md)

# Design guarantees


- **Evidence-first**: no design decision without a cited inspection.
- **Minimum roster**: one agent unless more are justified; 5+ requires
  per-agent justification.
- **Least privilege**: read-only agents never get write tools; only
  verified tools are ever assigned.
- **Approval gates**: every external-effect action (email, API writes,
  deploys, payments) requires human approval. No exceptions.
- **Producer ≠ verifier**: enforced at design time and audit time.
- **PLAN/APPLY separation**: nothing is written until a human approves
  the exact file manifest.
