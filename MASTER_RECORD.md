# MYAI 2.0 — MASTER RECORD

Last updated: 15 December 2026
Status: Complete — records foundation consolidated and verified on 14 December 2026

## 1. Project identity and authority

Project: **MyAi 2.0**.

ChatGPT is the primary workspace for planning, coordination, records and development. GitHub is the approved external exception for durable records, source hosting and approved release hosting. Do not move development to other external platforms without the user's approval.

This repository, `PeareMichael/Myai-records`, is the authoritative home for current project records. Use [RECOVERY.md](RECOVERY.md) to resume from a new chat, [GOALS.md](GOALS.md) as the user's permanent high-level Goal Line and [TASKS.md](TASKS.md) as the assistant-maintained execution roadmap, and [CHECKPOINTS/2026-12-15-run191-continuation.md](CHECKPOINTS/2026-12-15-run191-continuation.md) for the latest detailed state and conversation/assistant-behaviour handover.

The older Goal Model is archived separately and must not be used. Pocket Dude is separate and paused; do not resume it unless the user explicitly says “carry on with Pocket Dude”.

Latest session checkpoint: [15 December 2026 command directory implementation](CHECKPOINTS/2026-12-15-command-directory-implementation.md), following the SYS, ADM, ARC and TST specialist baselines. Run #191 unit tests, debug APK build and artifact upload are verified successful; emulator tests were skipped as instructed, and physical-device testing remains outstanding. The separate L3 supporting workstream was deactivated by the user on 15 December 2026; its historical 4/5 (80%) evidence remains preserved, with L3-C04 unverified. Do not reactivate L3 workflows without an explicit user instruction.

## 2. Current primary goal — working test beta app

**Current primary goal: Build a working, installable and testable MyAi 2.0 beta app.** The user explicitly changed the priority on 14 December 2026. The Records Foundation is complete. The immediate focus is now practical application progress rather than completing the full architecture paperwork first.

Primary outcome:
- A reproducible Android debug/beta build that installs and launches.
- A usable, coherent minimum feature set based on the existing source and approved product direction.
- Core existing functionality preserved, with critical defects fixed.
- Offline/local behaviour and data persistence working to the extent included in this test beta.
- Diagnostics that truthfully report app/module status and failures.
- A clear manual test checklist and a beta artifact the user can install and test.
- Honest separation of build/CI verification from actual physical-device verification.

Execution approach:
1. Inspect the live source repository, branch, build configuration, current CI and available tests.
2. Establish the smallest realistic beta scope from what already exists; do not invent unfinished features or overbuild.
3. Fix build blockers and critical runtime issues; reuse suitable code and preserve existing data formats.
4. Implement only the minimum missing wiring/UI needed for a coherent test app.
5. Build, run automated checks and prepare a test APK/artifact.
6. Provide installation and manual test instructions for the Samsung Galaxy A14 5G (4 GB RAM baseline), then incorporate test findings.

The former full Architecture and Source-Code Design goal and Source Code Map are no longer prerequisites. Preserve approved architecture decisions and existing design work as guidance. Resolve only the design questions that materially block safe implementation or a testable beta. Continue the remaining architecture refinement and fresh source mapping after a working beta exists or when a concrete blocker requires it. See [ARCHITECTURE_DESIGN.md](ARCHITECTURE_DESIGN.md) and the latest project checkpoint.

## 3. GitHub repository roles

All three new repositories are intentionally **public**, as directed by the user.

- `PeareMichael/Myai-records` — authoritative project records, decisions, timeline, workstreams, commands, inventory and checkpoints.
- `PeareMichael/MyAi-source-code` — Android source, architecture documentation and tests; active implementation/build/test work is now authorised within the working-beta goal.
- `PeareMichael/MyAi-2.0-beta` — tested beta releases, APKs, release notes and beta documentation. No APK has been published there.

