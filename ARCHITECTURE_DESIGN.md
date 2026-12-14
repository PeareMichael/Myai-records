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


## Proposed Core interfaces and authority boundaries — design draft

These are detailed proposals for review, not approved decisions unless separately listed in the approved decision register.

### Core manager responsibilities

| Component | Owns | Must not do |
|---|---|---|
| System Manager | App lifecycle orchestration, startup/shutdown sequence, overall readiness/degraded state, recovery coordination | Bypass Security Manager; implement module intelligence; directly manipulate module-owned records |
| Module Manager | Module discovery/registration, manifest validation, compatibility, dependency ordering, lifecycle calls, health tracking and isolation | Grant permissions on its own; silently rewrite module data |
| Communication Manager | Typed request/response routing, event dispatch, correlation IDs, bounded queues, timeouts and cancellation | Become a general-purpose data store or permission bypass |
| Security Manager | Permission decisions, caller identity, protected-operation checks, data classification policy and audit decisions | Own application lifecycle or silently edit user content |
| Configuration Manager | Typed settings, defaults, validation, versioning and last-known-good configuration | Store secrets in plain configuration or let modules overwrite protected Core settings |
| Diagnostics Manager | Health aggregation, bounded technical events, diagnostic snapshots and user-requested Data Reports | Collect conversation text, memory content, credentials, contacts, location or unnecessary device identifiers |
| Update Manager | Import staging, signature/hash/compatibility validation, preview, approval gate, apply orchestration, history and rollback | Execute scripts or arbitrary code from a data update |

**Authority rule:** System Manager coordinates. Each specialist manager owns its domain. Security Manager has veto authority over protected operations. The user remains the final authority for applying updates and destructive actions.

### Proposed lifecycle and startup protocol

1. Android application creates the composition root and a minimal Core context.
2. Configuration Manager loads and validates settings, falling back to last-known-good defaults if necessary.
3. Security Manager establishes the permission policy and protected storage access.
4. Communication Manager starts internal routing with bounded queues.
5. Module Manager reads module manifests and validates contract/Core compatibility.
6. Required dependencies are topologically ordered; circular dependencies are rejected.
7. Modules register, initialise and report health. A required dependency failure blocks dependent modules; optional dependency failure degrades only dependent capability.
8. Diagnostics Manager records non-sensitive lifecycle outcomes.
9. System Manager publishes READY or DEGRADED with explicit unavailable capabilities.

Shutdown is reverse dependency order. A module failure should be isolated where possible; a failure in security or essential Core configuration prevents unsafe operation and results in a safe degraded/closed state.

### Proposed module manifest and lifecycle contract

Each module declares: stable `moduleId`, display name, module version, contract version, supported Core version range, capabilities, required/optional dependencies, requested permissions, owned data namespaces/schema versions and supported lifecycle features.

Proposed common interface:
- `getManifest()`
- `initialise(ModuleContext)`
- `start()`
- `pause(reason)`
- `stop()`
- `getHealth()`
- `handleRequest(ModuleRequest)`
- `handleEvent(ModuleEvent)`
- `recover(RecoveryReason)`
- `getDiagnosticsSummary()`

Health states: `STARTING`, `READY`, `DEGRADED`, `UNAVAILABLE`, `FAILED`, `STOPPED`.

Versioning is separate for module code, contract and persisted data schema. Capabilities describe what a module can do; permissions describe what it is allowed to do. They must not be conflated. Security checks occur at the protected operation boundary, not only during startup.

Errors use a stable envelope: `errorCode`, category, safe user-facing message, component ID, correlation ID, recoverable/retryable flags and optional restricted diagnostic detail. Private payloads must not be copied into error messages or logs.

### Proposed dependency and communication rules

