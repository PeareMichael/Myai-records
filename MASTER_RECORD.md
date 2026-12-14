# MYAI 2.0 — MASTER RECORD

Last updated: 14 December 2026
Status: Active working record

## 1. Project identity and authority

Project: **MyAi 2.0**.

ChatGPT is the primary development workspace for planning, coordination, records and development. GitHub is the approved external exception for source-code and project-record hosting. Do not move development to other external platforms without the user's approval.

The older Goal Model is archived separately and must not be used. Pocket Dude is separate and paused; do not resume it unless the user explicitly says “carry on with Pocket Dude”.

## 2. Current temporary priority

**GitHub Foundation & Workspace Reliability**

Purpose: establish GitHub as a dependable permanent home for MyAi 2.0 records and development assets, while ChatGPT remains the central working environment.

This is a temporary foundation priority ahead of further Android development. Once the records/workspace foundation is reliable, return to the Android product milestones.

Success criteria:
1. One authoritative record per information type; no competing active versions.
2. Reliable recovery of current task, decisions, instructions and unfinished work.
3. Approved changes are recorded, backed up where appropriate and independently checked after saving.
4. Each repository and workstream has a defined purpose.
5. Meaningful changes have identifiable Git history.
6. Repository access, files, branches, builds and releases are verified rather than assumed.
7. Errors are diagnosed; safe alternatives are tried while preserving working versions.
8. Workflow commands are consistent and not duplicated.
9. Project repositories remain public, as explicitly directed by the user. Never add secrets or credentials.
10. Minimise administration and keep reports concise.

## 3. GitHub repository structure

All three repositories are intended to be **public**.

- `PeareMichael/Myai-records` — authoritative project records, master record, timeline, decisions, workstream and command registers, checkpoints and archives.
- `PeareMichael/MyAi-source-code` — Android application source, architecture documentation and tests.
- `PeareMichael/MyAi-2.0-beta` — tested beta releases, APKs, release notes and beta documentation.

The existing `PeareMichael/myai-growing-mind` repository is preserved as the untouched legacy source and historical reference. The user approved a one-way snapshot copy of the verified source commit into `MyAi-source-code`; the legacy repository, branches and history remain unchanged. Do not delete, rewrite or otherwise alter the legacy repository without separate explicit approval.

## 4. Product direction and device baseline

After the temporary GitHub foundation priority, the product goal remains to build and verify the smallest practical working MyAi 2.0 on the Samsung Galaxy A14 5G, using the 4 GB RAM baseline.

Seven product milestones:
1. Development readiness.
2. Android shell.
3. Memory foundation.
4. Offline Brain.
5. Orientation and structured Memory.
6. Learning and Personality.
7. Beta 1 integration and verification.

Beta 1 acceptance requires evidence for offline conversation, persistence, memory, orientation, learning, recall, diagnostics, recovery and resource/performance requirements. A successful build or installation alone is insufficient. Physical-device testing must not be claimed without evidence.

## 5. Development principles

- Prefer the fastest practical route and real development over unnecessary administration.
- Inspect existing work before changing it.
- Work in focused, small tasks; split larger tasks.
- Protect existing functionality, source code and user data/storage.
- Verify changes with evidence. Never claim success without verification.
- Routine testing should not unnecessarily delay the next task; the user can invoke `/test` for manual testing.
- On errors: diagnose, try a sensible safe fix or alternative, verify, and continue. Ask the user only when a decision, approval, input or hard capability limit genuinely requires it.
- Keep verified, planned, historical, unknown and blocked states distinct.
- Preserve approved workflow, command, governance and continuity changes in the authoritative records, then read them back to verify.
- ChatGPT cannot run background work between messages or after chat closure. GitHub Actions can run independently after a push.

## 6. Independent workstreams

All six workstreams are peers at the same organisational level:
- COORD — Coordination.
- SFD — Source-First Development.
- ARC — Architecture and Integration.
- TST — Testing and Verification.
- ADM — Development Administration.
- SYS — In-app System Administration.

See [WORKSTREAMS.md](WORKSTREAMS.md) for responsibilities.

## 7. Repository and device baseline — historical details

The prior Master Record V2 recorded:
- Historical repository: `PeareMichael/myai-growing-mind`.
- Historical active branch: `myai-2.0-v0.2-foundation`.
- Historical checkpoint commit: `c43f894b79888ba3d00508025e0bd732195a51d1`.
- Historical Actions run #36: https://github.com/PeareMichael/myai-growing-mind/actions/runs/49361492583.

These are historical checkpoint details, not claims about the current branch head or current CI status. Recheck GitHub before relying on them.

## 8. Record authority and preservation

This repository is the intended authoritative home for current MyAi 2.0 records. The ChatGPT Library Master Record V2 and older Master Record/backup files remain preserved historical sources unless and until reconciliation and migration are verified. Do not delete or overwrite them as part of initial setup.

Every substantive record change must be followed by an independent fetch/read-back check. A commit SHA alone does not prove the intended content is correct.

## 9. Memory and privacy constraints

The approved memory classes are:
- **Fact** — information represented as factual.
- **Experience** — remembered experiences.
- **Imagination** — fictional or imagined material.

Never silently convert Imagination into Fact. Avoid logging private memory contents or conversation transcripts, and never store credentials. Destructive memory actions require confirmation; exports require explicit user action. These are product-level constraints to preserve during future implementation and testing.

## 10. Historical Android implementation baseline

The 14 December 2026 recovery checkpoint recorded the existing Android foundation as Kotlin, Jetpack Compose, Material 3, minimum API 26, compile/target SDK 35, JDK 17 and Gradle 8.9 in GitHub Actions. Treat these as historical recorded details until the active source/build configuration is rechecked before a code change. The Samsung Galaxy A14 5G 4 GB RAM baseline remains the target. No physical-device testing is established by CI results.

