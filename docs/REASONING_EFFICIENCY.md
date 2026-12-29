# Reasoning efficiency

## Why this matters

A more capable model is not the only way to solve more complex engineering problems. We can also architect software so that individual engineering problems require less intelligence and context to solve correctly.

**Minimize the intelligence, context, and effort required to correctly understand, modify, and verify a system without compromising its functionality, architectural integrity, or reliability.**

Simplify the engineering problem, not the product. Resolve difficult shared decisions at the appropriate architectural boundary so that subsequent tasks can apply those decisions rather than continually reconstruct them. The initial cost of establishing and maintaining a good contract can be amortized across many future changes.

## Human understanding and agent reasoning

This principle complements, rather than replaces, [human-centered interfaces](HUMAN_CENTERED_INTERFACES.md) and informed human authority.

A human maintainer can develop a durable conceptual model of the project, abstract away implementation details, and use meaningful names, ownership, and interfaces to recover relevant context when needed. An agent may read a much larger volume of implementation text quickly, yet lack that accumulated project understanding or have to reconstruct it on each task. These are tendencies, not fixed limits on human or model capability.

Optimize for both forms of understanding. Preserve the system-level model and the rationale for consequential decisions. Make the evidence needed for local work discoverable and independently comprehensible. Avoid requiring either a person or an agent to read unrelated implementation or data simply to find the relevant behavior. Necessary architectural context is not waste; context unrelated to the task is.

## Design commitments

- **Move reasoning upstream.** Establish durable ownership, interfaces, invariants, dependency direction, and error semantics before distributing implementation work. Record decisions and their rationale at their authoritative boundary; do not multiply copies of the same architecture guidance.
- **Prefer local comprehensibility.** Separate independently varying definitions and data from mechanisms, group behavior by responsibility, and expose narrow, explicit contracts. A local modification should ordinarily require knowledge of the owning component and its relevant contracts, not unrelated subsystems.
- **Make obligations visible and verifiable.** State dependencies, side effects, permissions, input/output constraints, and failure semantics at appropriate boundaries. Use types, validated schemas, architectural checks, contract tests, and other supported enforcement where justified. A documented rule or type annotation alone may not enforce a runtime invariant.
- **Make knowledge discoverable.** Use consistent domain names and predictable locations for implementations, definitions, tests, contracts, and project decisions. Prefer authoritative references over repetitive instruction bodies or stale summaries.
- **Bound tasks without hiding consequences.** Supply the relevant project goal, existing decisions, authorized scope, interfaces, invariants, and acceptance criteria. Review dependencies and integration effects. Broaden the task or escalate when necessary, rather than ask a small model to guess about missing context or authorize its own boundary changes.
- **Avoid false locality.** File splitting, extra wrappers, speculative abstractions, excessive indirection, and duplicate definitions can increase the cost of understanding a simple change. Fewer tokens or files are not inherently better. Preserve semantic clarity, correctness, security, maintainability, explicit human control, and the complete intended outcome.

## Representative review and evaluation

Apply proportionally to substantial architecture and feature work:

1. Identify a representative maintenance or extension task and its intended result. What information and decisions are required to perform it correctly?
2. Can a maintainer find the relevant owning implementation, contract, definition, tests, and architecture constraints without scanning unrelated code? Would a definition-only change unnecessarily require touching an execution engine?
3. Can responsibility, effects, and failure paths be determined at the boundary? Which guarantees are mechanically enforced, which require review, and which remain assumptions?
4. Can the task remain local without losing relevant cross-boundary consequences? If not, identify the required broader context and coordination.
5. Compare the cost and correctness of the current and proposed approaches using evidence whenever practical. Preserve behavior, test relevant integrations and negative paths, and distinguish a promising structural change from a measured improvement.

Example evaluation: compare adding a supported provider instance via its validated definition and existing contract against adding another central dispatcher branch. Both must satisfy the same functionality, security constraints, registration policy, failure semantics, and acceptance tests. A genuinely new capability may need a new adapter or execution primitive; do not force it into a data definition.

For agent experiments, measure context read or supplied, tokens, tool calls, elapsed time, retries, escalation, architectural compliance, and successful verified outcomes under comparable conditions. Report failures and incomplete tasks as well as successes; a smaller context budget or lower token count is not an improvement if correctness declines. Model capability, language familiarity, tooling, and task difficulty can affect results independently of architecture.

This is a design principle and testable hypothesis, not a promise that small models can perform every task. Architecture and risk decisions still require appropriate expertise and authority. Use empirical findings to refine guidelines and task boundaries; retain the ability to choose a more capable model when warranted.