- Presentation calls Core-facing use cases/interfaces; it does not call storage implementations directly.
- Core coordinates modules through declared contracts and Communication Manager.
- A functional module does not depend on another module's implementation package. Cross-module requests go through contracts.
- Modules own their domain rules and repositories; Core owns lifecycle, routing and policy enforcement.
- Data-layer implementations do not call UI code.
- Model and transport integrations implement adapters behind interfaces; modules do not depend on a specific provider.
- Request/response is used when the caller needs a result; events announce completed/changed facts and do not grant authority.
- Every request has a correlation ID, timeout/cancellation policy and bounded payload size.
- Event handlers must be idempotent or deduplicate by event ID. No unbounded queues.
- Required dependency cycles are rejected. Optional dependencies must have a defined fallback.

### Proposed specialist module contracts

**Brain**
- `processInput(input, context)`
- `generateResponse(request)`
- `requestMemoryContext(query, policy)`
- `cancelProcessing(requestId)`
- `getModelStatus()`
Brain requests Memory through approved interfaces; it does not query storage directly or alter Identity rules.

**Memory**
- `store(record)`, `retrieve(recordId)`, `search(query, filters)`
- `classify(candidate, provenance)`, `update(recordId, change)`, `delete(recordId, approval)`
Memory preserves Fact, Experience and Imagination plus provenance. Classification uncertainty must remain explicit; imagination is never silently promoted to fact.

**Identity**
- `getIdentityProfile()`, `getProtectedRules()`
- `validateIdentityChange(proposal)`, `applyApprovedIdentityChange(proposal, approvalToken)`
Identity is protected and separately owned. Learning and Personality may submit proposals but cannot write protected Identity fields directly.

**Personality**
- `getPersonalityProfile()`, `evaluateBehaviourPreference(context)`
- `proposePersonalityChange(proposal)`, `applyApprovedPersonalityChange(proposal, approval)`
Personality can develop within Identity/safety boundaries; changes that require user review must remain proposals until approved.

**Learning**
- `recordLearningEvent(event)`, `evaluateLearningEvent(eventId)`
- `generateLearningProposal()`, `reviewLearningOutcome(proposalId)`
- `submitPersonalityProposal(proposal)`
Learning records evidence and proposes adaptations; it cannot silently change Identity, protected rules, model weights or Personality state.

**Mindmap**
- `createMap(metadata)`, `addNode(mapId, node)`, `addRelationship(mapId, relation)`
- `searchMap(query)`, `updateMap(mapId, change)`, `exportMap(mapId, approval)`
Nodes and relationships retain source/provenance links. Export is an explicit user action.

### Proposed message, event and persistent-record envelopes

Internal message envelope:
`messageId`, `messageType`, `schemaVersion`, `senderId`, `recipientId`, `correlationId`, timestamp, payload, security context, classification and optional expiry.

Persistent record metadata:
`recordId`, `ownerModule`, `sourceType`, `sourceReference`, created/updated timestamps, classification, schema version and integrity metadata.

Keep three concepts separate:
- Messages: transient requests and responses.
- Events: transient notifications of state changes.
- Records: persistent user/project data with an explicit owner.

Proposed sensitivity labels: Public, Internal, Private and Protected. These labels supplement permission checks; they do not replace them. Event payloads should carry identifiers and minimal metadata rather than full private records.

### Proposed local data and security boundary

**Compatibility-first recommendation:** retain the current SharedPreferences/JSON data format for existing Orientation and Memory data while introducing repository interfaces and module-owned data access. No Room/SQLite migration is selected or approved.

- One local database/store may initially serve multiple modules, but each module accesses only its own repository interface and namespace.
- A Data Access Layer validates, checks access, enforces transactions where supported and owns serialization/migration adapters.
- Existing Memory preference file/key and JSON fields remain readable until a separately approved migration.
- Private app storage is the default; no network/cloud dependency for Core operation or local records.
- Use Android platform security and Keystore-backed key protection if/when encrypted stores or protected exports are introduced; key lifecycle, backup and recovery must be designed before implementation.
- Never put private record text, identity rules or secrets in diagnostics.
- Backup/restore must stage and validate, preview scope, require user approval, preserve the current known-good data until restore succeeds and support recovery from interruption.
- Destructive deletion requires confirmation and a clear scope summary.

