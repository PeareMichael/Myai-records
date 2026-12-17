> **Current source inventory notice — 17 December 2026:** This file is a dated historical record of an earlier public-source snapshot and must not be used as the current implementation map. The live current feature/module/test inventory is `docs/G00_FEATURE_MODULE_INVENTORY.md` in `PeareMichael/myai-growing-mind`, branch `myai-2.0-v0.2-foundation`, audited source HEAD `924bf3091c09e15e6833a3a07857373b17d5e828`. The current working source is the private `myai-growing-mind` repository; the public `MyAi-source-code` snapshot is incomplete relative to it. Current device target is Galaxy A14 4G, not the historical 5G references below. Preserve this document as historical evidence; refresh only through T-043 with exact commit/test evidence.

# MYAI 2.0 — SOURCE INVENTORY AND MIGRATION RECORD

Last updated: 15 December 2026
Purpose: preserve the read-only inspection findings and record the approved snapshot migration accurately. Historical inspection findings remain tied to the exact commits identified below; they are not a substitute for inspecting the current live source branch before implementation.

## Legacy source inspected

Repository: [PeareMichael/myai-growing-mind](https://github.com/PeareMichael/myai-growing-mind)
Branch: `myai-2.0-v0.2-foundation`
Inspected HEAD: `7f6fdd90682a407c6e685e9c2b74bb1b871a817b`
Commit message: `fix: bound and clarify crash diagnostics export`
Legacy Actions run #42: [49375641344](https://github.com/PeareMichael/myai-growing-mind/actions/runs/49375641344), successful for the exact inspected commit. Unit tests, debug APK build and artifact upload passed. This is CI evidence only; physical-device installation/testing is not established.

## Inspected source structure

- `app/src/main/java/com/myai/app/MainActivity.kt` — activity/composition root and substantial screen/UI wiring; initialises event logging and speech controller, connects callbacks, builds/shares diagnostics, installs crash capture and shuts speech down in `onDestroy`.
- `core/data/MemoryRecord.kt` — JSON-backed record model preserving unknown fields on rewrite.
- `core/data/MemoryRepository.kt` — SharedPreferences adapter using existing file/key and JSON structure; load/save/add/delete/export.
- `core/diagnostics/AppEventLogger.kt` — timestamped event-name log, capped at 30, restored on startup; write failure tolerated.
- `core/diagnostics/DiagnosticsReportBuilder.kt` — explicit-export report; excludes memory content and orientation answers; crash detail capped at 8,192 characters and exception messages omitted.
- `core/speech/SpeechController.kt` — Android TextToSpeech initialisation, default-locale selection, readiness/status, utterance callbacks, speak request and shutdown.
- `feature/memory/MemoryRules.kt` — pure category, save-limit and search rules.
- `feature/memory/MemoryPage.kt` — Compose memory UI, JSON export and deletion confirmation.
- `docs/CODEBASE_ARCHITECTURE.md` — architecture description and future extraction sequence.
- `docs/SECURE_PATCH_UPDATE_PLAN.md` — future plan only; not implemented.

## Test files observed

- `MemoryRecordTest.kt` — known-field round trip, unknown-field preservation and defaults for missing fields.
- `MemoryRepositoryTest.kt` — established key, append compatibility, selected deletion, invalid-index safety and JSON export.
- `AppEventLoggerTest.kt` — 30-event retention, restart restoration, timestamps and write-failure resilience.
- `MemoryRulesTest.kt` — validation, categories, search and duplicate-record index handling.

No `SpeechControllerTest.kt` was found at the inspected path. Speech is included in the passing build, but dedicated lifecycle/locale/error-path tests were not found. No dedicated `DiagnosticsReportBuilderTest` was found. No physical-device speech test is evidenced.

## Implementation boundaries observed

- App version `0.2.0`; Android module `:app`.
- Kotlin, Jetpack Compose and Material 3; min API 26; compile/target SDK 35; Java/Kotlin target 17.
- GitHub Actions uses JDK 17 and Gradle 8.9.
- No network permission or integrated AI backend was declared in the inspected manifest/source.
- No offline Brain or secure patch manager was implemented in the inspected snapshot.
- Memory remained local in SharedPreferences/JSON. Compatibility keys and fields are documented in the architecture file.
- Speech feature is text-to-speech output, not an AI conversation engine; waveform is a UI animation, not microphone analysis.

## Documentation drift observed in legacy files

- Legacy README describes speech extraction as future work and Memory screen extraction as the next active step, although the inspected branch already contains `SpeechController.kt` and `MemoryPage.kt`.
- Architecture document cites an earlier code commit and CI run rather than the inspected HEAD/run #42.
- Secure patch update plan is roadmap only, not implemented.

The legacy repository was inspected read-only. Do not modify it without separate explicit user approval.

## Approved snapshot migration — completed

The user explicitly approved copying the inspected snapshot from legacy commit `7f6fdd90682a407c6e685e9c2b74bb1b871a817b` on `myai-2.0-v0.2-foundation` into `PeareMichael/MyAi-source-code` on `main`.

- Destination import commit: `49a4a8626b540d825036612be5730eb150c2f06a`.
- All 22 legacy text/source files were imported. The destination README was preserved; the legacy README was retained as `docs/LEGACY_README.md`; provenance was recorded in destination `docs/SOURCE_IMPORT.md`.
- No binary files were present in the inspected source tree. A basic scan found no obvious credential/private-key patterns; this was not a full security audit.
- Key source/test files were fetched back and blob SHAs matched the source tree. The full destination tree was inspected and was not truncated.
- Legacy repository, branch and history remain untouched.

## Destination CI — completed

Both destination Android Actions runs reached terminal success:
- [Run #1](https://github.com/PeareMichael/MyAi-source-code/actions/runs/49385985995), commit `ab780f06cfa321d40178aabe03edd47090d99709`, conclusion `success`. Unit tests, debug APK build, artifact upload and cleanup passed. Artifact ID `16804179918`, 9,107,941 bytes, SHA-256 `c87aa54714dcfbd4fc97293fa18608fa9f4a762d277245bc4095588d66c00b4e`.
- [Run #2](https://github.com/PeareMichael/MyAi-source-code/actions/runs/49386007505), commit `448915b97b1d68179071df280d0bd1915eb008b0`, conclusion `success`. Unit tests, debug APK build, artifact upload and cleanup passed. Artifact ID `16807305721`, 9,107,944 bytes, SHA-256 `1228ff5dc3d8dbecaedc8d8701c512e66c0463e6f6545097daf3b90485e281e0`.

These are automated CI artifacts only. Neither artifact was published to `MyAi-2.0-beta`. No physical-device installation or testing is established.

## Current work boundary — reconciled 15 December 2026

The earlier records-first/source-work stop instruction was superseded by the user's explicit change on 14 December 2026 to make a working, installable and testable Android beta (G-03 / M2) the active goal. Source inspection, focused implementation, builds, automated checks and beta preparation are authorised within G-03, subject to the unresolved beta acceptance decision T-002 and all existing approval/safety boundaries. The older instruction is retained as historical context only and must not be treated as the current boundary.

This inventory describes the legacy source snapshot and the original destination import/CI evidence only. It does not establish the current live source HEAD, current branch status, current CI result, or current APK availability. Before any source change, inspect the live `PeareMichael/MyAi-source-code` branch and current tests/build state. Do not modify the legacy repository. Do not claim physical-device testing without user/device evidence.
