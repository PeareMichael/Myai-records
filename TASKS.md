# MYAI 2.0 — PERMANENT TASK REGISTER

Last reviewed: 14 December 2026

This is the single authoritative task line for MyAi 2.0. Tasks are linked to programme goals and must remain visible until verified complete, explicitly cancelled, or superseded. Do not mark proposals or decisions approved merely because they appear here. Statuses describe task progress, not approval of any proposed design.

## Active programme goal

**Goal 2 — Build a working, installable and testable MyAi 2.0 beta app.**

The current scope is to be reviewed before further source implementation. The distinction between a Foundation test beta and the fully functioning MyAi Beta 1 is an open decision until the user explicitly approves it.

## Priority 1 — Programme baseline and scope

| ID | Task | Goal | Status | Remaining work / acceptance evidence |
|---|---|---|---|---|
| T-001 | Reconcile current programme records so Master Record, Recovery, Source Inventory, Library Reconciliation, Timeline and latest checkpoint agree with the active working-beta priority. Preserve historical decisions and label superseded instructions; do not erase history. | Goal 2 | Pending | Update conflicting current-state wording, retain dated history, fetch every changed record back and verify consistency. |
| T-002 | Decide and record the acceptance-level distinction between a **Foundation test beta** (installable foundation with verified Orientation, Memory, Diagnostics and Speech) and **MyAi Beta 1** (a functioning assistant with genuine offline AI conversation and the agreed broader capabilities). | Goal 2 | Awaiting user decision | Obtain explicit user agreement or revised direction; then update Decision Register, Master Record and acceptance checklist. |
| T-003 | Define the minimum acceptance scope and release criteria for the next testable beta, based on existing implementation and the user's decision in T-002. | Goal 2 | Blocked by T-002 | Produce a concise, testable feature checklist; distinguish implemented, incomplete and future capabilities. |

## Priority 2 — Verify the existing Android foundation

| ID | Task | Goal | Status | Remaining work / acceptance evidence |
|---|---|---|---|---|
| T-004 | Prepare and carry out a manual physical-device smoke test on the Samsung Galaxy A14 5G (4 GB RAM). | Goal 2 | Pending | Install the identified APK; test install/launch, navigation, Orientation, Memory persistence and corruption handling, Speech, Diagnostics export and offline behaviour. Record device, APK/commit and results. |
| T-005 | Review and fill the important automated-test gaps in Speech lifecycle/error handling, Diagnostics privacy and report accuracy, Orientation persistence, app lifecycle/recovery and end-to-end behaviour. | Goal 2 | Pending | Inspect existing tests first; add focused tests only for genuine gaps and record actual test results. |
| T-006 | Review diagnostics edge cases, including malformed-memory reporting and crash-handler lifecycle/re-registration behaviour. | Goal 2 | Pending | Verify that diagnostics do not misrepresent corrupted data and that Activity recreation cannot create unsafe handler chains; add regression tests/fixes if needed. |

## Priority 3 — Define the minimum working Brain

| ID | Task | Goal | Status | Remaining work / acceptance evidence |
|---|---|---|---|---|
| T-007 | Evaluate a practical offline Brain approach for the Galaxy A14 5G 4 GB RAM baseline. | Goal 2 | Pending | Compare feasible local runtime/model sizes, RAM/storage use, response speed, licensing/packaging constraints and integration effort; recommend a realistic option with evidence. |
| T-008 | Specify the minimum end-to-end assistant conversation flow. | Goal 2 | Pending | Define text input, Brain response, controlled Memory retrieval/persistence and speech output; distinguish implemented wiring from design-only items. |

## Priority 4 — Essential architecture and beta release controls

| ID | Task | Goal | Status | Remaining work / acceptance evidence |
|---|---|---|---|---|
| T-009 | Resolve only architecture boundaries that materially affect safe beta implementation: protected Identity, Brain permissions, Memory ownership and module communication. | Goal 2 | Pending | Reuse approved architecture decisions; identify genuine open blockers and obtain user approval for new decisions. Do not make full architecture paperwork a prerequisite. |
| T-010 | Establish the beta release and evidence process across the source and beta repositories. | Goal 2 | Pending | Publish only a verified candidate; include APK, source commit, build/test evidence, installation steps and known limitations. Keep CI and physical-device evidence separate. |

## Deferred tasks — retain, do not treat as current blockers

| ID | Task | Related goal | Status |
|---|---|---|---|
| T-011 | Complete a fresh live Source Code Map and broader architecture refinement when a working beta exists or a concrete blocker requires it. | Post-beta architecture / source mapping | Deferred |
| T-012 | Gradually modularise the app where justified by concrete integration or maintenance needs. | Broader MyAi 2.0 development | Deferred |
| T-013 | Implement the approved human-like evolving Personality direction, including bounded internal drives, emotional memory and personality consistency, with safeguards and evaluation. | Future Personality goal | Deferred; design direction approved, implementation not yet authorised |
| T-014 | Design and implement data protection, encryption, backup and recovery under a separately reviewed and approved plan. | Future Data Protection goal | Deferred; no current data encryption or migration authorised |
| T-015 | Design a secure controlled patch/update manager. | Future secure-update goal | Deferred; plan only |
| T-016 | Enable secure direct report/update communication through a cloud or internet service, replacing manual transfer only after review and approval. | Future connectivity goal | Deferred |
| T-017 | Explore a purpose-built MyAi Development Environment. | Future development-environment idea | Parked |

## Task-line rules

- `/task` reads this register and reports every incomplete, blocked, deferred, awaiting-decision and unverified task relevant to the requested scope.
- `/goal` reads the authoritative goal records and reports progress with evidence; it does not infer completion from task descriptions.
- `/priority` and `/task/priority` correlate the goal line with this task line. They must not create a second competing task list.
- A task is complete only when its stated acceptance evidence has been checked. A GitHub commit alone is not proof that the resulting behaviour works.
- Preserve task IDs when updating status. Add new tasks here rather than creating parallel lists in checkpoints or chat.
- Record approved decisions in DECISIONS.md and update the relevant goal/task records. A task asking for a decision remains open until the user explicitly decides.