Legacy repository `PeareMichael/myai-growing-mind` is preserved. A one-way snapshot was copied from commit `7f6fdd90682a407c6e685e9c2b74bb1b871a817b` into the new source repository with explicit approval. The legacy repository, branch and history were not changed. Do not modify or delete the legacy repository without separate explicit approval.

## 4. Product direction, Goal Line and major milestones

The overall vision is to build MyAi into a complete, independent, evolving AI system, with the Android app as its first home. The Goal Line is organised into three levels: overall vision, major milestones and individual goals. The authoritative ordered milestone and goal register is [GOALS.md](GOALS.md).

The current major milestone sequence is:
1. **M1 — Records and development foundation:** records foundation completed; Source Code Map is deferred supporting work, not a prerequisite gate.
2. **M2 — Working, testable Android app:** current active milestone; deliver a coherent, installable and genuinely testable app for the Samsung Galaxy A14 5G (4 GB RAM baseline).
3. **M3 — Core intelligence and conversation:** develop a genuine working Brain and end-to-end assistant conversation, evaluating offline feasibility.
4. **M4 — Memory and learning:** develop controlled, traceable learning from experiences and feedback.
5. **M5 — Human-like evolving Personality:** implement the approved design direction with bounded drives, emotional memory, consistency and safeguards.
6. **M6 — Integrated MyAi system:** integrate Brain, Memory, Identity, Personality, Learning and supporting modules into one coherent system.
7. **M7 — Security, privacy and resilience:** data protection, encryption, backup, recovery and secure controlled updates, under separate review and approval.
8. **M8 — Secure connected operation:** future user-controlled direct report/update communication; current workflow remains ChatGPT-mediated.
9. **M9 — MyAi development ecosystem:** parked exploration of a purpose-built development environment.

The Goal IDs and milestone mapping are in GOALS.md. The Task Line is in TASKS.md. G-03 / M2 remains active. G-16 is the approved next programme goal after G-03: an integrated test app with basic working versions of all major features. The G-03 acceptance boundary was approved on 15 December 2026: Foundation Test Beta (verified Orientation, Memory, Diagnostics and Speech); genuine AI conversation/offline Brain is not required for G-03 acceptance. T-003 has defined the detailed checklist in [BETA_ACCEPTANCE.md](BETA_ACCEPTANCE.md). Beta acceptance requires evidence appropriate to the approved scope; a successful build or installation alone is insufficient. Physical-device testing must not be claimed without evidence.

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

1. **Complete:** Complete the MyAi 2.0 Records Foundation.
2. **Current primary goal:** Build a working, installable and testable MyAi 2.0 beta app.
3. **After a working beta:** Continue necessary architecture refinement and create/update the live Source Code Map where useful for continued development.
4. **Then:** Continue broader MyAi 2.0 development and the retained product milestones.

The user explicitly changed the priority to a working test beta app on 14 December 2026. The former architecture/source-design completion and Source Code Map are no longer gates before implementation. Retain their decisions and useful work; complete only what is needed for the beta. The seven product milestones and deferred future main goals remain retained unless explicitly changed.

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


## 16. Interactive Goal Selection Centre and automatic command recommendation — approved 14 December 2026
The /goal workflow is an interactive Goal Selection Centre, styled consistently with the /c Command Centre. It displays the overall vision, milestones and all retained goals with evidence-based status, and provides a selectable button for each goal (ID, title and status). The user can select which goal should be the working priority going forward.

A selection authorises reassessment of the Task Line: reorder and revise tasks, dependencies and priorities to serve the selected goal while considering the full Goal Line and future-readiness rule. Preserve task history; mark obsolete tasks superseded rather than deleting them. Do not silently rewrite goals, infer completion, or implement deferred capabilities simply because a goal is selected. Until the user selects another goal, G-03 / M2 remains the current priority.

