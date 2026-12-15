# MYAI 2.0 — PRIORITY CONTINUATION CHECKPOINT
Date: 15 December 2026
Status: T-001 programme-record reconciliation completed; current-state record writes made and are being independently read back.

## Current programme state
- Active goal: G-03 / M2 — deliver a working, installable and testable foundation beta for Samsung Galaxy A14 5G (4 GB RAM baseline).
- Approved next goal: G-16 — build an integrated test app with basic, genuinely working versions of Brain, Memory, Personality, Mood, Orientation/Identity, Body/UI, Speech and Diagnostics/Recovery. G-16 follows G-03; it does not replace it.
- T-001 is complete subject to the read-back checks recorded in this checkpoint.
- T-002 is completed: on 15 December 2026 the user approved **Foundation Test Beta** as the G-03 acceptance target. Scope is verified Orientation, Memory, Diagnostics and Speech in an installable, genuinely testable foundation beta. Genuine AI conversation/offline Brain is not required for G-03 acceptance.
- T-003 is now ready: define the detailed, evidence-based acceptance checklist for the approved scope and distinguish implemented, incomplete and future capabilities.
- T-005 is now completed — latest CI verified. Live `PeareMichael/MyAi-source-code` `main` HEAD `1e6123af7664489695d4ef978c90eef5e37c9ec3` contains `DiagnosticsReportFormatterTest.kt`, which verifies approved report fields, privacy disclosure and exclusion of memory/conversation-content fields. GitHub Actions run #32 (`49469203354`) completed successfully: Android unit tests, debug APK build and artifact upload passed. Physical TTS and device/end-to-end checks remain under T-004; no physical-device test is claimed.
- T-027 Quick Test/Data Report integration remains pending.
- T-004 physical-device smoke test on the Samsung Galaxy A14 5G remains pending user/device action.
- T-028 practical architecture assessment remains pending and is not a full design/Source Code Map prerequisite.
- T-029/T-030/T-031 define, build and verify G-16 after G-03.
- L3 remains deactivated. Preserve historical L3-G01 4/5 (80%) evidence; L3-C04 remains unverified.
- Pocket Dude remains paused. The archived Goal Model must not be used.

## T-001 reconciliation performed
Updated current-state guidance in:
- MASTER_RECORD.md — active G-03 and next G-16 sequencing; corrected latest checkpoint link.
- RECOVERY.md — corrected current checkpoint, task state, goal sequence and execution boundary.
- SOURCE_INVENTORY.md — clarified historical source snapshot/CI evidence versus live source state; removed obsolete records-only source stop as current instruction.
- LIBRARY_RECONCILIATION.md — labelled old goal sequence historical/superseded and recorded current G-03 then G-16 sequence.
- TIMELINE.md — added dated reconciliation entry; historical entries retained.
- TASKS.md — marked T-001 completed and read-back verified; aligned current task priority and G-03/G-16 state.

## Superseded historical instructions
Older dated instructions stating that only records work was permitted, source work must stop until the Records Foundation was complete, or that the full Source Code Map must precede the testable app remain preserved as history. They are superseded by the user's explicit 14 December 2026 decision to make the working test beta G-03 / M2 the active goal. Source inspection, focused implementation, builds, automated tests and beta preparation are in scope within G-03 and its approval boundaries.

## Current approval and action boundaries
- The T-002 acceptance decision has been received: Foundation Test Beta is approved. T-003 can now finalise the detailed acceptance criteria.
- No source repository, Android app code, CI workflow, APK or release artifact was changed in this continuation.
- No current source HEAD/build status or physical-device test is asserted.
- Continue with independently useful approved G-03 work while respecting T-002; ask the user for the unresolved scope decision when it becomes the next required input.
- ChatGPT cannot run background work between messages or after a chat closes.

## Next recommended action
Proceed with T-003: define the Foundation Test Beta acceptance checklist for Orientation, Memory, Diagnostics and Speech, using live source evidence. Keep genuine AI conversation/offline Brain outside G-03 acceptance. T-027 Quick Test/Data Report integration remains pending within the approved G-03 scope.

## Read-back verification — passed 15 December 2026
The following files were independently fetched from branch `main` after their final content writes. All required current-state checks passed:
- `MASTER_RECORD.md` — blob `821ba0bbb9d1b944cce0e52d69a6013e56255f30`: current checkpoint pointer, G-03/G-16 sequence and T-001 completion verified.
- `RECOVERY.md` — blob `4ee53585124dc8f60d5551da80c988e7d46d5efe`: current checkpoint pointer, T-001 completion and current goal sequence verified; obsolete session-closure instruction removed from current guidance.
- `SOURCE_INVENTORY.md` — blob `f4e7dd98e66933a8701e6652dc3d771abf5a286b`: old records-only boundary marked superseded; current G-03 source-work authority and historical evidence limitations verified.
- `LIBRARY_RECONCILIATION.md` — blob `39912cf8554f6653b010207681bbd96fc2d1a07b`: old sequence marked historical/superseded; G-03 current and G-16 next verified.
- `TIMELINE.md` — blob `2a62c6784f2758c6711a567b861647b3870a4913`: T-001 completion and G-03/G-16 current sequence recorded.
- `TASKS.md` — blob `e236ba0f82f4285712edc077554243276b38c381`: T-001 status is Completed — read-back verified; T-002 remains awaiting user decision.
- This checkpoint was fetched successfully before this verification section was finalised; it must be fetched once more after this update.


