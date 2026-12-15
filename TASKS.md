# MYAI 2.0 — PERMANENT TASK REGISTER

Last reviewed: 15 December 2026 — T-001 records reconciliation completed; G-03/G-16 sequencing aligned

This is the assistant-maintained execution roadmap for the user-owned Goal Line and major milestone roadmap in [GOALS.md](GOALS.md). It shows how to reach each goal through practical tasks, dependencies, priorities and acceptance evidence. Whenever the user changes a goal or milestone, reassess and update this Task Line before continuing. Keep tasks linked to Goal IDs and milestone IDs; do not preserve obsolete work as active. Tasks remain visible until verified complete, explicitly cancelled, or superseded. Do not mark proposals or decisions approved merely because they appear here.

## Current goal being advanced

**M2 / G-03 — Get the MyAi 2.0 app testable: build a working, installable and testable beta app.** See [GOALS.md](GOALS.md) for the full user-owned Goal Line and major milestones.

The current G-03 scope remains the foundation test beta and its acceptance criteria must be recorded before beta acceptance. The user has approved G-16 as the next programme goal after G-03: an integrated test app with basic working versions of every major feature. G-16 does not replace the current G-03 work. T-002 is the next required user decision; T-005 can continue within its approved scope while that decision is pending.

## Priority 1 — Programme baseline and scope

| ID | Task | Goal | Status | Remaining work / acceptance evidence |
|---|---|---|---|---|
| T-001 | Reconcile current programme records so Master Record, Recovery, Source Inventory, Library Reconciliation, Timeline and latest checkpoint agree with the active working-beta priority. Preserve historical decisions and label superseded instructions; do not erase history. | G-03 | In progress | Read-only audit completed 15 Dec 2026; conflicts identified between current G-03 working-beta authority and older dated records-only instructions/goal sequence. Reconcile current-state wording, clearly label superseded historical instructions, update latest checkpoint pointers, retain history, then fetch every changed record back and verify consistency. See CHECKPOINTS/2026-12-15-session-stop-save.md. |
| T-002 | Decide and record the acceptance-level distinction between a **Foundation test beta** (installable foundation with verified Orientation, Memory, Diagnostics and Speech) and **MyAi Beta 1** (a functioning assistant with genuine offline AI conversation and the agreed broader capabilities). | G-03 | Awaiting user decision | Obtain explicit user agreement or revised direction; then update Decision Register, Master Record and acceptance checklist. |
| T-003 | Define the minimum acceptance scope and release criteria for the next testable beta, based on existing implementation and the user's decision in T-002. | G-03 | Blocked by T-002 | Produce a concise, testable feature checklist; distinguish implemented, incomplete and future capabilities. |

## Priority 1 — Temporary one-tap automated quick test (G-15)

This is a temporary short-term objective supporting G-03. It does not replace the main G-03 goal or the additional G-14 appearance goal. The requested 15-minute target is an aim for a rapid first implementation, not a guarantee of complete app validation.

| ID | Task | Goal | Status | Remaining work / acceptance evidence |
|---|---|---|---|---|
| T-027 | Add a temporary in-app **Quick Test** button integrated with the existing Data Report. | G-15, G-03 | Pending | Inspect existing diagnostics/report builder and UI; implement a one-tap safe runtime test flow. Pass structured per-check results into the existing Data Report so one combined report contains app/device/module diagnostics plus Quick Test timestamp, overall outcome, PASS/FAIL/WARN/SKIP per check, duration where available and concise details. Do not create a separate report destination or expose private conversation/Memory content. Avoid destructive writes; use isolated temporary test data. Clearly distinguish in-app runtime checks from GitHub Actions Gradle/JUnit, instrumentation and physical-device tests. If no test has run, report that clearly and never display stale results as current. Verify the combined report, export/share flow and regression behaviour. Remove or retain the temporary button only after user review. |

## Priority 2 — Transfer the old MYAI appearance into the testable app

These additional G-14 tasks directly support the user's desired testable app outcome. They do not change the active programme goal G-03 or replace any existing goals.