After selection and Task Line reassessment, automatically recommend the most useful next command based on the selected goal, ordered tasks, blockers and evidence. Recommendation is not execution; do not run a command or imply work has started without the user's instruction. /task/priority displays the ordered task plan without execution. /task/priority/continue is the explicit instruction to start the highest-priority approved task and continue until a genuine blocker or required user input. The automatic recommendation behaviour is not a separate /nextcmd command; that name remains unapproved. See COMMANDS.md, GOALS.md, TASKS.md and DECISIONS.md.


## 17. G-13 — ChatGPT capability, understanding and training — approved 14 December 2026
New milestone M10 and goal G-13 approved. Purpose: review ChatGPT as the MyAi development partner and improve how it handles the user's requests through learning, teaching and workflow training.

Requirements: maintain an accurate capability/limitations guide; explain meaningful actions in plain language, including actual tools/functions used, affected files/systems, what changed, approval boundaries and verification; distinguish intended, attempted, completed and verified work; review errors, omissions, unnecessary work and continuity failures; improve project-specific instructions, command workflows and test cases using explicit feedback and approved decisions.

Boundaries: this improves the project-specific workflow but cannot directly retrain OpenAI's underlying model, change model weights, expose hidden chain-of-thought/private system internals, guarantee perfect future behaviour or perform background work. Do not claim tool use or verification that did not occur.

G-13 is approved but not automatically the active priority. G-03 / M2 remains active until the user selects another goal. Supporting tasks T-020 to T-024 are recorded in TASKS.md. The /chatgpt review workflow is recorded in COMMANDS.md.


## Additional goal G-14 — old-version appearance (15 December 2026)
The user clarified that the appearance for G-14 is taken from the old MYAI version. The goal is to transfer/recreate that existing appearance as a visual layer in the current Beta 2.0 app, not invent a new design. Preserve existing Beta 2.0 code, modules, functionality, chat input and full-screen improvements. The skin work was created in a rapid design exercise of approximately 10 minutes; this timing is historical context, not a redesign requirement. Use the old version as the visual reference. G-14 remains additional; all existing goals and G-03 priority remain unchanged.

## 18. Temporary goal G-15 — one-tap automated Quick Test (15 December 2026)
The user requested a temporary quick-test objective with an approximately 15-minute delivery target and a temporary button inside the Android app. The button should run safe automated runtime checks in one tap and show pass/fail/skip results, reducing reliance on manual testing. Reuse the existing diagnostics capability where practical. Do not expose private conversation content or perform destructive checks. The in-app button cannot run Gradle/JUnit build-time tests; GitHub Actions remains responsible for unit tests and APK builds. The 15-minute target is an aim, not a guarantee of complete validation. G-15 supports G-03 and does not replace G-03, G-14 or other goals. Task T-027 tracks implementation and verification.



## Future development ideas register — 15 December 2026

A dedicated `FUTURE_DEVELOPMENT_IDEAS.md` register has been created. It preserves the proposed reusable MYAI in-app automated test engine, five test groups (app health, module, integration, functionality/regression, performance/stability), Quick Test/Full Test/Individual Test/Test History interfaces, PASS/FAIL/SKIP reporting, privacy and non-destructive safeguards, and the distinction between runtime checks and GitHub Actions/Gradle/JUnit or instrumentation tests. These are future ideas, not automatic implementation approval or active Task Line items. The temporary G-15 objective remains separately governed by its existing scope and priority.


## Approved G-15 integration — Quick Test results in the Data Report (15 December 2026)

The user clarified that the in-app Quick Test and existing Data Report must work together. The Quick Test button triggers safe runtime checks; their structured results flow into the existing Data Report builder. One combined report presents the existing app/device/module diagnostics alongside the latest Quick Test run timestamp, overall outcome, totals, per-check PASS/FAIL/WARN/SKIP status, duration where available and concise details. No separate Quick Test report destination is to be created. If no test has run, the report must state that; stale results must not appear as current. Preserve existing privacy boundaries and distinguish in-app runtime checks from CI/build-time, instrumentation and physical-device tests. This integration is included in G-15/T-027; broader future testing interfaces remain ideas only.


