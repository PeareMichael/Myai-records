# MYAI 2.0 — MASTER RECORD

Last updated: 14 December 2026
Status: Complete — records foundation consolidated and verified on 14 December 2026

## 1. Project identity and authority

Project: **MyAi 2.0**.

ChatGPT is the primary workspace for planning, coordination, records and development. GitHub is the approved external exception for durable records, source hosting and approved release hosting. Do not move development to other external platforms without the user's approval.

This repository, `PeareMichael/Myai-records`, is the authoritative home for current project records. Use [RECOVERY.md](RECOVERY.md) to resume from a new chat and [CHECKPOINTS/2026-12-14-github-foundation.md](CHECKPOINTS/2026-12-14-github-foundation.md) for the latest detailed state.

The older Goal Model is archived separately and must not be used. Pocket Dude is separate and paused; do not resume it unless the user explicitly says “carry on with Pocket Dude”.

## 2. Current main goal — architecture and source-code design

**Current main goal: Complete MyAi 2.0 Architecture and Source-Code Design.** The Records Foundation is complete. The active design goal must be completed and reviewed before beginning the Source Code Map or making application source changes.

Current scope:
1. Complete the central Core and seven Core-component specifications.
2. Complete functional module contracts, interfaces, dependencies and failure handling.
3. Complete communication, event, data provenance and classification rules.
4. Complete local storage, privacy, security, backup and recovery design.
5. Complete diagnostics/Data Report and controlled Update File design.
6. Complete the Android source-code blueprint and compare it with live source and target-device constraints.
7. Record open decisions and obtain the user's approval of the complete architecture/source blueprint.

The next goal is the fresh live-repository Source Code Map. Do not begin that map or implementation until this architecture-design goal is complete and the user approves proceeding. The historical Records Foundation completion requirements and its stop boundary are retained as historical governance, not as the current active goal. See [CHECKPOINTS/2026-12-14-architecture-design.md](CHECKPOINTS/2026-12-14-architecture-design.md) and [ARCHITECTURE_DESIGN.md](ARCHITECTURE_DESIGN.md).

## 3. GitHub repository roles

All three new repositories are intentionally **public**, as directed by the user.

- `PeareMichael/Myai-records` — authoritative project records, decisions, timeline, workstreams, commands, inventory and checkpoints.
- `PeareMichael/MyAi-source-code` — Android source, architecture documentation and tests. Source snapshot migration has already been approved and completed; source work is now paused pending records completion and the user's further direction.
- `PeareMichael/MyAi-2.0-beta` — tested beta releases, APKs, release notes and beta documentation. No APK has been published there.

Legacy repository `PeareMichael/myai-growing-mind` is preserved. A one-way snapshot was copied from commit `7f6fdd90682a407c6e685e9c2b74bb1b871a817b` into the new source repository with explicit approval. The legacy repository, branch and history were not changed. Do not modify or delete the legacy repository without separate explicit approval.

## 4. Product direction and device baseline

After records completion and the user's approval to begin the Source Code Map, the product goal remains the smallest practical working MyAi 2.0 on the Samsung Galaxy A14 5G, using the 4 GB RAM baseline.

Seven retained product milestones:
1. Development readiness.
2. Android shell.
3. Memory foundation.
4. Offline Brain.
5. Orientation and structured Memory.
6. Learning and Personality.
7. Beta 1 integration and verification.

Beta 1 acceptance requires evidence for offline conversation, persistence, memory, orientation, learning, recall, diagnostics, recovery and resource/performance requirements. A successful build or installation alone is insufficient. Physical-device testing must not be claimed without evidence.

## 5. Development and governance rules