## 15 December 2026 — Foundation Test Beta scope and checklist
- User approved Foundation Test Beta for G-03: verified Orientation, Memory, Diagnostics and Speech (current Speech scope is text-to-speech output). Genuine AI conversation/offline Brain is excluded from G-03 acceptance.
- T-002 completed and verified in the decision, goal, task, master, recovery and timeline records.
- T-003 completed as a checklist-definition task. `BETA_ACCEPTANCE.md` records observable checks and separates automated/CI evidence from physical-device evidence. The existence of source implementations/tests is not equivalent to functional acceptance.
- Next priority is T-004 physical target-device smoke test on Samsung Galaxy A14 5G, with actual audible TTS, persistence and diagnostics export checks. T-027 Quick Test/Data Report integration remains pending.


## 15 December 2026 — /test preparation and physical-device handoff
- Rechecked latest source CI: run #32 / ID `49469203354` passed unit tests, debug APK build and artifact upload at commit `1e6123af7664489695d4ef978c90eef5e37c9ec3`.
- APK artifact `myai-2.0-debug`, ID `16847105768`, SHA-256 `6826bdfe1ee4fd8df3cef1e3a51dd1f21640fec608f0b9b4f92170a0fd547590`, expiry 15 March 2027. App ID `com.myai.app`, version `0.2.0` (versionCode 2).
- `/test` has prepared the manual smoke-test handoff. T-004 is now explicitly awaiting user physical-device action: install this exact APK on Samsung Galaxy A14 5G and report results against `BETA_ACCEPTANCE.md`. No physical-device test has been claimed.


## 15 December 2026 — Latest /focus checkpoint (08:02 UTC)

- Active goal remains G-03 / M2 — Foundation Test Beta for the Samsung Galaxy A14 5G. G-16 remains next after G-03.
- T-027: Quick Test/Data Report duplicate-section fix is committed on PR branch myai-2.0-g03-quicktest-report-fix. Commit ea39513cd78046fd97ae6d613e1fd922c3c0e593 removes the second append of the latest test run and local history; DiagnosticsReportBuilder remains the single source for those report sections. The PR branch also contains the startup fix below. PR #1: https://github.com/PeareMichael/myai-growing-mind/pull/1.
- CI run #158 (ID 49491762786, commit 6dcac5d3d80d31e6001f4c3ce1bdacbdd0301b02) failed at Android emulator instrumentation after unit tests passed. The emulator booted and the instrumentation test reproduced a startup NullPointerException at MainActivity.onCreate: window.insetsController dereferenced a null DecorView before it existed. APK build/upload were skipped. The failure is not an emulator boot timeout or unit-test failure.
- Corrective source commit 1647263817f9c8eb76b2b2927dd4befc18d23741 on the PR branch first materialises window.decorView, then uses decorView.windowInsetsController. Source was fetched back and verified. Run #159 was cancelled when the PR branch advanced; run #160 (ID 49493278991) is the current CI validation for the latest PR head. At checkpoint time, run #160 was in progress at Android unit tests; no conclusion or artifact is claimed.
- PR #1 is open and reported mergeable; do not merge until all checks pass. Latest PR head is 1647263817f9c8eb76b2b2927dd4befc18d23741.
- T-005: remaining automated-test gaps are dedicated tests for Orientation persistence, SpeechController lifecycle/request/error handling, and DiagnosticsReportBuilder privacy/field contract. The existing automated test report renderer and event logger already have focused JVM tests. Add the missing tests after the current PR validation, avoiding interference with the active CI run.
- T-004: physical-device test is awaiting a new verified current-commit APK. The old run #32 artifact is historical only and must not be used as the current candidate. Once a passing run uploads the APK, provide its exact identity and then request the user's Galaxy A14 installation and physical checks, including actual audible TTS.
- Authoritative TASKS.md was updated and read back: commits 7738e1511fd149e35464ae2573718a6665b260ae (CI diagnosis and fix) and 6f74a053566c7dfb81eddc7d04ad1884e7df81ac (T-004 current-artifact handoff).
- Exact next safe action: recheck run #160 and its job steps/artifacts. If it passes, inspect artifact, merge PR #1, verify merged source and update records; then add the remaining T-005 tests. If it fails, inspect logs and fix the exact failure before retrying. Do not mark G-03 complete until all Foundation Test Beta acceptance checks, including physical-device checks, have evidence.
- No background execution is claimed. Resume /focus from this checkpoint and inspect live GitHub state before any repeated action.


## 15 December 2026 — Focus continuation refresh (08:04 UTC)

- Run #160 / ID 49493278991 is now in progress at emulator startup instrumentation. Android unit tests passed (completed 08:03:07 UTC), KVM setup passed, emulator test step began 08:03:07 UTC. Debug APK build and artifact upload have not started. No final CI result or APK is available yet.
- The source startup correction and Quick Test report correction are both on the current PR #1 head, commit 1647263817f9c8eb76b2b2927dd4befc18d23741. PR remains open; merge only after successful CI.
- TASKS.md latest read-back commit 6cd75a90cb806fa1f0a223984877e062862d1de8 confirms T-027 and T-005 reflect the active run and T-004 awaits a current verified APK.
- Next: recheck run #160. If it passes, verify APK artifact and merge PR #1, then proceed to T-005 test-gap additions. If it fails, inspect the job log, fix the observed issue and rerun. Do not use historical run #32 artifact as current.
