---
name: architecture-review
description: Review multi-component designs or changes crossing architectural boundaries, including contracts, invariants, dependencies, compatibility, and migration. Not for trivial edits.
---

# Architecture review
1. Establish the destination, constraints, existing decisions, and authority. Read relevant code and architecture documentation.
2. Map component boundaries, data ownership, interfaces, trust boundaries, persistence, and failure semantics.
   Identify independently varying definitions and data (e.g., tasks, tests, challenges, models, workflows and policies) and distinguish new capability instances from new executable behavior. Assign authoritative definition ownership, storage, validation, discovery/registration, lifecycle, and reusable execution primitives as appropriate. Preserve existing security and registration constraints; avoid speculative engines or configuration languages.
3. Distinguish current invariants from proposed changes, and identify consumers affected.
   For replacements or changes of authority, identify superseded implementations, data, consumers and operational contracts. Use `capability-retirement` to define disposition, transition ownership and retirement evidence; do not assume backward compatibility or removal authorization.
4. Compare viable designs against conceptual integrity, operability, maintenance, and migration cost. Examine representative changes for reasoning efficiency: what system knowledge must be retained or rediscovered, which decisions can be settled at an owning boundary, and which constraints can be verified mechanically? Preserve necessary global context; do not optimize for context size alone.
5. Recommend one coherent design with dependency order, rollout or rollback strategy, and verification criteria, including definition-only extension and invalid-definition rejection where applicable.
6. Surface unresolved consequential decisions; state reasonable assumptions for minor uncertainty. For decisions requiring human authority, explain the relevant concepts, alternatives, recommendation, consequences, and evidence limits at a depth appropriate to the person's demonstrated understanding of that domain. Preserve delegated scope and avoid unnecessary approval gates.

Deliver: recommendation, contract and invariant impact, dependencies, risks, and concrete validation criteria. Do not change code unless requested.
