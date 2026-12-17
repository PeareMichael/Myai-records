# MYAI 2.0 — RECOVERY GUIDE

## Start-up instructions
Treat this project as MyAi 2.0 by default. Read this guide, then read `MASTER_RECORD.md`, `GOALS.md`, `TASKS.md`, `G00_ISSUES_REGISTER.md`, `DECISIONS.md`, `LIBRARY_RECONCILIATION.md`, `WORKSTREAMS.md`, `COMMANDS.md`, `TIMELINE.md`, `SOURCE_INVENTORY.md` and the [latest G-00 foundation checkpoint](CHECKPOINTS/2026-12-17-G00-foundation-checkpoint.md), followed by any later checkpoint in `CHECKPOINTS/`.

## Authority
`PeareMichael/Myai-records` is the authoritative project-records repository. ChatGPT is the primary workspace. GitHub is the approved external exception for durable records, source hosting and approved release hosting.

## Current goal and milestone sequence — authority checked 17 December 2026

The overall vision and complete goal register are in GOALS.md. The current active goal is **G-00 / M0 — MYAI 2.0 Project Reorganisation**. Resume with T-041 and then continue through T-042, T-043 and T-044 in dependency order. T-041's feature/module inventory and repository/recovery workflow design have been created in the private source repository; remaining G-00 progress is tracked in TASKS.md and the latest TIMELINE.md entries.

G-00 must be completed before further app construction. It does not cancel app goals or product requirements. **G-03 remains the next app-delivery priority after G-00**, and the next APK must include a genuinely working Brain, reusing the preserved Master implementation. Do not build/provide an APK without explicit user approval.

Use the active goal and task status in GOALS.md and TASKS.md as current authority. The dated G-03-first, Foundation-only-next-APK and earlier goal-sequence sections later in this recovery file are historical snapshots; they must not override the 17 December G-00 priority or the 16 December Brain inclusion decision. The archived Goal Model must not be used. Pocket Dude remains paused unless the user explicitly says “carry on with Pocket Dude”.

## Current work boundary

- Use GitHub for repository inspection, source/record changes, branch comparisons, CI and durable checkpoints wherever possible.
- Sketchware Pro is the selected environment for constructing the Android application, but the existing Android Studio/Gradle Kotlin + Compose project is not assumed to import directly. Migration is not yet verified.
- ChatGPT supports planning, code/architecture translation, implementation guidance, troubleshooting and verification.
- Termux is reserved for device-local tasks that cannot be performed through GitHub or Sketchware Pro.
- Preserve all source, history, Master references, approved decisions and user data. No destructive cleanup or source replacement during G-00.
- The confirmed physical target is Samsung Galaxy A14 4G, 4 GB RAM baseline. No emulator testing. Physical-device testing is performed by the user; do not claim it has happened without evidence.
- Source inspection, automated tests, CI builds, APK installation and runtime/model behaviour are separate evidence levels.
- Ask only for genuine decisions, permissions, required physical-device actions, essential missing information or hard capability limits. Continue safe work automatically when possible.

## Repository roles

- `PeareMichael/Myai-records`: authoritative programme records, goals, tasks, decisions, timeline, checkpoints and recovery.
- `PeareMichael/myai-growing-mind`: private current development source and preserved Android implementation history. Work on `myai-2.0-v0.2-foundation`; preserve Master and known-good Alpha V0.00 reference branches.
- `PeareMichael/MyAi-source-code`: public source publication/mirror candidate, currently an earlier/incomplete snapshot relative to the private development branch.
- `PeareMichael/MyAi-2.0-beta`: release destination candidate; no release artifact was evidenced in its inspected root.
- Sketchware project exports belong in a separate project area after compatibility proof and approved migration planning.

## Recovery behaviour

Resume directly from the latest verified checkpoint and current Task Line. Inspect live GitHub state before repeating any action. Read back every substantive record/source write. Distinguish current facts from historical snapshots and proposals. If one action is blocked, continue independent safe work. ChatGPT cannot run background work between messages or after a chat closes.

## Latest approved workflow update — Interactive Goal Selection Centre (14 December 2026)
- The /goal workflow is an interactive selector styled like /c, showing the overall vision, milestones and all goal IDs with evidence-based status and selectable goal buttons.
- The user may select a goal to set the working priority. After selection, reassess and reorder the Task Line, dependencies and future-readiness foundations; preserve task history and mark obsolete tasks superseded.
- Then automatically recommend the most useful next command based on the selected goal, task order, blockers and evidence. Recommendation is not execution; wait for the user's command.
- G-03 / M2 remains the current priority until the user selects another goal.
- /task/priority is review-only. /task/priority/continue is the explicit task-execution instruction. /nextcmd is not an approved command.
- This workflow is recorded in GOALS.md, TASKS.md, DECISIONS.md, TIMELINE.md, MASTER_RECORD.md and COMMANDS.md. Verify these records on resume before continuing.


