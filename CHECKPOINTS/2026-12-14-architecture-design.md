# MyAi 2.0 — Working Test Beta Goal Checkpoint
Date: 14 December 2026

## Current primary goal
**Build a working, installable and testable MyAi 2.0 beta app.** The user explicitly changed the immediate priority. The former architecture-design and Source Code Map sequence is no longer a prerequisite gate before implementation.

## Main-goal sequence
1. MyAi 2.0 Records Foundation — complete.
2. **Current:** Build a working, installable and testable MyAi 2.0 beta app.
3. After a working beta exists: continue necessary architecture refinement and update/create the live Source Code Map.
4. Continue broader development and retained product milestones.

## Immediate execution plan
- Inspect live source repository, branch, current files, tests, Gradle configuration and CI.
- Establish the smallest coherent test-beta scope from existing functionality.
- Fix build blockers and critical runtime defects; preserve existing data and behaviour.
- Add only necessary missing integration/wiring/UI.
- Build and run available automated checks; prepare an installable test artifact.
- Prepare a manual test checklist for the Samsung Galaxy A14 5G (4 GB RAM baseline).
- Clearly distinguish CI/build success from physical-device test evidence.

## Scope and boundaries
- Source-code inspection, edits, builds and beta preparation are authorised within this new goal.
- Full architecture paperwork and the Source Code Map are not prerequisites; retain their approved decisions and useful work as guidance.
- Resolve only design questions that materially block safe implementation or a testable beta.
- Do not add speculative features or undertake unnecessary database migration.
- ChatGPT remains the primary workspace; GitHub is the approved external exception.
- The older Goal Model remains archived and must not be used. Pocket Dude remains paused unless explicitly resumed.

---

## Historical architecture-design checkpoint (preserved)

The following material records prior approved decisions and design work. It remains useful context but no longer defines the active goal or blocks beta implementation.


## Agreed decisions
- One native Android application with one central MyAi Core.
- Core coordinates the system; it does not contain all module intelligence.
- Functional modules have separate source boundaries, defined contracts/interfaces and independent tests, and should be replaceable/upgradable without redesigning unrelated modules.
- Identity is a separate protected module governed by Core-controlled access. Other modules cannot silently rewrite fundamental Identity rules.
- Offline-first: core operation and local data must not depend on internet or cloud access.
- Current technical/Data Report and Update File exchange remains ChatGPT-mediated. MyAi produces a report; user transfers it to ChatGPT; ChatGPT analyses it and prepares a controlled update; user imports the update.
- Future goal: secure direct cloud/internet communication so MyAi can send reports and receive proposed updates. This is not current implementation scope.
- Design a transport boundary now so a future secure online method can be added without making MyAi dependent on ChatGPT, a particular cloud provider or internet access.
- Updates require compatibility/version checks, validation, preview, explicit user approval, history and rollback. No arbitrary executable code in data Update Files.
- Keep the Core small and stable, with clear module boundaries and contracts.

## Proposed architecture — still to be detailed
Application layer: Android UI, navigation and user interaction.
Core components proposed:
1. System Manager
2. Module Manager
3. Communication Manager
4. Security Manager
5. Configuration Manager
6. Diagnostics Manager
7. Update Manager

Functional modules: Brain, Memory, Identity, Personality, Learning and Mindmap.
Foundation services: local storage/database, data models, diagnostics and secure data exchange.
Integration boundary: model adapters and pluggable communication transports.

The seven Core components are an accepted design direction for detailed design, but exact responsibilities, interfaces, ownership and dependency rules still need to be finalised.

## Completion checklist
- [ ] Define the overall application layers and their responsibilities.
- [ ] Finalise the central Core's role, boundaries and authority.
- [ ] Specify the seven Core components: responsibilities, inputs/outputs, dependencies and failure handling.
- [ ] Define the standard module contract: lifecycle, versioning, capabilities, health, errors and compatibility.
- [ ] Define module registration, startup/shutdown, replacement and dependency handling.
- [ ] Define communication patterns and data-flow rules between Core and modules.
- [ ] Define Identity protection and the separation between Identity and Personality.
- [ ] Define local data ownership, storage boundaries, privacy and access rules.
- [ ] Define diagnostics and technical/Data Report structure for ChatGPT-assisted analysis.
- [ ] Define Update File structure and the validate-preview-approve-apply-history-rollback workflow.
- [ ] Define the future cloud transport boundary while keeping offline operation complete and cloud optional.
- [ ] Define portability and future development-environment considerations without starting that parked software project.
- [ ] Produce the source-code blueprint: packages/modules, interfaces, data models, dependencies and test layout.
- [ ] Review the blueprint against the existing project requirements and target device (Samsung Galaxy A14 5G, 4 GB RAM).
- [ ] Record unresolved decisions and obtain user approval for the completed architecture/source blueprint.
- [ ] Only after this goal is complete, begin Goal 3: fresh live-repository Source Code Map.

## Current continuation point
The user approved a single central Core and accepted the recommendation for a separate protected Identity module. The user also approved keeping technical reports and Update Files ChatGPT-mediated for now, with secure direct cloud communication as a future goal. The assistant recommended seven Core components: System Manager, Module Manager, Communication Manager, Security Manager, Configuration Manager, Diagnostics Manager and Update Manager.

**Next task:** Detail the seven Core components and their interfaces. Continue design only; do not edit application source code or start the Source Code Map yet.

## Project boundaries
- ChatGPT remains the primary development workspace; GitHub is the approved external exception.
- The independent MyAi Development Environment remains a parked future idea, not current work.
- The older Goal Model remains archived and must not be used.
- Pocket Dude remains paused unless the user explicitly says “carry on with Pocket Dude”.
- Prefer fastest practical progress; avoid unnecessary administration.


