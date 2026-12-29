---
name: refactoring
description: Assess architectural fitness and restructure existing code when maintaining or materially extending a feature, modernizing an implementation, or optimizing behavior; also use for standalone behavior-preserving refactoring. Avoid speculative cleanup.
---

# Refactoring and architectural fitness

## Choose the mode
- **Standalone:** the requested outcome is improved structure with no intended observable behavior change.
- **Integrated:** the requested outcome is a feature extension, modernization, or performance change that may make the existing structure unfit. Assess the current design before deciding whether to refactor.
- For a trivial localized change without structural pressure, leave the design alone. Do not force a refactor.

## Assess fitness against the destination
1. Identify the new or existing capabilities and their lifecycle requirements. Read applicable project architecture, decisions, and code.
2. Inspect current responsibility ownership, directory/module layout, file and function cohesion, data flow, public interfaces, persistence, callers, dependencies, and tests. For major revisions, feature additions, and substantial extensions, this organization review is mandatory even if no refactoring results.
3. Check file placement and navigability, including whether feature/domain boundaries are clear, shared modules are truly shared, and substantial data/configuration lives outside executable code. Check for evidence of structural pressure: multiple unrelated responsibilities, duplicated behavior, special-case proliferation, crossing ownership boundaries, dependency inversion, difficult extension points, incompatible operational needs, or independently editable definitions/data embedded in implementation code, or repeated engine changes merely to add instances of an existing capability.
4. Decide **retain**, **extend within existing boundaries**, or **refactor as part of the requested change**. Explain the actual pressure and the smallest coherent target architecture. Do not optimize for line count or hypothetical future requirements. Assess whether the proposed structure reduces the information and decisions needed for representative changes without adding unnecessary indirection, obscuring the architecture, or omitting required context.

## Execute with explicit behavior boundaries
   For modernization or replacement, invoke `capability-retirement` when a capability or information source is superseded. Prefer replacing dependencies at existing boundaries rather than bypassing them with parallel dispatch or wrappers. Distinguish approved retirement from behavior-preserving restructuring.
5. Define a preservation contract for existing behavior: APIs, persisted formats and migrations, errors, performance constraints, and user-visible outcomes. For integrated work, separately enumerate the intentional new or changed behavior.
6. Add characterization/contract coverage where existing invariants are exposed to risk. Where practical, distinguish mechanical restructuring from behavioral changes in commits or reviewable diff sections; coordinated changes can remain in one PR when necessary.
7. Make only structural changes justified by the destination and its dependencies. Where embedded definitions or data create concrete change pressure, move them behind an appropriate validated definition/data boundary and keep code responsible for reusable execution, loading, validation and interpretation. Distinguish instance additions (such as tests, tasks, challenges or models) from genuinely new primitives; avoid hard-coded registries and speculative interpreters. Preserve external compatibility unless explicitly authorized; if behavior must change, document it as a contract change rather than calling it refactoring.
8. Review the resulting file tree and changed modules for misplaced files, responsibility sprawl, unnecessary coupling, duplicated functions, and unjustified new directories. Verify old behavior, new capabilities (integrated mode), interfaces, migrations, and relevant performance metrics where applicable. For a changed definition-driven boundary, verify a representative supported instance can be added or changed without modifying execution logic and invalid definitions fail visibly. Inspect the complete diff for accidental or unrelated changes.
9. Report the organization review and structural decision (including why the existing layout was retained, if applicable), changed ownership or dependencies, intentional behavioral differences, verification evidence, and unresolved risk. If no refactor was warranted, say why.

For integrated work, coordinate characterization and final verification with the enclosing feature. Add intermediate checks only where needed to protect a preservation contract or resolve risk; do not repeat the enclosing change-verification workflow or stop for a separate report.

Do not equate modernization with replacing libraries or adding abstractions. A working feature can still require restructuring when its responsibilities change; an initially simple implementation does not automatically require it.