| ID | Task | Goal | Status | Remaining work / acceptance evidence |
|---|---|---|---|---|
| T-025 | Transfer/recreate the old MYAI version's existing appearance in the current MyAi 2.0 app as a visual layer, without replacing or regressing existing functionality. | G-14 | Pending | Locate the old-version appearance reference/source, inspect current UI implementation, reproduce the old appearance faithfully; preserve modules, chat input and full-screen improvements; build and test visual/function regression. |
| T-026 | Define acceptance criteria for G-14's testable app using the old-version appearance. | G-14 | Pending | Locate/inspect the old-version appearance reference and current Beta 2.0 implementation; list visual-fidelity checks, preserved functional checks, build/install evidence and Galaxy A14 physical-device checks. This task is additional and does not replace G-03 tasks. |

## Priority 2 — Programme baseline and scope

| ID | Task | Goal | Status | Remaining work / acceptance evidence |
|---|---|---|---|---|
| T-004 | Prepare and carry out a manual physical-device smoke test on the Samsung Galaxy A14 5G (4 GB RAM). | G-03 | Pending | Install the identified APK; test install/launch, navigation, Orientation, Memory persistence and corruption handling, Speech, Diagnostics export and offline behaviour. Record device, APK/commit and results. |
| T-005 | Review and fill the important automated-test gaps in Speech lifecycle/error handling, Diagnostics privacy and report accuracy, Orientation persistence, app lifecycle/recovery and end-to-end behaviour. | G-03 | In progress | Extracted five-answer first-save persistence into OrientationStore and added four regression tests covering defaults, restoration/malformed fallback, trimming/five-answer persistence and overwrite protection; CI run #11 passed. Hardened AppEventLogger so new event values and legacy persisted entries reject free text/overlong values, with regression tests. Hardened SpeechController to reject blank/unready requests, report TTS errors and reset status on completion; extracted SpeechRequestPolicy with four unit tests for readiness, blank input, valid text and 3,000-character bounds. The initial CI run #18 failed on a legacy event-log fixture; corrected its line breaks in commit 48eef8161129dadc80745ac8311846713342ad38. CI run #19 for that latest commit passed Android unit tests, debug APK build and artifact upload. Added a safe bounded crash-report reader so missing/unreadable crash files cannot prevent diagnostics export, with tests for missing files, character limits and unreadable paths. Commits 363eb478ea3db43902aa816320258d01dce9b637, 262dd8ff69b2b30dba74320be82d9f7abbddba61 and c269cec6a5918714c385d96e0a94d1f76b7b25ad; CI run #23 completed successfully for commit c269cec6a5918714c385d96e0a94d1f76b7b25ad; Android unit tests, debug APK build and artifact upload passed. Speech lifecycle was subsequently extracted into an Android-independent state machine with five regression tests covering initialisation, start/completion, error, failed initialisation and shutdown/late callbacks (commits a28f02f95fb3ea7f05b40f065ac05a84b06a19f9, 906979092ff468d1a4056f6824b266c00e0c52d7 and 35cf16cb4fb14b579ef95051645b11d21bf05f3f). Additional event-log hardening now re-sanitises persisted entries before every rewrite, with a regression test for disk contents changed after logger initialisation (commits 60ff0f22f143a37e4074109e2ebbf0b44b18aced, 58dceb43cb1fc500f05789f16ad4862681795d7e and fixture correction d73d74674bc6a7b7ba4ce8203fe72232d34034b5). CI run #28 failed on the legacy fixture's newline escaping; the fixture was corrected in commit d73d74674bc6a7b7ba4ce8203fe72232d34034b5. CI run #29 (ID 49434338582) completed successfully for that latest commit: all 46 Android unit tests passed, debug APK build passed and artifact upload passed. The DiagnosticsReportBuilder fields and privacy disclosure were manually checked against the current implementation and manifest; no mismatch was found. Remaining: add deterministic automated coverage for the report builder's field/privacy contract where it can be tested without an Android runtime. Physical TTS engine behaviour remains a separate T-004 device check. |
| T-006 | Review diagnostics edge cases, including malformed-memory reporting and crash-handler lifecycle/re-registration behaviour. | G-03 | Completed (CI verified) | Commit 97a36bc2c873116e5a84727739d791e237636053; regression tests, Android unit tests, debug APK build and artifact upload all passed in GitHub Actions run #7. Physical-device behaviour remains covered separately by T-004. |