## Latest approved programme goal — G-13 (14 December 2026)
G-13 — ChatGPT capability, understanding and training — is approved under new milestone M10. It aims to review ChatGPT as the MyAi development partner and improve the project-specific workflow through clear explanations, capability/limitations documentation, actual tool/action transparency, approval boundaries, verification, teaching, feedback and repeatable performance reviews.

This does not retrain OpenAI's underlying GPT model or change model weights, expose hidden chain-of-thought/private system internals, or enable background work. G-13 is not the active goal automatically: G-03 / M2 remains active until the user selects another goal.

Supporting tasks T-020 to T-024 are in TASKS.md. /chatgpt review is the review workflow; see COMMANDS.md. On resume, verify these records and maintain transparent reporting of intended, attempted, completed and verified work.


## Latest auto/speed/focus checkpoint — 15 December 2026
The latest continuation checkpoint is `CHECKPOINTS/2026-12-16-priority-continue.md`. Current `MyAi-source-code` main HEAD is `c5249611f4250b06ad94dcdcfe9cdba828577301`; the current app code through `e33dc98d7a28d24ef651e9168fdd6e7012e7b771` passed Android unit tests and `compileDebugKotlin` in run #69 (ID `49931537853`), and the latest workflow run #71 (ID `49931661617`) passed for the documentation-only checkpoint commit. The current workflow does not package an APK; no APK was built or uploaded in this continuation. Emulator and physical-device testing were not performed. T-004 has the user's Galaxy A14 4G confirmation; physical-device testing remains pending.

## Latest saved session state — 15 December 2026
The latest G-13 checkpoint is `CHECKPOINTS/2026-12-15-command-directory-implementation.md`; specialist operational baselines are recorded separately for SYS, ADM, TST and ARC. G-03 / M2 remains active; G-16 is next after G-03. The Foundation Test Beta acceptance boundary is approved and recorded in BETA_ACCEPTANCE.md. T-005's latest automated evidence is run #191: unit tests, debug APK build and artifact upload passed for commit `7772c0d1fb83ad9210329ce86eafafbc273bdd16`; emulator tests were skipped as instructed. T-004 remains awaiting user physical-device testing; the user previously downloaded run #184, while the newer run #191 artifact has not been confirmed downloaded. L3 was deactivated by the user on 15 December 2026 using `/l3 deactive`; do not run L3 coordination or L3-specific workflows unless explicitly reactivated. Preserve historical L3-G01 evidence at 4/5 (80%); L3-C04 remains unverified. T-035 (G-13) is in progress: SFD is user-confirmed finished and COORD, ARC, TST, ADM and SYS operational baselines are complete; the 56-command `/c` directory is rendered and structurally verified; client-level button click round-trip is not independently simulatable by the assistant.

## Conversation and assistant-behaviour continuity — 15 December 2026
On every resume, recover meaningful conversation state as well as project state. The latest checkpoint records user instructions, corrections, decisions, preferences, current discussion point, assistant-behaviour feedback, active modes, task progress/evidence, repository changes, blockers and the exact next safe action. Important user statement preserved: “Wait we need to tlk firist” means stop execution and talk first; a later explicit stop also overrides a previous continue command. Do not resume implementation merely because a prior execution command remains in the checkpoint.

The user wants a one-tap CONTINUE handoff broadly across meaningful MyAi workflows. At safe stopping points, show an in-message button submitting the exact full continuation command for that workflow in the same conversation, provided authorised work remains and no essential user input is needed. On re-entry, recover this checkpoint, inspect current live state and avoid repeating completed side effects. Never use the button to bypass a decision, approval, permission or physical-device action. Explain blockers instead. This is a user-triggered new turn, not background execution or a native pop-up. See the latest checkpoint and COMMANDS.md for the full behaviour contract.


## Current goal sequence — 15 December 2026
G-03 / M2 remains the active goal: deliver the foundation test beta. G-16 is the approved next goal after G-03: an integrated test app with basic working versions of all major features. See `GOALS.md` for the full Goal Line and `TASKS.md` for the task dependencies. The old Goal 2 Source Code Map and the earlier records-only/source-work stop boundary are superseded as prerequisites by the user's 14 December 2026 working-beta priority change. Source inspection and implementation are authorised within G-03 and its approval boundaries. Do not use the archived Goal Model.