The historical recovery checkpoint also recorded memory model/repository tests and extraction of AppEventLogger from MainActivity, including bounded event retention, timestamps, write-failure resilience and restart restoration. Inspect the current source repository before relying on those implementation details for a new change; the approved legacy snapshot is now copied into `PeareMichael/MyAi-source-code` with provenance recorded in `docs/SOURCE_IMPORT.md`. Destination CI verification is tracked separately.

## 11. Latest legacy source verification — 14 December 2026

The legacy repository was inspected read-only on branch `myai-2.0-v0.2-foundation`. Latest observed HEAD: `7f6fdd90682a407c6e685e9c2b74bb1b871a817b`, message `fix: bound and clarify crash diagnostics export`. GitHub Actions run #42 (`49375641344`) passed unit tests, debug APK build and artifact upload for that exact commit. The `myai-2.0-debug` artifact was present and not expired at inspection. This is CI evidence only; physical-device installation/testing remains unverified.

The inspected source already contains Memory data/repository, Memory rules/UI, diagnostics/event logging and a TextToSpeech controller. The speech extraction and Memory screen extraction are already present, despite stale next-step statements in the legacy README/architecture document. No dedicated SpeechController or DiagnosticsReportBuilder test files were found. The legacy repository remains untouched. The approved snapshot migration to `PeareMichael/MyAi-source-code` is complete; see [SOURCE_INVENTORY.md](SOURCE_INVENTORY.md) for the read-only inventory and [SOURCE_IMPORT.md](https://github.com/PeareMichael/MyAi-source-code/blob/main/docs/SOURCE_IMPORT.md) for migration provenance. The destination build is undergoing its first CI verification; do not treat the imported snapshot as destination-build verified until that run completes.

## 12. Source snapshot migration — 14 December 2026

The user explicitly approved copying the verified legacy source snapshot. The source tree at `PeareMichael/myai-growing-mind` commit `7f6fdd90682a407c6e685e9c2b74bb1b871a817b` was copied into `PeareMichael/MyAi-source-code` on `main`. The destination README was preserved and the original legacy README was retained as `docs/LEGACY_README.md`. The import comprises 22 legacy files plus `docs/SOURCE_IMPORT.md`; the destination tree also retains its original README. No binary files were present. A basic scan found no obvious credential/private-key patterns; this is not a full security audit.

Destination import commit: `49a4a8626b540d825036612be5730eb150c2f06a`. CI workflow was adapted to run on destination `main`; first destination Actions runs are in progress at checkpoint update time. The legacy repository remains unchanged. No APK was published to the beta repository.


## Destination CI evidence — 14 December 2026

- Source repository CI run #1, ID `49385985995`, commit `ab780f06cfa321d40178aabe03edd47090d99709`: Android unit tests, debug APK build and artifact upload steps all completed successfully. At the latest check, the job was still in its post-job cleanup stage, so the overall run had not yet reported a terminal conclusion. [Run #1](https://github.com/PeareMichael/MyAi-source-code/actions/runs/49385985995).
- Run #1 artifact `myai-2.0-debug`, artifact ID `16804179918`, size 9,107,941 bytes, SHA-256 `c87aa54714dcfbd4fc97293fa18608fa9f4a762d277245bc4095588d66c00b4e`, not expired at inspection.
- Source repository CI run #2, ID `49386007505`, commit `448915b97b1d68179071df280d0bd1915eb008b0`: unit tests completed successfully; debug APK build was still in progress at the latest check. [Run #2](https://github.com/PeareMichael/MyAi-source-code/actions/runs/49386007505).
- The destination repository has therefore produced a verified build artifact in run #1. Do not treat run #2 as complete until its build, upload and final status are checked. CI does not prove physical-device behaviour. No artifact has been published to the beta repository.


## Second destination CI run — 14 December 2026

- Run #2, ID `49386007505`, commit `448915b97b1d68179071df280d0bd1915eb008b0`: unit tests, debug APK build and artifact upload steps all completed successfully. At the latest check, the overall job remained in post-job cleanup, so its final conclusion was still pending. [Run #2](https://github.com/PeareMichael/MyAi-source-code/actions/runs/49386007505).
- Artifact `myai-2.0-debug`, ID `16807305721`, size 9,107,944 bytes, SHA-256 `1228ff5dc3d8dbecaedc8d8701c512e66c0463e6f6545097daf3b90485e281e0`, not expired at inspection.
- Both destination CI runs have now completed the test, build and upload steps successfully; run #1 has a confirmed overall `success` conclusion. Run #2 awaits final cleanup conclusion. Neither run constitutes physical-device verification. No APK was published to the beta repository.


## Destination CI final verification — 14 December 2026

Both destination Android Actions runs are now terminal successes:
- Run #1: `49385985995`, commit `ab780f06cfa321d40178aabe03edd47090d99709`, conclusion `success`. Unit tests, debug APK build, artifact upload and cleanup all passed. Artifact ID `16804179918`, size 9,107,941 bytes, SHA-256 `c87aa54714dcfbd4fc97293fa18608fa9f4a762d277245bc4095588d66c00b4e`.
- Run #2: `49386007505`, commit `448915b97b1d68179071df280d0bd1915eb008b0`, conclusion `success`. Unit tests, debug APK build, artifact upload and cleanup all passed. Artifact ID `16807305721`, size 9,107,944 bytes, SHA-256 `1228ff5dc3d8dbecaedc8d8701c512e66c0463e6f6545097daf3b90485e281e0`.

Both artifacts are available in Actions and were not expired at inspection. These are duplicate debug build artifacts; neither has been promoted or published to `MyAi-2.0-beta`. Automated CI is verified; physical-device installation and testing remain unverified.