## Priority 5 — Define the minimum working Brain

| ID | Task | Goal | Status | Remaining work / acceptance evidence |
|---|---|---|---|---|
| T-007 | Evaluate a practical offline Brain approach for the Galaxy A14 5G 4 GB RAM baseline. | G-03, G-10 | Pending | Compare feasible local runtime/model sizes, RAM/storage use, response speed, licensing/packaging constraints and integration effort; recommend a realistic option with evidence. |
| T-008 | Specify the minimum end-to-end assistant conversation flow. | G-03, G-10 | Pending | Define text input, Brain response, controlled Memory retrieval/persistence and speech output; distinguish implemented wiring from design-only items. |

## Priority 6 — Essential architecture and beta release controls

| ID | Task | Goal | Status | Remaining work / acceptance evidence |
|---|---|---|---|---|
| T-009 | Resolve only architecture boundaries that materially affect safe beta implementation: protected Identity, Brain permissions, Memory ownership and module communication. | G-03 | Pending | Reuse approved architecture decisions; identify genuine open blockers and obtain user approval for new decisions. Do not make full architecture paperwork a prerequisite. |
| T-028 | Use `/architecture` to assess and maintain the practical modular architecture plan needed for the approved MYAI 2.0 development scope. | G-03 | Pending | Inspect the live source and approved architecture records; map the central Core, functional module packages, responsibilities, shared contracts, dependencies, incremental integration order and relevant tests. Reuse suitable code and preserve behaviour. Keep this limited to architecture work that materially supports the working beta; it is not a full-design or Source Code Map prerequisite and must not override T-002's unresolved beta-scope decision. Do not implement source changes or introduce separate Gradle modules, migrations or unapproved technologies/design decisions merely by invoking `/architecture`. Record proposals/open questions distinctly and obtain approval for material new decisions. |
| T-010 | Establish the beta release and evidence process across the source and beta repositories. | G-03 | Pending | Publish only a verified candidate; include APK, source commit, build/test evidence, installation steps and known limitations. Keep CI and physical-device evidence separate. |



## G-13 / M10 — ChatGPT capability, understanding and training

These tasks improve the ChatGPT-based development partnership. They do not retrain the underlying GPT model and do not displace G-03 unless the user selects G-13 through the Goal Selection Centre.

| ID | Task | Goal | Status | Remaining work / acceptance evidence |
|---|---|---|---|---|
| T-020 | Create a practical ChatGPT capability and limitations guide for the MyAi workspace. | G-13 | Approved; pending | Explain supported capabilities, available tools, connected-service dependencies, file/GitHub access, code/build/test support, user actions required and hard limits. Verify against current capabilities and date the guide. |
| T-021 | Define an action-transparency protocol for ChatGPT responses. | G-13 | Approved; pending | For meaningful work, report intended action, actual tool/function use, systems/files affected, changes made, approval points, verification and uncertainty. Distinguish read, draft, write, build, test, device verification and release. |
| T-022 | Establish a repeatable ChatGPT performance review and improvement cycle. | G-13 | Approved; pending | Review representative tasks against user instructions; record errors, omissions, wasted steps and continuity issues; propose improvements, obtain approval where needed, update instructions and retest. |
| T-023 | Create a teach-and-train workflow for MyAi-specific ChatGPT collaboration. | G-13 | Approved; pending | Explain commands and workflows practically; turn explicit feedback and approved decisions into durable instructions, checklists and test cases. Never claim to retrain the underlying GPT model. |
| T-024 | Add and verify a ChatGPT review command/workflow. | G-13 | Approved; pending | /chatgpt review explains how a specified task was handled, actual tools/functions used, changes, omissions, approval boundaries, verification and limitations; identifies improvements and recommends the next command. |

G-13 is approved but does not automatically become the active development priority. Revisit it when selected through the Goal Selection Centre or when the user explicitly asks for a ChatGPT review. Lightweight transparency practices may be applied immediately without falsely marking G-13 complete or displacing G-03.

## Future capability tasks — retain, do not treat as current blockers

