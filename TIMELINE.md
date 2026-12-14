# MYAI 2.0 — TIMELINE

## 14 December 2026

- User approved **GitHub Foundation & Workspace Reliability** as the temporary priority before further Android product development.
- User confirmed the intended public repository roles:
  - `PeareMichael/Myai-records` — authoritative project records.
  - `PeareMichael/MyAi-source-code` — Android source, architecture documentation and tests.
  - `PeareMichael/MyAi-2.0-beta` — tested beta releases, APKs and release documentation.
- The legacy `PeareMichael/myai-growing-mind` repository is to be preserved; no migration or destructive changes without explicit approval.
- The GitHub App installation was rechecked. Installation `191440894` now lists all three new repositories alongside existing repositories.
- Repository metadata checks confirmed all three new repositories are public, use default branch `main`, and report admin/push permissions for the connected account.
- First write test to `Myai-records`: created `README.md`; fetched it back and confirmed exact content match. Commit: `3eda335fa98337025ee0ab363163b2a91f3501db`.
- Remaining work: populate and verify the records baseline; then establish appropriate minimal documentation in the source-code and beta repositories without copying unverified code or release artifacts.

- Completed the records repository baseline: `README.md`, `MASTER_RECORD.md`, `WORKSTREAMS.md`, `COMMANDS.md`, `TIMELINE.md` and `CHECKPOINTS/2026-12-14-github-foundation.md` were created and each fetched back with an exact content match.
- Reconciled additional approved memory/privacy constraints and historical Android baseline details from the preserved Library Master Record V2 and recovery checkpoint into `MASTER_RECORD.md`; fetched back and confirmed exact content.
- Added purpose/scope `README.md` files to `MyAi-source-code` and `MyAi-2.0-beta`; each fetched back with an exact content match. No source code or APKs were migrated.
- Verified commit history in all three repositories: six commits in `Myai-records`, one in `MyAi-source-code`, and one in `MyAi-2.0-beta` at the time of review. All three remain public on `main` with admin/push access.

- Read-only inspection of legacy `myai-growing-mind` found branch `myai-2.0-v0.2-foundation` at HEAD `7f6fdd90682a407c6e685e9c2b74bb1b871a817b` ("fix: bound and clarify crash diagnostics export").
- Latest branch workflow run #42 (`49375641344`) completed successfully for that exact HEAD; Android unit tests, debug APK build and artifact upload all passed. Artifact `myai-2.0-debug` was present and not expired at inspection. No physical-device testing is established.
- Verified that SpeechController and MemoryPage extraction already exist in the legacy branch; stale README/architecture next-step statements were identified. No dedicated SpeechController or DiagnosticsReportBuilder test files were found.
- Created `SOURCE_INVENTORY.md` with the read-only inventory, CI evidence, test inventory and review observations. Updated README link and master record; all three updated files were fetched back with exact content matches.
- At the time of the initial inventory, source migration was not yet authorised and the new source repository contained only its purpose README. This state was superseded later on 14 December when the user approved the snapshot migration documented below.

- User explicitly approved a one-way copy of the verified Android source snapshot from legacy commit `7f6fdd90682a407c6e685e9c2b74bb1b871a817b` into `PeareMichael/MyAi-source-code`. The legacy repository, branch and history were not changed.
- Copied all 22 legacy text/source files into the new source repository, preserving its existing README and retaining the legacy README as `docs/LEGACY_README.md`; added `docs/SOURCE_IMPORT.md` with provenance. The destination tree contains 24 files including its original README.
- Destination import commit: `49a4a8626b540d825036612be5730eb150c2f06a`. Key source/test files were fetched back and their blob SHAs matched the legacy source tree. Full destination tree was inspected and is not truncated.
- Adapted the copied Android CI workflow to target `main` for push and pull-request events. Two initial push-triggered Android build runs were observed in progress: #1 for `ab780f06cfa321d40178aabe03edd47090d99709`, and #2 for `448915b97b1d68179071df280d0bd1915eb008b0`. Await final results before declaring destination CI passed.
- No APK was copied or published to the beta repository. No physical-device testing is established.

- Destination Android CI run #1 completed unit tests, debug APK build and artifact upload successfully. Artifact `myai-2.0-debug` (ID `16804179918`, 9,107,941 bytes, SHA-256 `c87aa54714dcfbd4fc97293fa18608fa9f4a762d277245bc4095588d66c00b4e`) is available and not expired. Overall run was in post-job cleanup at inspection.
- Destination Android CI run #2 unit tests passed; debug APK build remained in progress. No beta publication or physical-device test.

- Destination CI run #2 also completed unit tests, debug APK build and artifact upload; artifact `myai-2.0-debug` (ID `16807305721`, 9,107,944 bytes, SHA-256 `1228ff5dc3d8dbecaedc8d8701c512e66c0463e6f6545097daf3b90485e281e0`) is available. Run #2 remained in post-job cleanup at inspection; run #1 has confirmed overall success.
