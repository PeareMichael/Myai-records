# CHECKPOINT — GITHUB FOUNDATION

Date: 14 December 2026
Project: MyAi 2.0
Current priority: GitHub Foundation & Workspace Reliability

## Verified repository state

GitHub App installation: `191440894` (account `PeareMichael`).
Repository selection is set to selected repositories. The latest installation listing includes:
- `PeareMichael/Myai-records`
- `PeareMichael/MyAi-source-code`
- `PeareMichael/MyAi-2.0-beta`

All three repositories were individually checked:
- Visibility: public.
- Default branch: `main`.
- Connected account permissions: admin and push.
- Initial repository size: empty before records bootstrap.

## Verified write test

Created `README.md` in `PeareMichael/Myai-records`.
- Commit SHA: `3eda335fa98337025ee0ab363163b2a91f3501db`.
- Fetched the file from the default branch after creation.
- Exact fetched content matched the submitted content.

This confirms the connector can write and read back content in the records repository.

## Constraints

- Keep all three new repositories public, as directed.
- Do not alter, delete or migrate `PeareMichael/myai-growing-mind` without explicit approval.
- Do not publish secrets or credentials.
- Do not copy unverified source code or APK artifacts into the new repositories.
- Preserve older Library records and backups until reconciliation is verified.

## Completed work

- Created and fetched back the records baseline files: `README.md`, `MASTER_RECORD.md`, `WORKSTREAMS.md`, `COMMANDS.md`, `TIMELINE.md` and this checkpoint.
- Reconciled the preserved Library Master Record V2 and GitHub Recovery Checkpoint into the current master record. Added Fact/Experience/Imagination memory classes, memory privacy constraints, destructive-action confirmation/export approval boundaries, and the historical Android toolchain baseline with an instruction to recheck source before relying on it.
- Added and fetched back purpose/scope READMEs in the source-code and beta repositories. No application source, APK or unverified artifact was copied.
- Verified commit history: six commits in the records repository, one in source-code and one in beta at the time of review.
- Every created records file and both additional repository READMEs were fetched back; exact-content verification passed. The master record reconciliation update was also fetched back and matched.

## Current next actions

1. Inspect the legacy source repository and its latest branch, commit and CI state; treat old implementation details as historical until reverified.
2. Prepare a non-destructive source inventory and migration proposal. Do not copy, move or delete legacy source without explicit user approval.
3. Reconcile remaining Library records and checkpoints into GitHub while preserving original Library files and backups.
4. Test recovery using the new records repository as the starting point.
5. Once the foundation is reliable, return to the Android product milestones.

## Latest legacy source verification

- Branch: `myai-2.0-v0.2-foundation`.
- HEAD: `7f6fdd90682a407c6e685e9c2b74bb1b871a817b` — `fix: bound and clarify crash diagnostics export`.
- Latest workflow: run #42, ID `49375641344`, completed successfully for the exact HEAD. Unit tests, debug APK build and artifact upload passed.
- Artifact: `myai-2.0-debug`, 9,107,944 bytes, created 14 December 2026 19:44:59 UTC, not expired at inspection.
- Source already includes Memory model/repository/rules/UI, diagnostics/event logging, and TextToSpeech controller. SpeechController and MemoryPage extractions are already done despite stale legacy README/architecture statements.
- No dedicated SpeechControllerTest or DiagnosticsReportBuilderTest was found. CI does not prove physical-device behaviour.
- Added [SOURCE_INVENTORY.md](../SOURCE_INVENTORY.md) with the inspected paths, test inventory, documentation drift and review observations. The master record and README now link it.
- The legacy repository was read only and remains untouched. The new source-code repository contains only its purpose README. Migration requires explicit user approval.

## Current next action

Prepare the migration approach for review and ask the user to approve or decline copying the verified legacy source into `MyAi-source-code`. Preserve the legacy repository and branch either way. Do not perform migration until approval is explicit.
