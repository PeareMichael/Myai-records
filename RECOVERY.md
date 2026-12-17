# MYAI 2.0 — RECOVERY GUIDE

## Start-up instructions
Treat this project as MyAi 2.0 by default. Read this guide, then read `MASTER_RECORD.md`, `GOALS.md`, `TASKS.md`, `DECISIONS.md`, `LIBRARY_RECONCILIATION.md`, `WORKSTREAMS.md`, `COMMANDS.md`, `TIMELINE.md`, `SOURCE_INVENTORY.md` and the latest checkpoint in `CHECKPOINTS/`.

## Authority
`PeareMichael/Myai-records` is the authoritative project-records repository. ChatGPT is the primary workspace. GitHub is the approved external exception for durable records, source hosting and approved release hosting.

## Current goal and milestone sequence
The overall vision is to build MyAi into a complete, independent, evolving AI system, with the Android app as its first home. The Goal Line has three levels: overall vision, major milestones and individual goals. Read GOALS.md for the authoritative full register.

Major milestones:
1. M1 — Records and development foundation (records foundation complete; Source Code Map is deferred supporting work).
2. **M2 — Working, testable Android app (current active milestone; G-03).**
3. M3 — Core intelligence and conversation (G-10, within broad continuation goal G-04).
4. M4 — Memory and learning (G-11).
5. M5 — Human-like evolving Personality (G-05).
6. M6 — Integrated MyAi system (G-12).
7. M7 — Security, privacy and resilience (G-06, G-07).
8. M8 — Secure connected operation (G-08).
9. M9 — MyAi development ecosystem (G-09, parked).
10. M10 — ChatGPT capability, understanding and training (G-13, approved supporting goal).

G-02 Source Code Map is deferred supporting work, not a prerequisite gate. G-03 remains the current active goal. The G-03 beta acceptance boundary is approved: Foundation Test Beta (Orientation, Memory, Diagnostics and Speech); genuine AI conversation/offline Brain is not required for G-03 acceptance. T-003 is completed; the detailed acceptance checklist is in BETA_ACCEPTANCE.md.

The user explicitly changed the immediate priority on 14 December 2026. Full architecture completion and the Source Code Map are no longer prerequisites to implementation. Preserve approved decisions and useful design work, but do only what is needed to deliver a practical beta. The older Goal Model is archived separately and must not be used. Pocket Dude remains paused unless the user explicitly says “carry on with Pocket Dude”.

## Current work boundary
Source inspection, application implementation, focused builds, automated checks and beta test preparation are now in scope. Prioritise the smallest coherent working app, preserve existing behaviour/data, avoid speculative features and verify every change. The user has confirmed the target device is Samsung Galaxy A14 4G (4 GB RAM baseline). Runtime identifier `SM-A145P` is consistent with the MediaTek Helio G80 4G variant; exact regional suffix/storage configuration remains unconfirmed. Hardware recommendations and T-007 must use the 4G baseline. A successful CI build is not proof of physical-device testing.

## Repository roles
- `Myai-records`: authoritative records.
- `MyAi-source-code`: Android source, architecture documentation and tests; source inspection and implementation are authorised within the current working-beta goal, subject to the current review and approval boundaries.
- `MyAi-2.0-beta`: tested beta releases and documentation; no APK published there.
- `myai-growing-mind`: preserved legacy repository; do not modify without explicit approval.

All three new repositories are public by user direction. Never store secrets or credentials.

## Recovery behaviour
Resume directly from the latest checkpoint, identify the current task and continue within its scope. Distinguish verified facts from plans and historical results. Verify every substantive GitHub write by fetching it back. If access fails, diagnose and ask only when user action or permission is genuinely required. ChatGPT cannot run background work between messages or after a chat closes.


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


## Latest source implementation checkpoint — 15 December 2026

The latest implementation checkpoint is `CHECKPOINTS/2026-12-16-priority-continue.md`. TEST history and DATA REPORT remain implemented; Home now has a chat-first local-only preview with explicit non-AI status wording. The approved slate/blue visual skin and acceptance checklist are documented in the source repository. Current-source unit tests and source compilation passed through run #69; run #71 also passed for the latest documentation commit. No debug APK was built or uploaded. Physical-device checks, audible TTS, screenshot comparison and exact target-model confirmation remain outstanding. G-03 is not complete.

T-007 offline Brain feasibility assessment is complete for the confirmed Galaxy A14 4G/4 GB baseline. Initial recommendation: a tiny 0.3B–0.6B quantised GGUF model, llama.cpp, CPU inference, 1,024–2,048-token context and short foreground sessions; 1B only as a later measured experiment. Current app source has no NDK/CMake/JNI or inference runtime, so native integration is a material future source change and has not been made. No on-device model benchmark exists. See `CHECKPOINTS/2026-12-16-galaxy-a14-4g-confirmation.md`.



## Latest priority change — Goal 0: MYAI 2.0 Project Reorganisation (17 December 2026)

The user has approved **G-00 / M0 — MYAI 2.0 Project Reorganisation** as the current active goal and first programme priority. Start with T-041 in TASKS.md. Audit existing repositories, branches, records, source baselines, features and dependencies; then establish clear repository roles, a safe project structure, a Sketchware compatibility map and repeatable GitHub backup/versioning/recovery/verification procedures. Preserve all source and history; do not perform destructive cleanup during the audit. G-03 and its requirements remain retained as the next app-delivery priority after G-00. See GOALS.md, TASKS.md and DECISIONS.md.