## 19. Next programme goal — G-16 integrated minimal-feature test app (approved 15 December 2026)
The user approved G-16 as the next goal to complete after the current G-03 foundation-beta goal. G-16 is to build one installable test app containing basic, genuinely exercisable versions of every major feature: Brain, Memory, Personality, Mood, Orientation/Identity, Body/UI, Speech, and Diagnostics/Recovery. The purpose is to test the features together as an integrated system before developing each to its full intended capability.

G-03 remains the active goal and must be completed first. G-16 is next in sequence; it does not cancel or replace G-03 or any existing goal. Each minimal feature requires a demonstrable behaviour and acceptance test; decorative/non-functional placeholders do not count. The integrated app is targeted at Samsung Galaxy A14 5G (4 GB RAM baseline). Automated tests, CI/build evidence and physical-device evidence must be reported separately. Define acceptance checks before implementation, reuse existing code, preserve behaviour and obtain separate approval for material architecture changes. Tasks T-029–T-031 track definition, implementation/integration and verification. No source-code change is authorised by this record alone.


## 16. Current-state reconciliation — 15 December 2026
T-001 reconciled the current programme authority across the Master Record, Recovery Guide, Source Inventory, Library Reconciliation, Timeline, Task Register and latest checkpoint. The earlier records-only/source-work stop instruction and old sequence placing the Source Code Map before the testable app are dated historical instructions superseded by the user's explicit 14 December 2026 change to G-03 / M2. Source inspection, focused implementation, builds, automated checks and beta preparation are in scope for G-03, subject to T-002 and the existing approval boundaries. G-03 remains active; G-16 is next after G-03. The current checkpoint is `CHECKPOINTS/2026-12-15-run191-continuation.md`.


## Approved merged five-goal development sequence — 15 December 2026
The user approved consolidating the discussed development steps into five non-duplicative goals: G-02 Source Code Map (existing, supporting/deferred); G-16 integrated minimal-feature test app (existing, next after G-03); G-17 System Management Foundation (new); G-18 controlled Update File System (new); and G-19 physical-phone message understanding and response with multi-turn context (new, extending G-10). G-03 remains active. The new goals do not change current priority or authorise implementation beyond existing approval boundaries. See GOALS.md, TASKS.md and DECISIONS.md.

## Interactive Roadmap Centre — `/r` (approved 15 December 2026)

The user approved a Roadmap Centre opened by `/r`, styled like the `/c` Command Centre. Its selectable sections are Overall Vision, Major Milestones, Goals, Tasks, Roadmap Suggestions and Notifications. Navigation is read/review only and cannot silently change priorities, approve proposals or begin implementation.

Notifications is a persistent in-project message board stored in `NOTIFICATIONS.md`. Messages have unique IDs, date, author, exact content, optional Roadmap reference and unread/read/archived status. The user may leave messages; assistant-authored messages require an explicit request. Preserve history, verify writes by read-back, and do not imply push delivery, external notification or background monitoring.

## Confirmed physical target baseline — 16 December 2026
The user explicitly confirmed that the physical target phone is a **Samsung Galaxy A14 4G**. Use a 4 GB RAM 4G baseline for G-03, G-16 and hardware-specific planning. The runtime identifier `SM-A145P` is consistent with the MediaTek Helio G80 4G family, but the exact regional suffix/storage configuration has not been independently confirmed. This supersedes the earlier 5G assumption for the current target; historical dated records remain historical. Physical-device acceptance remains outstanding. The preserved MYAI v0.2.2 Master records the approved initial local model target as Qwen2 1.5B Instruct GGUF Q3_K_M, CPU-only llama.cpp, 2,048-token context and four native threads. This supersedes the earlier generic 0.3B–0.6B assistant feasibility suggestion for the current Master-based build; do not silently change the approved model target. The exact model has not yet been loaded or benchmarked on the user's Galaxy A14 4G.