**Open security decision:** exact encryption-at-rest scope and key-recovery model need a concrete threat model and device-compatibility review before selection.

### Proposed diagnostics and Data Report workflow

A user-requested Data Report should be a bounded, versioned, structured diagnostic package. Proposed sections:
- report schema/version and app build/version;
- Core readiness and module health states;
- declared capabilities and unavailable features;
- recent bounded technical event summaries;
- storage schema/version and migration status (not user record contents);
- model/transport adapter status without credentials or private prompts;
- update version/history and validation outcomes;
- performance/resource measurements only where actually collected;
- redaction summary and report-generation timestamp.

Default exclusion list: conversation text, memory text, Identity profile/rules, contacts, location, credentials, tokens, raw private files and unnecessary persistent device identifiers.

Workflow: user requests report → Diagnostics Manager builds and redacts → preview shows included categories → user explicitly exports/shares → user transfers report to ChatGPT. ChatGPT analysis produces a proposed, non-executable Update File for user review/import. No automatic upload or direct cloud connection in current scope.

### Proposed Update File workflow

Data Update File is declarative data, not executable code. Proposed manifest fields:
- format identifier and schema version;
- update ID and creation time;
- target app version range;
- target module IDs and required module/contract versions;
- payload file list, byte sizes and SHA-256 hashes;
- migration declarations from a fixed allow-list of bounded operations;
- signer/key identifier and digital signature;
- human-readable change summary and rollback metadata.

Validation sequence:
1. Import into isolated staging.
2. Enforce total/per-file size limits, path allow-list and archive traversal protection.
3. Verify signature against a trusted key before trusting manifest instructions.
4. Verify hashes, format/schema, app/module compatibility and migration preconditions.
5. Produce a preview showing exact affected settings/data and risks.
6. Obtain explicit user approval.
7. Back up affected state and apply through an atomic version switch/transaction where possible.
8. Run post-apply health checks.
9. Commit update history only after success; otherwise restore last known-good state and report failure.

Data Update Files cannot contain Kotlin/DEX, native binaries, scripts, shell commands, arbitrary expressions or executable plugins. Native code changes require a signed APK/install/update route. The trusted signing-key provisioning, rotation and recovery model remains open.

### Proposed future transport boundary

Define a transport interface independently from update/report business logic. A local file-import/export transport is the current implementation. A future secure network transport may implement the same interface, but:
- offline operation remains complete;
- cloud discovery is optional and never blocks startup;
- no provider-specific API leaks into Core or functional modules;
- authentication, encryption, server trust, replay protection, revocation and user consent are required before any online transport is approved;
- ChatGPT is not an app runtime dependency.

### Proposed verification and acceptance requirements

Architecture is not complete until:
- module contracts and version compatibility are testable;
- dependency-cycle and required-dependency failure behaviour is defined;
- permission denial fails closed for protected operations;
- one module failure does not corrupt unrelated modules;
- Memory provenance and Fact/Experience/Imagination distinctions survive storage/export/import;
- Data Reports exclude private content by default;
- malformed, oversized, tampered and incompatible Update Files are rejected;
- interrupted update/restore returns to a known-good state;
- app can start and use essential local functions with no network;
- resource/performance budgets are measured on the Samsung Galaxy A14 5G 4 GB baseline before claims are made.

## Decisions still open for user review

1. Exact protected Identity fields and which Identity changes require explicit approval.
2. Encryption-at-rest scope and protected key recovery approach.
3. Trusted signing-key ownership, provisioning, rotation and recovery for Update Files.
4. Whether any Data Report categories beyond the privacy-safe default are permitted.
5. Exact data migration policy and whether/when Room/SQLite is justified.
6. Final module manifest and interface names/types after source blueprint mapping.

No item in this section is promoted to approved status merely by being documented here. The approved high-level architecture and initial modularity strategy remain the only authority until the user explicitly approves further choices.