| ID | Task | Related goal | Status |
|---|---|---|---|
| T-011 | Complete a fresh live Source Code Map and broader architecture refinement when a working beta exists or a concrete blocker requires it. | G-02 | Deferred |
| T-012 | Gradually modularise the app where justified by concrete integration or maintenance needs. | G-04 | Deferred |
| T-013 | Implement the approved human-like evolving Personality direction, including bounded internal drives, emotional memory and personality consistency, with safeguards and evaluation. | G-05 / M5 | Deferred; design direction approved, implementation not yet authorised |
| T-014 | Design and implement data protection, encryption, backup and recovery under a separately reviewed and approved plan. | G-06 / M7 | Deferred; no current data encryption or migration authorised |
| T-015 | Design a secure controlled patch/update manager. | G-07 / M7 | Deferred; plan only |
| T-016 | Enable secure direct report/update communication through a cloud or internet service, replacing manual transfer only after review and approval. | G-08 / M8 | Deferred |
| T-017 | Explore a purpose-built MyAi Development Environment. | G-09 / M9 | Parked |
| T-018 | Design and implement the controlled Learning System, including permitted inputs, provenance, user controls, feedback handling and safeguards against unsupported or unauthorised learning. | G-11 / M4 | Deferred | Define the learning model and acceptance tests when M4 is scheduled; learning must not silently rewrite protected Identity or convert Imagination into Fact. |
| T-019 | Integrate Brain, Memory, Identity, Personality, Learning and supporting modules into one coherent MyAi operating system. | G-12 / M6 | Deferred | Define module contracts, permissions, lifecycle, continuity and end-to-end acceptance evidence when M6 is scheduled.

## Task-line rules

- This register is subordinate to the user-owned [GOALS.md](GOALS.md) Goal Line. Every task must support a current goal and its major milestone, or be explicitly marked deferred/parked against a future goal.
- When the Goal Line changes, re-map affected tasks and revise priorities, dependencies and acceptance criteria before continuing. Mark tasks that no longer serve a goal as superseded; do not silently delete history.

- `/task` reads this register and reports every incomplete, blocked, deferred, awaiting-decision and unverified task relevant to the requested scope.
- `/goal` reads the authoritative goal records and reports progress with evidence; it does not infer completion from task descriptions.
- When the user selects a goal as the priority through `/goal`, treat that as an explicit priority-setting decision. Reassess all active and deferred tasks against the selected goal, the overall Goal Line and future-readiness rule; reorder or add tasks as needed, identify blockers, and mark tasks that no longer serve the priority as superseded while preserving history. Keep every active task mapped to an approved goal. Then automatically recommend the most useful next command. The recommendation must not execute work.
- The automatic command recommendation should use the current goal, Task Line, blockers and available evidence. In particular, `/task/priority` displays the ordered task list without starting work; `/task/priority/continue` is the explicit command to start the highest-priority approved task and continue until a genuine blocker or user decision. Do not treat the previously proposed `/nextcmd` as an active command unless the user separately approves it.
- `/priority` and `/task/priority` correlate the goal line with this task line. They must not create a second competing task list.
- A task is complete only when its stated acceptance evidence has been checked. A GitHub commit alone is not proof that the resulting behaviour works.
- Preserve task IDs when updating status. Add new tasks here rather than creating parallel lists in checkpoints or chat.
- Record approved decisions in DECISIONS.md and update the relevant goal/task records. A task asking for a decision remains open until the user explicitly decides.


## Next-goal execution and future-readiness rule

The Task Line must concentrate on the **next active goal** in the Goal Line. Do not create a broad parallel task programme for every future goal.

Before choosing or implementing a task, consider later goals and the finished-app end reference. Establish an early foundation only when it has a clear practical benefit, such as avoiding redesign, reducing duplicated work, preserving performance on the target device, or making a later capability materially easier to add.

For each task:
- Identify the next goal and milestone it directly advances.
- Note any future goal it deliberately prepares for, and why that preparation is useful.
- Keep future preparation proportionate; do not implement future features prematurely.
- Prefer the smallest useful foundation that preserves a sensible route to later capabilities.
- Reassess the next goal after it is achieved, then derive the next focused Task Line from the current Goal Line.

This rule governs task selection and sequencing; it does not change the user's ownership of the Goal Line or approve implementation of deferred capabilities.

