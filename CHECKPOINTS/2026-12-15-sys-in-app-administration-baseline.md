# MYAI 2.0 — SYS IN-APP SYSTEM ADMINISTRATION CHECKPOINT

Date: 15 December 2026
Owner: SYS — In-app System Administration
Status: Operational requirements and acceptance baseline completed for the current G-03 scope.

## Scope and authority

- SYS owns administration inside the running MYAI app: status/health presentation, diagnostics, safe user-facing controls and recovery.
- SYS does not own GitHub/project records, repository administration, release management, architecture-wide decisions, source implementation or independent test sign-off.
- Active goal remains G-03 / M2 — Foundation Test Beta. No new app feature or source change is authorised by this checkpoint.
- Inspected current G-03 app source read-only in `PeareMichael/myai-growing-mind`, branch `myai-2.0-v0.2-foundation`, at source commit `7772c0d1fb83ad9210329ce86eafafbc273bdd16`. No write was made to the preserved legacy repository.

## Existing in-app administration inventory

### 1. System status presentation

The Diagnostics/System Check screen currently displays:
- Interface availability.
- Text-to-speech status.
- Orientation saved/incomplete state.
- Local Memory record count.
- Local Brain state (Ready, Generating locally, Loading local model, Failed, Runtime closed, or Runtime connected/no model loaded).
- Signed file patching as not integrated.

The capability-status report distinguishes source integration from runtime verification. It states, for example, that native Brain runtime availability and loaded model state are not captured, real GGUF inference is not verified, speech recognition and secure patching are not integrated, and TTS readiness does not prove audible output.

### 2. Diagnostics and reporting

- User-triggered RUN DIAGNOSTICS executes bounded on-device checks and persists the latest report after each check, so partial results survive interruption.
- Current top-level checks in MainActivity: APP-001 package metadata; RES-001 resource pressure; STO-001 app-private file storage read/write; PREF-001 isolated settings persistence; ORI-001 five-answer validation; ORI-002 isolated Orientation persistence; MEM-001 isolated memory-store format round-trip; TTS-001 engine initialisation; TTS-002 utterance callbacks; REPORT-001 report generation/local save.
- BrainDiagnosticsProtocol separately records BCT-001 through BCT-012. Real model/runtime/inference-dependent checks are NOT_RUN unless a user-selected model is actually loaded and exercised; invalid request validation has a separate check. No mock inference is counted as real inference.
- User-triggered Generate Data Report creates a report and opens Android's share chooser. The report contains app/build and device/OS information, rounded RAM/storage information, capability/module status, recent event names, latest automated test summary/history and bounded crash evidence.
- The report's stated privacy exclusions include conversation text, Memory contents, Orientation answers, speech audio/transcripts, credentials, account IDs, precise location, contacts and unique device identifiers. Device manufacturer/model, Android version, ABI and coarse resource figures are included.
- Export is an explicit user action; the system does not claim background upload or automatic delivery to ChatGPT.

### 3. Startup recovery and crash handling

- StartupRecoveryStore writes an in-progress marker and safe startup stage before critical initialisation.
- The marker is cleared only after the first app frame is drawn.
- A pending marker or saved crash report routes to a dedicated recovery screen.
- The user can share the saved report or choose Continue to clear recovery/crash markers and recreate the Activity.
- Crash reports omit exception messages, cap stack frames and bound report size.
- The Continue action clears the saved crash evidence; this consequence should remain clear to the user before it is selected. Do not silently discard recovery evidence.

## Required status semantics

- PASS: the named check ran and passed; it is not a whole-app certification.
- FAIL: the named check ran and failed.
- BLOCKED: the check could not be meaningfully completed due to a current condition.
- NOT_INTEGRATED: the capability is not present in the app.
- NOT_RUN: the capability/check was not exercised.
- Runtime unknown/not captured must not be presented as healthy or failed.
- TTS engine ready must not be presented as proof of audible output.
- Brain source integration must not be presented as verified model inference.
- Corrupt/unreadable data must be shown as unavailable/error, not as a valid empty store.

## Memory-count issue — reconciled against current source

The original SYS inspection was read-only against the preserved legacy repository `PeareMichael/myai-growing-mind`, branch `myai-2.0-v0.2-foundation`, commit `7772c0d1fb83ad9210329ce86eafafbc273bdd16`. In that snapshot, the Diagnostics count could conflate malformed Memory JSON with an empty store. No write was made to that legacy repository.

A subsequent inspection of the separate current source repository found that the correction is already implemented:

- Repository: `PeareMichael/MyAi-source-code`
- Branch: `main`
- Commit: `1e6123af7664489695d4ef978c90eef5e37c9ec3`
- Implementation: `app/src/main/java/com/myai/app/core/diagnostics/MemoryDiagnostics.kt` returns “Unavailable — stored data is unreadable” when the stored JSON cannot be parsed.
- Regression tests: `app/src/test/java/com/myai/app/core/diagnostics/MemoryDiagnosticsTest.kt` covers valid records, a genuinely empty store and malformed JSON.
- CI: Android build run #32 / ID `49469203354` completed successfully for that exact commit. The Android unit-test step, debug APK build and artifact upload all passed.

**Reconciliation:** The earlier SYS finding accurately described the inspected legacy snapshot, but it is not an outstanding source fix in the current `MyAi-source-code/main` branch. Do not conflate the two repositories or silently modify the preserved legacy branch. The Memory-count correction is implemented and CI-verified in current source. TST retains ownership of independent verification/sign-off; the broader T-032 logical-interface task remains in progress for its other requirements.

## G-03 administration acceptance boundaries

- [x] App-level administration is separated from GitHub/project administration.
- [x] Existing in-app status, diagnostics, automated test and startup recovery capabilities inventoried.
- [x] PASS/FAIL/BLOCKED/NOT_INTEGRATED/NOT_RUN and unknown/not-captured meanings documented.
- [x] Privacy boundaries and explicit export action documented.
- [x] Recovery actions and evidence-clearing consequence identified.
- [x] Concrete corrupted-Memory status gap identified and assigned for existing task tracking.
- [x] No new feature, architecture decision or source change made.

**SYS result:** Operational requirements baseline completed for G-03. Existing app-level diagnostics and recovery are present, but physical-device behaviour remains unverified. The Memory-corruption status presentation gap is handed to T-032 for source correction and independent retest.

**Next phase:** All six specialist workstreams now have an operational baseline (SFD user-confirmed finished; COORD, ARC, TST, ADM and SYS documented). Continue T-035 by reconciling the full authoritative command register with the `/c` Command Centre and verifying exact one-tap button actions. Do not claim native persistent ChatGPT controls or background execution.