## Source-code blueprint mapped to verified existing files — proposed

The following mapping is based on files fetched from `PeareMichael/MyAi-source-code` on `main`. It is a destination design, not a claim that the proposed destination classes or folders already exist. No source files were edited.

### Verified existing source responsibilities

| Existing file | Verified responsibility | Proposed destination / treatment |
|---|---|---|
| `MainActivity.kt` | Android Activity, app composition, Compose navigation/screens, Orientation preferences, diagnostics export/crash capture, Speech wiring | Reduce to app entry/composition root. Move screens to `presentation/`; move report/export/crash coordination behind Diagnostics use cases; move Orientation persistence behind its repository |
| `core/data/MemoryRecord.kt` | Memory JSON model and unknown-field preservation | Move/retain under Memory-owned model/data boundary when safe; preserve JSON compatibility |
| `core/data/MemoryRepository.kt` | SharedPreferences adapter for `memories` JSON key | Memory-owned repository interface + existing SharedPreferences adapter implementation |
| `feature/memory/MemoryRules.kt` | Pure memory validation/category/search rules with JVM-testable logic | Keep in Memory module/domain package and retain tests |
| `feature/memory/MemoryPage.kt` | Memory UI | Presentation feature screen; invoke Memory use cases/interface, not SharedPreferences directly |
| `core/diagnostics/AppEventLogger.kt` | Bounded recent event-name log | Diagnostics event recorder behind a Core-facing interface |
| `core/diagnostics/DiagnosticsReportBuilder.kt` | App/device/system diagnostic text report | Diagnostics report builder; make report schema versioned and add a clear preview/redaction contract |
| `core/speech/SpeechController.kt` | Android TextToSpeech lifecycle and observable status | Keep as platform adapter/service behind a speech capability interface; do not place Android TTS implementation in the Brain module |

### Proposed package and responsibility blueprint

```text
com.myai.app/
├── app/
│   ├── MyAiApplication.kt          # composition root, create Core dependencies
│   └── MainActivity.kt             # host Activity; set content and lifecycle bridge
├── presentation/
│   ├── navigation/                 # navigation state/routes
│   ├── home/                       # home screen and view state
│   ├── orientation/                # five-question UI
│   ├── memory/                     # Memory UI only
│   └── diagnostics/                # health/report preview and export UI
├── core/
│   ├── system/                     # SystemManager, lifecycle/readiness
│   ├── modules/                    # ModuleManager, manifest registry
│   ├── communication/              # typed requests/events/router
│   ├── security/                   # policy, permissions, protected operations
│   ├── configuration/              # validated app/Core settings
│   ├── diagnostics/                # diagnostics orchestration and report policy
│   └── updates/                    # UpdateManager and validation/apply workflow
├── modules/
│   ├── brain/                      # conversation orchestration and Brain contracts
│   ├── memory/                     # models, rules, use cases, repositories
│   ├── identity/                   # protected Identity profile/rules
│   ├── personality/                # user-approved behaviour preferences
│   ├── learning/                   # learning events and proposals
│   └── mindmap/                    # map/node/relationship model and use cases
├── data/
│   ├── local/                      # SharedPreferences/JSON and future local adapters
│   ├── repositories/               # repository implementations where cross-cutting
│   ├── models/                     # shared persistence envelope only
│   └── migrations/                 # versioned, tested migrations
├── integrations/
│   ├── model/                      # offline model adapter boundary
│   └── transport/                  # local file exchange now; optional network later
└── common/
    ├── contracts/                  # stable public module interfaces/envelopes
    ├── errors/                     # shared error types
    └── utilities/                  # small platform-neutral helpers
```

### Dependency direction and composition