## Active workflow configuration and L3-aware prioritisation — approved 15 December 2026

- The Task Line remains the single authoritative execution roadmap; do not create a parallel L3 task list.
- /priority must read the Goal Line and current Task Line, then account for all separately activated workflow configurations when reassessing priorities.
- When /l3 is active, prioritise ready work that can be completed directly through authorised GitHub access without routine file transfers. Respect repository roles, write permissions, approval boundaries, read-back verification and durable-output requirements.
- Keep physical-device installation, interaction and testing tasks visible, but classify them as awaiting user/device action when they cannot be performed through GitHub. Do not claim they are complete or silently discard them.
- Retain tasks that are incompatible with the currently active L3 mode as deferred/awaiting a different mode or required user action, with their goal links and task IDs preserved. L3 changes the practical execution route and ordering, not the overall Goal Line or approved scope.
- Reorder or revise existing tasks only where the active configuration materially changes readiness, dependencies or the fastest safe route. Preserve task history and acceptance evidence. /priority is review/reprioritisation only and must not execute tasks.
- /task, /sfd and /l3 remain separate, independently selectable commands in /c; do not combine them into a long command.


## Independent supporting goal — L3-G01

**L3-G01 — Establish Xperia L3 as a reliable GitHub-only MyAi development control centre.**

This is a separate, lightweight supporting workstream. It is not part of G-03's critical path and must not delay or reorder the main MyAi Task Line. Track its five acceptance checks separately; do not duplicate or move existing programme tasks.

| L3 check | Acceptance evidence | Status | Weight |
|---|---|---|---:|
| L3-C01 Repository access | Successful read/inspection of authorised MyAi repositories through connected GitHub access. | Verified | 20% |
| L3-C02 Approved GitHub changes | A user-approved change safely applied to the intended repository/branch. | Verified | 20% |
| L3-C03 Commit and read-back verification | A durable change committed and fetched back; content verified against intended result. | Verified | 20% |
| L3-C04 Build/test output access | Required build/test outputs retained and retrievable through GitHub repository or release. | Unverified | 20% |
| L3-C05 Physical-device handoff handling | Device-dependent work accurately labelled awaiting user action; no unsupported claim of remote device testing. | Verified | 20% |

**Headline progress:** 4/5 verified checks = 80%. L3-C04 remains unverified until required build/test outputs are retained and retrievable from a durable GitHub repository location or Release. See `L3_PROGRESS.md` for evidence. This supporting register does not replace the single programme Task Line.



## Next programme goal — G-16: integrated minimal-feature test app (after G-03)

G-16 is approved as the next goal to complete once the current G-03 foundation beta is accepted. The purpose is to get a small but genuinely exercisable baseline of every major MyAi feature into one installable app, so integration and end-to-end behaviour can be tested before individual features are fully developed. This is a staged prototype, not a full-featured release. G-03 remains the active goal until completed.

| ID | Task | Goal | Status | Remaining work / acceptance evidence |
|---|---|---|---|---|
| T-029 | Define the minimal-feature inventory and acceptance checks for the G-16 all-features test app. | G-16 | Pending — next after G-03 | Inspect the current source and map the smallest genuinely working baseline for Brain, Memory, Personality, Mood, Orientation/Identity, Body/UI, Speech, and Diagnostics/Recovery. For each, define a demonstrable user-visible behaviour, dependencies, safe boundaries and test evidence. Identify temporary/mock constraints explicitly; a non-exercisable placeholder does not count. |
| T-030 | Build and integrate the minimal-feature test app. | G-16 | Pending — after T-029 and G-03 | Reuse existing modules and preserve behaviour. Implement only the agreed minimum missing functionality, integrate all feature baselines in the existing single app/central-Core architecture, then build and test the integrated app. No new Gradle modules, migrations, new technologies or material architecture changes without explicit approval. |
| T-031 | Verify the integrated G-16 test app on the target device. | G-16 | Pending — after T-030 | Run automated tests and a physical Samsung Galaxy A14 5G smoke test; verify each minimal feature independently and in an end-to-end flow. Record APK/commit, PASS/FAIL/WARN/SKIP results, limitations, memory/performance observations and device evidence. Do not claim physical testing until the user performs it and reports results. |

