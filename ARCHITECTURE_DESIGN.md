# MyAi 2.0 — Architecture and Source-Code Design

Last updated: 14 December 2026
Status: In progress — contains approved decisions and clearly labelled proposals.

## Approved decision: initial Android source-code modularity strategy

The user explicitly approved this approach on 14 December 2026:

- Keep one native Android application initially.
- Use one central MyAi Core.
- Keep six functional modules independent at the source/package boundary: Brain, Memory, Identity, Personality, Learning and Mindmap.
- Define shared contracts/interfaces between Core and modules.
- Establish package-level separation gradually before considering separate Gradle build modules.
- Consider separate Gradle modules later only when there is a concrete technical benefit.

### Rationale
This is the fastest practical route that preserves the existing application and behaviour, avoids premature build complexity, establishes boundaries now and retains a path to stronger build-level isolation later.

### Scope and constraints
- This is an architecture decision only. It does not authorise source implementation or edits during the current design goal.
- Inspect and reuse suitable existing code before proposing replacements.
- Keep essential operation offline-first.
- Do not force an unnecessary storage migration.
- Any future persistence migration requires a separate approved design, validated migration and recovery route.
- Exact package/class assignments and interfaces remain to be completed in the full blueprint.

## Proposed package blueprint — not yet finalised

```text
com.myai.app/
├── app/                    # Android application entry point and composition
├── presentation/            # Compose screens, navigation and UI state
├── core/
│   ├── system/
│   ├── modules/
│   ├── communication/
│   ├── security/
│   ├── configuration/
│   ├── diagnostics/
│   └── updates/
├── modules/
│   ├── brain/
│   ├── memory/
│   ├── identity/
│   ├── personality/
│   ├── learning/
│   └── mindmap/
├── data/
│   ├── local/
│   ├── repositories/
│   ├── models/
│   └── migrations/
├── integrations/
│   ├── model/
│   └── transport/
└── common/
    ├── contracts/
    ├── errors/
    └── utilities/
```

This is a proposed logical package layout. It is not a claim that these directories already exist in the source repository.

## Existing source observations
The live `PeareMichael/MyAi-source-code` repository on `main` was inspected during this design session. It currently has one Android Gradle application module (`:app`), Kotlin, Jetpack Compose and Material 3, with existing Memory, Diagnostics and Speech code and tests. MainActivity currently contains significant UI/navigation/wiring responsibilities.

The inspected persistence implementation uses SharedPreferences and JSON for Orientation/Memory. The SQLite/Room recommendation is **proposed only, not approved**. Preserve existing behaviour and data until a separate storage decision and migration plan are approved.

## Proposed implementation strategy — subject to final blueprint approval
1. Separate presentation responsibilities from MainActivity.
2. Establish common contracts and errors.
3. Define Core manager boundaries.
4. Extract existing Memory behind its module interface.
5. Define Identity and Orientation boundaries.
6. Define Personality and Learning boundaries.
7. Define Brain and model adapter boundaries.
8. Define Mindmap boundaries.
9. Integrate and verify module contracts and behaviour.

No implementation is authorised by this plan while Goal 2 remains active.

## Open decisions and work
- Final Core-to-module interfaces and exact contracts.
- Exact package/class responsibilities and dependency graph.
- Local storage design, encryption/key management and backup/recovery.
- Whether/when to adopt Room/SQLite (unapproved proposal).
- Diagnostics/Data Report schema and privacy controls.
- Update package schema and safe apply/rollback design.
- Complete blueprint review against the Galaxy A14 5G 4 GB baseline and existing source.
- User approval of the completed architecture/source blueprint.

## Decision governance
All decisions are governed by `DECISION_GOVERNANCE.md`. Proposed, approved, rejected, superseded, deferred and open items must remain distinguishable. Explicit user approval is required before a proposal becomes an approved decision.