## Approved merged five-goal development sequence — 15 December 2026
The consolidated sequence is G-02 Source Code Map (supporting/deferred), G-16 integrated minimal-feature test app (next after G-03), G-17 System Management Foundation, G-18 controlled Update File System, and G-19 physical-phone message understanding/response with multi-turn context (extends G-10). G-03 remains the active goal. Consult GOALS.md and TASKS.md for definitions and dependencies. Do not promote G-02 over the current focus or claim G-19 complete without physical evidence on the confirmed target phone; the user has confirmed Galaxy A14 4G; physical-device verification remains outstanding.


## Latest verified continuation — 15 December 2026
The previous run #191 continuation handover is a historical pre-completion snapshot. Its statement that run #191 was pending is superseded by `CHECKPOINTS/2026-12-15-tst-evidence-assessment.md`: run #191 succeeded for unit tests, debug APK build and artifact upload; emulator instrumentation was skipped as instructed. The user-confirmed download remains run #184; run #191 is the newer available artifact and download/install has not been confirmed. Do not repeat the CI poll or claim device acceptance. Continue from the latest specialist checkpoint and current Task Line.

## 15 December 2026 — /auto command and stop-and-continue rule
The user instructed ChatGPT to save the changes made to MYAI so they are not lost. Registered the approved global `/auto` command in `COMMANDS.md`. `/auto` applies to the current task/workflow generally, not only the active MYAI goal; it continues safe approved work, uses sensible defaults for routine choices, troubleshoots and verifies, and asks only for genuinely essential user input/approval/permissions or physical-device actions. It must recover the latest checkpoint and inspect live state before resuming, and must not duplicate completed work or side effects.

**User's latest addition to point 6:** whenever the assistant has to stop while approved work remains unfinished, it must explicitly tell the user it has stopped and why, save a complete checkpoint, and show a prominent one-tap **CONTINUE** button that submits `/auto` as a new user message in the same conversation. On re-entry, recover the checkpoint and continue safely. The button must not bypass essential input/approval or create a pointless loop. An explicit user stop or talk-first instruction remains controlling. This is a new-turn handoff, not background execution; it cannot recover a hard platform termination before a response is rendered.

The command is now registered and should appear automatically in the full `/c` Command Directory. The next work session should resume the latest active MYAI development checkpoint and inspect live GitHub/CI state before continuing; do not infer current source-build status from older checkpoints.


## Latest execution instruction — full-speed until the full app goal is achieved (15 December 2026)

The user explicitly directed full-speed execution of everything until the complete MYAI 2.0 application goal is achieved. Treat T-038 as the full-app delivery objective and follow G-03 → G-16 → T-038 without unnecessary pauses. Continue ordinary authorised implementation, builds, automated tests, safe fixes and verification without waiting for routine prompts. When a single item is blocked, advance independent work. Ask only for genuine decisions/approvals, physical-device actions, essential missing information, access/permission or hard safety/technical limits. No emulator testing. Ask after each major change whether the user wants a debug APK; do not build/provide one unless explicitly approved. Keep security-sensitive approvals and all existing boundaries intact. Full completion requires integrated evidence for the complete scope, not just CI success or G-16.


## Historical source implementation checkpoint — superseded 17 December 2026

This dated section is retained as historical context only. Its source repository/commit and statements that no NDK/CMake/JNI Brain runtime existed are superseded by the live private-source audit and the 16 December Master Brain reconciliation. The current source inventory is `docs/G00_FEATURE_MODULE_INVENTORY.md` in `PeareMichael/myai-growing-mind`; it confirms Kotlin/Compose, CMake/JNI and llama.cpp integration are present in the active development branch. Actual target-model load/inference and physical-device behaviour remain unverified. Do not use this historical section as current source authority.



## Latest priority change — Goal 0: MYAI 2.0 Project Reorganisation (17 December 2026)

The user has approved **G-00 / M0 — MYAI 2.0 Project Reorganisation** as the current active goal and first programme priority. Start with T-041 in TASKS.md. Audit existing repositories, branches, records, source baselines, features and dependencies; then establish clear repository roles, a safe project structure, a Sketchware compatibility map and repeatable GitHub backup/versioning/recovery/verification procedures. Preserve all source and history; do not perform destructive cleanup during the audit. G-03 and its requirements remain retained as the next app-delivery priority after G-00. See GOALS.md, TASKS.md and DECISIONS.md.