- Prefer the fastest practical route; minimise administration and avoid unnecessary work.
- Inspect existing work before changing it.
- Work in focused tasks; split larger tasks.
- Protect existing functionality, source code, records and user data.
- Verify changes with evidence. Never claim success without verification.
- Routine testing should not unnecessarily delay work; the user can invoke `/test` for manual testing.
- Diagnose errors, try safe alternatives, verify fixes and continue where possible.
- Keep verified, planned, historical, unknown and blocked states distinct.
- Preserve approved workflow, command, governance and continuity changes in authoritative records and fetch them back.
- ChatGPT cannot run background work between messages or after chat closure. GitHub Actions can run independently after a push.
- `/continue` does not override an explicit stop or a user-imposed sequencing boundary.

## 6. Workstreams

The six workstreams are peers:
- COORD — Coordination.
- SFD — Source-First Development.
- ARC — Architecture and Integration.
- TST — Testing and Verification.
- ADM — Development Administration.
- SYS — In-app System Administration.

Responsibilities and boundaries are in [WORKSTREAMS.md](WORKSTREAMS.md).

## 7. Memory, privacy and safety constraints

Approved memory classes:
- **Fact** — information represented as factual.
- **Experience** — remembered experiences.
- **Imagination** — fictional or imagined material.

Never silently convert Imagination into Fact. Avoid logging private memory contents or conversation transcripts; never store credentials. Destructive memory actions require confirmation; exports require explicit user action. Preserve these as product constraints.

## 8. Historical Android baseline

The recovered historical build configuration recorded Kotlin, Jetpack Compose, Material 3, minimum API 26, compile/target SDK 35, JDK 17 and Gradle 8.9 in GitHub Actions. Recheck the active source configuration before relying on these details for future changes.

The target device remains Samsung Galaxy A14 5G, 4 GB RAM. CI success is not physical-device verification.

The inspected legacy source included Memory data/repository/rules/UI, diagnostics/event logging and TextToSpeech controller. Detailed file/test observations are in [SOURCE_INVENTORY.md](SOURCE_INVENTORY.md).

## 9. Source snapshot migration and CI evidence

The user explicitly approved copying the snapshot from legacy commit `7f6fdd90682a407c6e685e9c2b74bb1b871a817b` into `PeareMichael/MyAi-source-code` on `main`.