## Current build priority update — 16 December 2026
The user has explicitly required that the **next MyAi 2.0 APK include a genuinely working Brain**. This supersedes the earlier plan to make the next APK a Foundation-only build with genuine AI conversation deferred. Bring local Brain runtime/model integration and the approved conversation flow forward; retain Orientation, Memory, Diagnostics and Speech foundation requirements. A placeholder or canned response is not sufficient. Target remains Samsung Galaxy A14 4G (4 GB RAM baseline). Brain implementation and physical-device validation are still pending. The APK must not be built/provided until the user explicitly approves that build. See DECISIONS.md and T-039 in TASKS.md.


## Master build reference and Brain reconciliation — 16 December 2026
Permanent source reference: `PeareMichael/myai-growing-mind` / `myai-2.0-v0.2.2-master` (saved Build 4 snapshot commit `60e99d339afc9d6c603f8d24279606e62203bbc0`; current branch tip `8e1cd51f6c849fe95c8ebb3daed7ce9373eef878`). Active development branch: `myai-2.0-v0.2-foundation`, current inspected head `82e51218b6a0e399698f4f970c5b6f3affd9ee02`. The Master already contains the local Brain implementation (GGUF import/store/validation, Kotlin llama.cpp engine, C++ JNI runtime, ARM64 native build and chat integration). The next APK must reuse that implementation; do not rebuild it from scratch. Previous statements that no inference runtime existed came from inspecting the wrong repository and are superseded. Development branch has limited code deltas in MainActivity settings scrolling and ConversationCoordinator saved-record matching, with tests/docs changes. Exact-head CI run #679 passed, but no APK artifact was produced and physical model load/generation on Galaxy A14 4G remains unverified. See `CHECKPOINTS/2026-12-16-master-brain-reference-reconciliation.md`.


## Sketchware Pro implementation environment — approved 17 December 2026
The user has chosen Sketchware Pro as the environment in which the MYAI 2.0 Android application itself will be built. It is not merely an APK packaging/testing tool. ChatGPT will support architecture translation, code, implementation guidance and troubleshooting. GitHub remains authoritative for project records and preserved source/reference material; Termux is reserved for device-side work that cannot be handled through GitHub or Sketchware Pro.

The current Android Studio/Gradle Kotlin + Jetpack Compose source must not be assumed to import directly into Sketchware Pro. The transition requires a controlled source/feature inventory and compatibility map, followed by incremental port/rebuild while preserving the existing source/master unchanged. Product scope, Brain requirement, approved architecture and privacy/security boundaries, Samsung Galaxy A14 4G target, no-emulator rule, user-performed physical-device testing and explicit approval before building/providing an APK all remain in force. T-040 tracks this transition. This decision does not claim migration has begun or succeeded.



## Current programme priority — Goal 0 (17 December 2026)

The user has approved **G-00 — MYAI 2.0 Project Reorganisation** as the first programme goal and current active priority. Before continuing app construction, audit and organise the existing repositories, branches, records, source baselines, app features and dependencies; define a coherent Sketchware Pro-compatible project structure; map reusable versus port/rebuild-required components; and establish repeatable GitHub backup, versioning, recovery and verification workflows.

Preserve all existing repositories, source history, Master references, approved product requirements and user data. No destructive cleanup or replacement during the audit. Sketchware Pro remains the selected environment for constructing the Android app; GitHub remains authoritative for records and preserved source; ChatGPT supports design/implementation/troubleshooting; Termux is reserved for device-only tasks. Do not assume Android Studio/Compose import is supported. G-03 and all existing app requirements remain retained; G-03 is the next app-delivery priority after G-00 unless the user changes the sequence. G-00 approval does not claim that reorganisation or migration is complete.
