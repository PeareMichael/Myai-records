# MYAI 2.0 — LEGACY SOURCE INVENTORY

Inventory date: 14 December 2026
Purpose: non-destructive inspection of the existing Android source before any proposed migration.
Source repository: [PeareMichael/myai-growing-mind](https://github.com/PeareMichael/myai-growing-mind)
Inspected branch: `myai-2.0-v0.2-foundation`
Current verified HEAD: `7f6fdd90682a407c6e685e9c2b74bb1b871a817b`
HEAD message: `fix: bound and clarify crash diagnostics export`
Branch protection: disabled (historical setting observed; do not change without approval).

## Current CI evidence

Latest observed GitHub Actions run for the branch:
- Run #42, ID `49375641344`.
- Commit: `7f6fdd90682a407c6e685e9c2b74bb1b871a817b`.
- Result: completed successfully.
- Successful steps: Android unit tests, debug APK build and APK artifact upload.
- Artifact: `myai-2.0-debug`, 9,107,944 bytes, created 14 December 2026 19:44:59 UTC, not expired at inspection.
- Run: https://github.com/PeareMichael/myai-growing-mind/actions/runs/49375641344

This verifies the automated workflow and artifact existence for the exact inspected commit. It does not establish installation or testing on the Samsung Galaxy A14 5G.

## Inspected source structure

- `app/src/main/java/com/myai/app/MainActivity.kt` — activity/composition root and still substantial screen/UI wiring; initialises event logging and speech controller, connects callbacks, builds/shares diagnostics, installs crash capture, and shuts speech down in `onDestroy`.
- `core/data/MemoryRecord.kt` — JSON-backed record model preserving unknown fields on rewrite.
- `core/data/MemoryRepository.kt` — SharedPreferences adapter using existing file/key and JSON structure; load/save/add/delete/export.
- `core/diagnostics/AppEventLogger.kt` — timestamped event-name log, capped at 30, restored on startup; write failure is tolerated.
- `core/diagnostics/DiagnosticsReportBuilder.kt` — explicit-export diagnostic report; excludes memory content and orientation answers; crash detail capped to 8,192 characters and exception messages omitted.
- `core/speech/SpeechController.kt` — owns Android TextToSpeech initialisation, default-locale selection, readiness/status, utterance callbacks, speak request and shutdown.
- `feature/memory/MemoryRules.kt` — pure category, save-limit and search rules.
- `feature/memory/MemoryPage.kt` — Compose memory UI, JSON export and confirmation dialog for deletion.
- `docs/CODEBASE_ARCHITECTURE.md` — architecture description and future extraction sequence.
- `docs/SECURE_PATCH_UPDATE_PLAN.md` — future plan only; not implemented.

## Test files present on inspected branch

- `MemoryRecordTest.kt` — known-field round trip, unknown-field preservation, defaults for missing fields.
- `MemoryRepositoryTest.kt` — established key, append compatibility, selected deletion, invalid-index safety and JSON export.
- `AppEventLoggerTest.kt` — 30-event retention, restart restoration, timestamps and write-failure resilience.
- `MemoryRulesTest.kt` — validation, categories, search and duplicate-record index handling.

No `SpeechControllerTest.kt` exists at the inspected path. The speech controller is included in the passing Android build, but dedicated automated lifecycle/locale/error-path tests were not found. No physical-device speech test is evidenced.

## Current implementation boundaries

- App version: `0.2.0`; Android module `:app`.
- Kotlin, Jetpack Compose and Material 3; min API 26; compile/target SDK 35; Java/Kotlin target 17.
- GitHub Actions uses JDK 17 and Gradle 8.9.
- No network permission or integrated AI backend is declared in the inspected manifest/source.
- No offline Brain or secure patch manager is implemented.
- Memory remains local in SharedPreferences/JSON. The compatibility keys and fields are documented in the architecture file.
- The speech feature is text-to-speech output, not an AI conversation engine; the waveform is a UI animation, not microphone analysis.

## Documentation drift observed

The legacy README and architecture document contain stale status statements:
- README still describes speech extraction as future work and Memory screen extraction as the next active step, although the inspected branch already contains `SpeechController.kt` and `MemoryPage.kt`.
- Architecture document cites an earlier verified code commit and CI run rather than the current inspected HEAD/run #42.
- The secure patch update plan is clearly marked roadmap only.

Do not modify the legacy repository as part of this inventory. Record corrections in the new authoritative records and seek approval before changing legacy documentation.

## Migration and next-step boundary

This inventory is read-only. The legacy repository remains untouched. The designated new `MyAi-source-code` repository currently contains its purpose README only; no application source has been migrated. A migration method, source history strategy and any change to repository authority require explicit user approval before execution.

Suggested next review: inspect the speech controller lifecycle and diagnostics/privacy behaviour, then propose the smallest next source task. Dedicated speech tests and splitting the remaining Home/Orientation/Diagnostics UI from `MainActivity` are candidate follow-up work, not yet approved changes.

## Focused speech and diagnostics review

- `MainActivity` creates `SpeechController` once in `onCreate`, passes its state/callbacks into Compose, and calls `shutdown()` from `onDestroy`.
- `SpeechController` posts utterance start/done/error state changes to the main thread and logs event identifiers only. It uses `Locale.getDefault()`; no locale change was made because the prior handover explicitly required preserving the existing locale choice until the requirement is confirmed.
- The controller does not expose a separate user-triggered stop action, and no dedicated controller tests exist. The current app UI exposes speak but not stop. This is a review observation, not a confirmed defect or permission to change behaviour.
- The controller does not inspect the return value from `TextToSpeech.setLanguage` or the result of `speak`; unsupported-language and engine-request failure handling are potential test/review gaps.
- Diagnostics report generation is explicitly user-triggered. The builder includes device/app resource metadata, memory record count, recent event names and a bounded crash summary; it excludes memory text and orientation answers. Crash exception messages are omitted and stack frames are limited to 24 at capture.
- No dedicated diagnostics report tests were found in the inspected test tree. Existing passing CI proves current tests/build only, not the untested speech/diagnostics runtime paths.


## Approved snapshot migration completed — 14 December 2026

The user approved copying the inspected source snapshot into the designated source repository. The exact source was legacy commit `7f6fdd90682a407c6e685e9c2b74bb1b871a817b` on `myai-2.0-v0.2-foundation`. The snapshot is now present in `PeareMichael/MyAi-source-code` on `main`, destination import commit `49a4a8626b540d825036612be5730eb150c2f06a`. All 22 legacy text/source files were imported; the destination README was preserved and the legacy README retained as `docs/LEGACY_README.md`. Provenance is recorded in the destination `docs/SOURCE_IMPORT.md`. Key source/test files were fetched back and blob SHAs matched the source tree. The legacy repository remains untouched.

The Android CI workflow was adapted to target destination `main`. First destination runs #1 and #2 are still in progress at this update; destination build/test success remains unverified. No APK was copied to the beta repository and no physical-device testing is established.