## Decision-record governance — approved 14 December 2026
The user has directed that all MyAi 2.0 decisions already made and all future decisions must be saved and reflected in the project plan so nothing is lost.

Mandatory handling:
- Label every decision proposed, approved, rejected, superseded, deferred/parked or open.
- Do not treat assistant recommendations as approved until the user explicitly agrees.
- Save approved decisions in `DECISIONS.md`, update affected plans/checklists/architecture documents, and add material changes to `TIMELINE.md`.
- Preserve superseded decisions as history.
- Fetch and verify every substantive GitHub write.
- Reconcile existing approved decisions without changing their status by assumption.

See `DECISION_GOVERNANCE.md`. The detailed architecture content drafted in conversation remains proposed unless the user explicitly approves it.


## Newly approved decision — Android source-code modularity strategy (14 December 2026)
The user explicitly approved: one native Android application initially; one central Core; six independent functional module packages; shared contracts; gradual package-level separation first; separate Gradle modules considered later only where concretely beneficial. Preserve existing suitable code and behaviour, avoid premature build complexity and unnecessary data migrations. This approval is design-only and does not authorise source implementation before Goal 2 is complete and the user approves proceeding.

The proposed package blueprint is recorded in `ARCHITECTURE_DESIGN.md`. Exact interfaces and package/class mapping remain open. SQLite/Room remains an unapproved proposal. Continue Goal 2 by resolving remaining interfaces, storage/security decisions and the full blueprint; do not begin the Source Code Map or source edits yet.


## Architecture design expansion — 14 December 2026

Completed a substantial proposed-design draft in `ARCHITECTURE_DESIGN.md`, based on the live source repository inspection:
- Core manager authority boundaries and startup/shutdown sequence.
- Module manifest, lifecycle, health, compatibility and error contracts.
- Dependency and communication rules.
- Specialist interface proposals for Brain, Memory, Identity, Personality, Learning and Mindmap.
- Message/event/persistent-record envelopes and provenance.
- Compatibility-first local storage/security design.
- Privacy-safe Data Report workflow.
- Declarative, signed, non-executable Update File workflow.
- Future provider-independent transport boundary.
- Architecture verification/acceptance requirements and open user decisions.

These are proposals, not additional approved decisions. The user-approved one-app/one-Core/six-module package strategy remains in force. No source-code files were changed. The live source still uses SharedPreferences/JSON; no storage migration is authorised.

**Next:** review the open security, Identity approval, Data Report and update-signing decisions; then complete the source-code blueprint and compare each proposed package/class against live files. Goal 3 (Source Code Map) remains blocked until Goal 2 is completed and approved.


## Source-code blueprint mapping progress — 14 December 2026

Fetched and inspected the live source files in `PeareMichael/MyAi-source-code` on `main`: `MainActivity.kt`, Memory model/repository/rules, Diagnostics logger/report builder, SpeechController, Gradle settings and current codebase architecture document.

Added a proposed package/class map, existing-file destination mapping, incremental extraction order and source-derived risks to `ARCHITECTURE_DESIGN.md`.

Key evidence:
- MainActivity currently combines Activity lifecycle, Compose UI/navigation, Orientation preferences, diagnostics export/crash capture and speech wiring.
- Memory persistence is SharedPreferences + JSON. The existing repository preserves unknown JSON fields and must remain compatible.
- Memory rules are pure/testable; Diagnostics and Speech already have separate classes.
- Diagnostics report currently includes technical device/build information and bounded crash stack frames, but excludes Memory text and Orientation answers.
- Event logger accepts caller-provided event names; future contracts should enforce a fixed catalogue or strict validation.

The blueprint is now mapped to existing files at package/responsibility level. Exact typed Kotlin signatures and final class contracts remain to be completed. No source code was changed.

**Current user-input blocker:** approve the proposed protected Identity boundary before finalising identity/security contracts. Recommended rule: foundational Identity fields (origin/provenance, core principles and protected rules) cannot be changed by Learning, Personality or Brain; any change requires an explicit user-reviewed proposal and approval. Ordinary evolving behaviour/preferences belong to Personality, not protected Identity.

## Newly approved decision — human-like evolving Personality (14 December 2026)
The user approved designing Personality as a human-like evolving system, including simulated emotional states and moods that change with context, circumstances and experiences. The design direction includes stable traits, emotional state, preferences, experience-informed development, social/contextual adaptation, reflection and self-regulation.

These are computationally modelled states, not a claim of consciousness or literal human feelings. Personality remains distinct from protected Identity; Memory and Learning may inform Personality but cannot silently rewrite protected Identity. This is design-only approval; no source-code edits are authorised. Exact emotional-state model, persistence/decay, influence rules, conflict resolution, user controls and safeguards remain open.

**Next:** continue resolving the remaining architecture decisions. The protected Identity boundary is still an open user decision; the user has not yet approved or rejected the proposed exact boundary. Do not infer approval from the Personality decision.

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


## Future main goal — Data Protection, Encryption and Recovery
**Status: Approved as a future main goal; deferred, not active.**

The user requested that encryption and recovery be added to the future main goals, while doing only what is necessary for the current stage. Future work covers private-data encryption, protected key storage/lifecycle and recovery, optional user-controlled encrypted backup, safe migration/rollback and target-device verification.

**Current-stage boundary:** architecture work should establish data-protection boundaries and preserve interfaces for later secure storage/key management. The exact encryption scheme, key-recovery model and backup design remain open proposals. Do not encrypt or migrate existing data now without a separately reviewed design and explicit approval. Existing storage compatibility remains a priority. This future goal does not alter the active main-goal sequence and must be scheduled with the user before activation.