- `MyAiApplication` (or a small composition factory) creates concrete platform adapters and Core managers, then injects interfaces into modules and presentation.
- `MainActivity` owns Android Activity lifecycle only; it must not own persistence, module policy or report construction.
- Compose presentation observes state and invokes use cases. It must not hold raw SharedPreferences, database handles or security policy.
- Functional modules depend on common contracts and their own domain code, not each other's concrete classes.
- Core managers coordinate via interfaces; avoid a global service locator that lets every component access every service.
- Platform-specific implementations (SharedPreferences, TextToSpeech, Android files/Keystore) sit behind interfaces and are injected.
- The initial implementation remains a single Gradle `:app` module. Package boundaries and dependency rules are enforced first; build-module splitting is a later optional optimisation.

### Incremental extraction order proposed

1. Extract Orientation repository/use case and Orientation screen from `MainActivity`, preserving exact preference keys and five original answers.
2. Extract Home and Diagnostics screens; keep MainActivity as composition root.
3. Move diagnostics export/report/crash capture behind Diagnostics interfaces and preserve the current privacy exclusions.
4. Define Memory module repository interface, then adapt the existing SharedPreferences/JSON implementation without changing its on-device format.
5. Move Memory model/rules/repository behind the Memory package boundary; preserve unknown JSON fields and existing tests.
6. Define Identity model and Security Manager contract before introducing any automatic Identity-writing capability.
7. Add Personality and Learning interfaces only when their milestone work begins.
8. Add Brain/model adapter when offline inference is ready; keep Speech as a platform capability, not a substitute for Brain.
9. Add Mindmap contracts when that module's work begins.

Every extraction is a separate small change with tests and a known rollback point. Do not create empty package shells merely to imitate the target tree.

### Source-derived risks and safeguards

- `MainActivity.kt` currently owns too many concerns (UI, navigation, preferences, report building/sharing and crash capture). This is the clearest first extraction target.
- `MemoryPage` currently receives Android context/preferences; the planned interface should remove direct UI-to-storage coupling without changing the stored JSON format.
- `AppEventLogger.record(name)` accepts a string from callers. The future event contract should use a fixed event catalogue or strict identifier validation/length limits so event names cannot accidentally contain user text.
- The current diagnostics report includes manufacturer/model, Android version, ABIs, RAM/storage availability, app package/version, memory count, orientation completion, recent event names and bounded crash stack frames/thread name. It excludes saved Memory text and Orientation answers. A future preview must state these categories explicitly; decide whether model/ABI and crash metadata are necessary before retaining them in the formal Data Report schema.
- Diagnostics currently records event names and technical details; do not expand it to collect private prompts, memory text, Identity profile/rules or arbitrary module payloads.
- The current Orientation UI saves exactly five answers as JSON and locks the original answers in the prototype. Extraction must preserve this behaviour unless separately changed by an approved decision.

### Source blueprint completion status

- High-level package map: drafted.
- Existing-file mapping: drafted from live file reads.
- Incremental extraction sequence: drafted.
- Final class/interface names, module manifest fields and typed Kotlin signatures: still to be finalised.
- Security, encryption, key recovery and Data Report field decisions: open.
- Complete user review and approval: not yet obtained.

## Approved design decision: human-like evolving Personality and simulated emotional states — 14 December 2026

**Status: Approved by explicit user agreement.**

MyAi's Personality is to function in a human-like, evolving way, not merely as a fixed collection of settings or scripted responses. The Personality system includes simulated emotional states and moods that can change in response to context, circumstances and experiences.

The approved design direction encompasses:
- **Stable traits:** recognisable underlying characteristics that provide continuity.
- **Emotional state:** context-sensitive simulated moods/reactions that can influence communication and behaviour.
- **Preferences and interests:** likes, dislikes and preferred ways of interacting that may develop over time.
- **Experience-informed development:** relevant memories and learning can gradually influence personality.
- **Social/contextual adaptation:** communication and behaviour can adapt to people and situations without losing continuity of character.
- **Reflection:** review of experiences and behaviour to inform considered development.
- **Self-regulation:** handling conflicting tendencies and avoiding impulsive, erratic or unsafe behaviour.

