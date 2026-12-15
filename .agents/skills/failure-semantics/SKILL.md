---
name: failure-semantics
description: Design or review consequential error handling, diagnostics, uncertainty propagation, fallback, recovery and completion contracts; identify suppressed errors, false success or failure, and unsafe retries. Not for routine harmless exception handling.
---

# Failure semantics

Use when designing or changing a failure boundary, investigating misleading outcomes, reviewing error-heavy code, or diagnosing recovery and verification gaps. Scale review to actual risk.

1. Establish the owning contract, affected callers, state transitions and required evidence for each consequential outcome. Read implementations and representative consumers; do not assume a thrown exception establishes that no side effect occurred.
2. Inventory relevant catches, rejected promises, ignored exit statuses, default values, error translations, aggregation, fallbacks, retries, timeouts, cancellation, cleanup and verification. Trace both the original cause and the final caller-visible result. Include background work and secondary failures where relevant.
3. Distinguish observed success, confirmed failure or absence, denial, unsupported, unavailable or unverified, partial completion and ambiguous side effects as applicable. Do not impose a universal enum or error class hierarchy. A domain may intentionally coarsen public errors for security; preserve authorized operational distinctions without leaking sensitive information.
4. Identify information loss and its consequence. A known harmless condition may be ignored only where the contract justifies it; unexpected errors must remain actionable at the appropriate boundary. Preserve stable categories, operation and affected item/stage context, meaningful cause chains, retryability and evidence references where needed. Do not log secrets, duplicate every exception at every layer, or expose internal diagnostics indiscriminately.
5. Review recovery separately from the initial failure. Distinguish attempted recovery from confirmed recovery; retain material initial and secondary failure evidence. Reconcile ambiguous commits or termination before unsafe retries, release or continuation. Define safe behavior when reconciliation itself fails. Preserve partial results and do not overwrite the primary failure with a cleanup failure.
6. Surface consequential unresolved requirements or unknown guarantees; identify their owner, impact and resolution evidence. Resolve independently answerable questions using existing contracts and tools. Do not convert unverified assumptions into guarantees or introduce unnecessary approval gates.
7. Recommend the smallest coherent correction at the owning boundary, including affected consumers, diagnostics, documentation and migration where the observable contract changes. Use `regression-fix` for demonstrated defects and `change-verification` for delivery evidence.
8. Verify representative success, confirmed failure, unknown/unavailable, partial, cancellation and recovery paths as applicable. Inject relevant faults; assert both caller-visible outcomes and preserved diagnostic evidence. Include failed recovery, ambiguous side effects and safe subsequent execution when relevant. Existing adequate coverage is sufficient; do not add tests for every hypothetical failure.

Deliver: cause-to-outcome findings, confirmed defects versus missing evidence, impact and priority, owning boundary, justified suppression if any, proposed correction and observable acceptance criteria. Report unresolved states honestly. Do not change code unless requested.
