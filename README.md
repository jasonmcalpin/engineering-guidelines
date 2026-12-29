# Engineering Guidelines

Engineering defaults and reusable skills for long-lived production systems, readable by humans and usable by Codex, Claude Code, and other coding agents. Written from roughly 20 years of software engineering experience.

Inspired by [Karpathy-Inspired Claude Code Guidelines](https://github.com/multica-ai/andrej-karpathy-skills). This independent community project is not endorsed by OpenAI, Anthropic, or Andrej Karpathy.

## Why these guidelines exist

Software development is a process of discovery. We can establish a destination and design toward it, but practical experience will reveal requirements, constraints, and opportunities that we could not fully anticipate. When the right direction is uncertain, a deliberate experiment can produce useful knowledge even when its initial hypothesis proves wrong.

Good engineering makes that learning affordable. Clear responsibilities, explicit contracts, replaceable components, and independent definitions allow us to explore alternatives, revise decisions, and evolve individual parts of a system without rebuilding the entire application. Experiments should be bounded and reversible where practical, with their findings informing the architecture rather than accumulating as accidental complexity.

These guidelines exist not to eliminate uncertainty or enforce a rigid development process, but to help humans and coding agents build systems that remain understandable, reliable, and adaptable as their knowledge grows. The goal is not to make every original decision correct; it is to make the cost of discovering and correcting a wrong decision manageable.

Successful collaboration should improve not only the software and the process used to build it, but also the human's ability to understand, evaluate, and direct its evolution. Expertise varies across disciplines; agents should help make unfamiliar consequential decisions understandable as they arise in the work. The aim is to build understanding alongside software, not dependence on the agent.

**The measure of a successful collaboration is not just what we build together, but what we become capable of building next.**

## Principles

1. **Establish intent:** identify contracts, boundaries, assumptions, and architectural decisions before modifying a system.
2. **Preserve conceptual integrity:** choose the simplest maintainable architecture satisfying real requirements, and reassess its fitness when feature responsibilities expand.
3. **Control scope and dependencies:** avoid unrelated changes while updating every necessary consumer of a changed contract.
4. **Standards-first interoperability:** implement applicable protocol contracts and ecosystem conventions; verify that real consumers can discover, invoke, and interpret integrations.
5. **Human-centered interfaces:** keep workflows, commands, naming, and repository organization intuitive without sacrificing explicit control.
6. **Deliver verifiable outcomes:** state acceptance criteria, run relevant checks, and distinguish proven results from unverified claims.
7. **Design for adaptability:** isolate decisions that may change independently, keep boundaries replaceable when justified, and treat refactoring as normal engineering work.


8. **Manage lifecycles:** explicitly retire replaced implementations and superseded information; maintain compatibility only under an owned, justified contract.

9. **Separate definitions and data from execution:** identify independently varying capability instances and give them validated definition boundaries so reusable execution logic can evolve independently.

10. **Enable informed human authority:** adapt explanations to the person's domain-specific understanding, make consequential decisions understandable, and build human capability without obstructing routine authorized work.

11. **Preserve failure and uncertainty semantics:** keep consequential errors, unknown states, incomplete work and recovery evidence visible; never invent success or failure to simplify completion.

12. **Reasoning efficiency:** reduce the intelligence, context, and effort required for correct local engineering work without simplifying the product or sacrificing its integrity. Complement human understandability with explicit, discoverable, verifiable contracts for agents.

These are instructions to the coding agent, not an enforcement mechanism.

## Execution cadence

Build the complete authorized outcome in dependency order. Use focused intermediate checks to resolve concrete risks, reuse valid evidence and existing coverage, and consolidate comprehensive verification and reporting at meaningful feature or release boundaries. Commits and skill stages do not automatically require separate completion reports or approval. Explicit safety and release gates remain mandatory.

## Repository layout

```text
AGENTS.md
.agents/skills/
  architecture-review/SKILL.md
  requirements-review/SKILL.md
  regression-fix/SKILL.md
  change-verification/SKILL.md
  refactoring/SKILL.md
  capability-retirement/SKILL.md
  failure-semantics/SKILL.md
docs/
  INSTALLATION.md
  DESIGN.md
  EXAMPLES.md
ATTRIBUTION.md
```

## Install

See [installation instructions](docs/INSTALLATION.md) for Codex, Claude Code, and the recommended pinned-submodule integration. Shared guidance lives only in `AGENTS.md` and `.agents/skills/`; tool-specific files are discovery adapters.

## Choose a skill

| Workflow | When to use |
| --- | --- |
| `requirements-review` | A substantial request may omit requirements essential to its intended outcome |
| `architecture-review` | A design decision or change crosses architectural boundaries |
| `regression-fix` | Existing behavior regressed and needs diagnosis and recurrence protection |
| `change-verification` | A substantial change or PR needs contract and acceptance checks |
| `capability-retirement` | Replace or retire a capability, change authority, expire information, or introduce temporary compatibility |
| `failure-semantics` | Review consequential error handling, suppressed failures, uncertainty, diagnostics, fallbacks and recovery |
| `refactoring` | Review architectural fitness during substantial feature extensions, or perform standalone behavior-preserving restructuring |

Skills are optional, task-specific guidance. They do not replace project architecture, domain constraints, or human review.

## Design and provenance

See [reasoning efficiency](docs/REASONING_EFFICIENCY.md), [capability lifecycles](docs/CAPABILITY_LIFECYCLE.md), [retirement acceptance cases](docs/CAPABILITY_RETIREMENT_CASES.md), [human-centered interfaces](docs/HUMAN_CENTERED_INTERFACES.md), [standards-first interoperability](docs/STANDARDS_FIRST_INTEROPERABILITY.md), [MCP interface contracts](docs/MCP_INTERFACE_CONTRACTS.md), [adaptability and modularity](docs/ADAPTABILITY.md), [design rationale](docs/DESIGN.md), [task examples](docs/EXAMPLES.md), [requirements-review acceptance cases](docs/REQUIREMENTS_REVIEW_CASES.md), [failure-semantics acceptance cases](docs/FAILURE_SEMANTICS_CASES.md), and [attribution](ATTRIBUTION.md).

Key departure from the original inspiration: this project explicitly prioritizes maintainable system architecture and dependency-aware contract changes over strictly minimizing changed lines or code size.

## Contributing

Changes should explain which coding-agent failure mode they address and how improvement could be observed in a representative task. Keep always-on instructions concise and skill descriptions narrowly scoped.

## License

Licensed under the [MIT License](LICENSE). You may use, modify, and redistribute the material under its terms.