- Destination import commit: `49a4a8626b540d825036612be5730eb150c2f06a`.
- 22 legacy text/source files imported; destination README preserved; legacy README retained as `docs/LEGACY_README.md`; provenance recorded in source repository `docs/SOURCE_IMPORT.md`.
- No binary files were present in the imported legacy tree. A basic scan found no obvious credential/private-key patterns; this was not a full security audit.
- Legacy repository and history remain untouched.
- Two destination Android Actions runs succeeded:
  - [Run #1](https://github.com/PeareMichael/MyAi-source-code/actions/runs/49385985995), commit `ab780f06cfa321d40178aabe03edd47090d99709`, artifact ID `16804179918`, 9,107,941 bytes, SHA-256 `c87aa54714dcfbd4fc97293fa18608fa9f4a762d277245bc4095588d66c00b4e`.
  - [Run #2](https://github.com/PeareMichael/MyAi-source-code/actions/runs/49386007505), commit `448915b97b1d68179071df280d0bd1915eb008b0`, artifact ID `16807305721`, 9,107,944 bytes, SHA-256 `1228ff5dc3d8dbecaedc8d8701c512e66c0463e6f6545097daf3b90485e281e0`.
- Both runs reached terminal success, including unit tests, debug APK build, artifact upload and cleanup. No APK was published to the beta repository. No physical-device testing is established.

## 10. Historical details and preservation

The older Library Master Record V2, version-14 working Master Record, recovery checkpoints, Maps Register and dated backups remain preserved unchanged. Durable product decisions and historical-source limitations have been reconciled in [LIBRARY_RECONCILIATION.md](LIBRARY_RECONCILIATION.md). Do not delete or overwrite these historical Library records as part of records completion.

The Maps Register v0.1 is a reference for map governance and logical architecture only. Its source snapshot is outdated; Goal 2 must create a fresh source-code map from live repository evidence.

Historical legacy checkpoint details (not current live-state claims): branch `myai-2.0-v0.2-foundation`; older commit `c43f894b79888ba3d00508025e0bd732195a51d1`; older Actions run #36. The later inspected legacy HEAD and run are recorded in [SOURCE_INVENTORY.md](SOURCE_INVENTORY.md).

Every substantive record change must be followed by an independent fetch/read-back check. A commit SHA alone does not prove content correctness.

## 11. Main-goal sequence

1. **Complete:** Complete the MyAi 2.0 Records Foundation (14 December 2026).
2. **Current:** Complete MyAi 2.0 Architecture and Source-Code Design. This is the active goal established by the user on 14 December 2026. Its checklist and current checkpoint are in [CHECKPOINTS/2026-12-14-architecture-design.md](CHECKPOINTS/2026-12-14-architecture-design.md).
3. **Next:** Develop the MyAi 2.0 Source Code Map, using the agreed architecture as its design target and inspecting the live source repository.
4. **After goal 3:** Get the MyAi 2.0 app testable.
5. **After goal 4:** Resume MyAi 2.0 development.

The architecture/source-design goal must be completed before the Source Code Map. No source implementation is authorised as part of the current design goal. All other previously retained goals and the seven product milestones remain retained unless the user changes them. The separately deferred future main goal for Human-like Personality Development is recorded below; it does not alter the active sequence.

## 12. Future direction — independent MyAi Development Environment (parked idea)

The user wants to explore creating dedicated software as the eventual final workspace for developing and managing MyAi 2.0. This is a future-plan idea only, not an active project stage or an instruction to begin building that software.

The intended long-term outcome is to make MyAi's application architecture and development workflow portable, so development can eventually migrate from ChatGPT/GitHub-centred workflows into a purpose-built MyAi Development Environment without requiring a complete rebuild.

When this idea is brought into the final plan at the appropriate stage, consider:
- Keeping the MyAi Android application separate from the software used to develop it.
- Defining clear module boundaries and documented interfaces.
- Using portable, versioned data/configuration formats and documented APIs.
- Designing Data Reports and controlled Update Files as documented interchange formats.
- Keeping ChatGPT optional rather than a runtime dependency of the Android app.
- Making source, build, test, diagnostics and update-management workflows transferable.

This is deliberately deferred. It does not change the current main-goal sequence, authorise Goal 2 work, or make the future development software part of the current Source Code Map task. The user will decide when it belongs in the final plan and when work should begin.




## Future main goal: Human-like Personality Development
**Status: Approved as a future main goal; deferred, not active.**

After the current core MyAi 2.0 goals and initial development sequence have been completed or reviewed, establish a dedicated main goal to develop the approved human-like Personality capabilities further. Its work should be planned as distinct, reviewable stages:
1. Develop bounded internal drives (for example curiosity, learning, interaction and goal completion) that influence priorities without overriding user instructions, safety or protected Identity.
2. Develop emotional memory that records the model's interpreted emotional significance of relevant experiences, with provenance, context, privacy controls and clear separation from objective facts.
3. Develop personality consistency so the character remains recognisable over time, with gradual, explainable, experience-informed development while temporary moods can vary.
4. Define evaluation criteria and tests for continuity, appropriate emotional responses, stable behaviour, user control and safeguards against manipulative or unstable behaviour.

This is a future main goal, not part of the currently active architecture-design goal and not permission to begin implementation now. Preserve the existing active goal order. Before activating this future goal, review dependencies and schedule it against the seven product milestones and the current main-goal sequence with the user. The approved architecture direction remains valid and can inform present design contracts without prematurely implementing these future capabilities.

## 13. Decision capture and record governance
The user has explicitly directed that **all MyAi 2.0 decisions already made and all future decisions must be preserved and reflected in the project plan**. This is an approved governance rule. See [DECISION_GOVERNANCE.md](DECISION_GOVERNANCE.md).

Decision status must be explicit: proposed, approved, rejected, superseded, deferred/parked or open. Assistant proposals are not approved until the user agrees. Approved decisions must be reflected in the decision register and relevant plan/checklist/architecture records; material changes must be added to the timeline. Preserve historical decisions and explain supersession rather than silently deleting them. Fetch every substantive write back and verify it.

The latest active goal sequence and architecture checkpoint govern current work. Older conflicting wording in historical records must be reconciled, not treated as a new instruction. Never store credentials or secrets in public records.


## 14. Approved Android source-code modularity strategy — 14 December 2026
The user explicitly approved this Goal 2 design: keep one native Android application initially, with one central Core, six independent functional module packages, shared contracts and gradual package-level separation first. Consider separate Gradle modules later only when there is a concrete benefit. This is an architecture decision, not implementation permission. Preserve existing behaviour and suitable code; do not introduce unnecessary build complexity or data migration. The proposed package blueprint and its rationale, scope, constraints and remaining open decisions are recorded in [ARCHITECTURE_DESIGN.md](ARCHITECTURE_DESIGN.md). The SQLite/Room suggestion remains unapproved and is only a proposal.

## 15. Approved human-like Personality direction — 14 December 2026
The user approved designing MyAi's Personality to function in a human-like, evolving way rather than as a fixed settings list or scripted response style. It includes simulated emotional states and moods that can change with context, circumstances and experiences. The design direction includes stable traits, emotional state, preferences, experience-informed development, social/contextual adaptation, reflection, gradual change and self-regulation.

These are computationally modelled states; do not claim that MyAi is conscious or literally experiences human feelings. Personality remains separate from protected Identity. Memory and Learning may inform personality development but cannot silently rewrite protected Identity. This is architecture/design approval only, not permission to edit application source code. Exact state representation, persistence/decay, influence rules, user controls and safeguards remain open for design. See DECISIONS.md and ARCHITECTURE_DESIGN.md.

## Approved addition: human-like realism mechanisms — 14 December 2026
**Status: Approved by explicit user agreement ("Yes add this aswell").**

Add these three mechanisms to the human-like evolving Personality architecture:
- **Internal drives:** simulated motivations such as curiosity, learning, interaction and goal completion. They influence prioritisation and behaviour but remain bounded by user instructions, safety and protected Identity.
- **Emotional memory:** retain the emotional significance assigned to relevant experiences alongside factual/event memory, with provenance, context and appropriate privacy controls. Emotional interpretations are subjective model assessments, not objective facts about another person's feelings.
- **Personality consistency:** preserve a recognisable character over time; personality changes should be gradual, explainable and experience-informed rather than erratic. Temporary moods may change more quickly without replacing baseline traits.

These mechanisms are part of the approved design direction, not a claim of consciousness or literal human feelings. Exact drive definitions, emotional-memory representation/retention, update rules, controls and safeguards remain to be designed. Architecture/design approval only; no application source-code implementation is authorised by this decision.


## Future main goal — Data Protection, Encryption and Recovery
**Status: Approved as a future main goal; deferred, not active.**

The user requested that encryption and recovery be pursued as a future main goal, while doing only what is necessary during the current stage. The future goal covers:
- Appropriate encryption for private local data and private backups/exports.
- Protected key storage and lifecycle, including loss, reset/uninstall, rotation and recovery considerations.
- Optional user-controlled encrypted backup and safe recovery, with no silent cloud upload.
- Compatibility-preserving migration, integrity checks and rollback safeguards.
- Performance, usability and recovery verification on the target device.

For the active architecture-design goal, limit work to necessary groundwork: define data-protection boundaries and preserve suitable repository/security interfaces for later secure storage and key management. The specific encryption scheme, key-recovery model and backup implementation remain open proposals. Do not encrypt or migrate existing user data now without a separately reviewed design and explicit approval. This future goal does not alter the current main-goal sequence and must be scheduled with the user before activation.