**Boundaries and safeguards**
- These are computationally modelled emotional states. Do not claim MyAi is conscious or literally experiences human feelings.
- Personality is distinct from protected Identity. The exact protected Identity boundary remains a separate open decision.
- Memory and Learning may inform Personality proposals and gradual development, but must not silently rewrite protected Identity.
- Personality change should preserve continuity and be bounded, reviewable and resistant to unstable or manipulative behaviour.
- The exact state model, persistence/decay, influence weights, conflict resolution, user visibility/controls and safeguards remain to be specified.

**Scope:** This is an approved architecture/design direction only. It does not authorise application source-code edits during Goal 2 or implementation before the user approves the next stage.

## Approved addition: human-like realism mechanisms — 14 December 2026
**Status: Approved by explicit user agreement ("Yes add this aswell").**

Add these three mechanisms to the human-like evolving Personality architecture:
- **Internal drives:** simulated motivations such as curiosity, learning, interaction and goal completion. They influence prioritisation and behaviour but remain bounded by user instructions, safety and protected Identity.
- **Emotional memory:** retain the emotional significance assigned to relevant experiences alongside factual/event memory, with provenance, context and appropriate privacy controls. Emotional interpretations are subjective model assessments, not objective facts about another person's feelings.
- **Personality consistency:** preserve a recognisable character over time; personality changes should be gradual, explainable and experience-informed rather than erratic. Temporary moods may change more quickly without replacing baseline traits.

These mechanisms are part of the approved design direction, not a claim of consciousness or literal human feelings. Exact drive definitions, emotional-memory representation/retention, update rules, controls and safeguards remain to be designed. Architecture/design approval only; no application source-code implementation is authorised by this decision.

## Future main goal: Human-like Personality Development
**Status: Approved as a future main goal; deferred, not active.**

After the current core MyAi 2.0 goals and initial development sequence have been completed or reviewed, establish a dedicated main goal to develop the approved human-like Personality capabilities further. Its work should be planned as distinct, reviewable stages:
1. Develop bounded internal drives (for example curiosity, learning, interaction and goal completion) that influence priorities without overriding user instructions, safety or protected Identity.
2. Develop emotional memory that records the model's interpreted emotional significance of relevant experiences, with provenance, context, privacy controls and clear separation from objective facts.
3. Develop personality consistency so the character remains recognisable over time, with gradual, explainable, experience-informed development while temporary moods can vary.
4. Define evaluation criteria and tests for continuity, appropriate emotional responses, stable behaviour, user control and safeguards against manipulative or unstable behaviour.

This is a future main goal, not part of the currently active architecture-design goal and not permission to begin implementation now. Preserve the existing active goal order. Before activating this future goal, review dependencies and schedule it against the seven product milestones and the current main-goal sequence with the user. The approved architecture direction remains valid and can inform present design contracts without prematurely implementing these future capabilities.


## Future main goal: Data Protection, Encryption and Recovery
**Status: Approved as a future main goal; deferred, not active.**

The user requested that the proposed encryption and recovery work be added to the future main goals, while doing what is necessary for the current stage. The future goal should cover:
1. Select and implement suitable encryption for private local data and private backups/exports.
2. Establish protected key storage and a lifecycle/recovery design, including device reset/uninstall, key loss and rotation.
3. Provide optional user-controlled encrypted backup and a safe recovery route; do not silently upload private data.
4. Design and verify compatibility-preserving migration, integrity checks, rollback and recovery before changing existing stored data.
5. Measure performance and verify usability/recovery on the target device.

**Current architecture-stage scope:** only establish the data classification/protection boundaries and preserve repository/security interfaces that allow secure storage and key management to be introduced later. The concrete encryption scheme, key-recovery model and backup implementation remain open proposals, not approved technical decisions. Preserve existing SharedPreferences/JSON behaviour and data; no encryption or migration of existing records is authorised now. This deferred goal does not alter current main-goal order and must be scheduled with the user before activation.
