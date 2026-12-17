# MYAI 2.0 — G-00 Outstanding Issues Register

**Created:** 17 December 2026  
**Authority:** G-00 / M0 — MYAI 2.0 Project Reorganisation  
**Maintained in:** `PeareMichael/Myai-records`  
**Rule:** One current register for defects, incomplete integrations, risks and unresolved decisions. Statuses are evidence-based; historical observations are not promoted to current defects without confirmation.

## Status and priority definitions

- **OPEN** — identified, needs action/evidence.
- **BLOCKED** — cannot progress until a specific dependency or user action is resolved.
- **IN_PROGRESS** — being actively investigated or addressed.
- **DEFERRED** — retained for a later goal; not a current G-00 blocker unless stated.
- **RESOLVED** — fix or decision is saved and verified; retain history.

Priority: **P1** threatens G-00 acceptance or a critical preservation/recovery boundary; **P2** material project risk or required before app migration/release; **P3** later enhancement/housekeeping.

## Current issues

| ID | Priority | Status | Issue / evidence | Required action and acceptance evidence | Owner/task |
|---|---|---|---|---|---|
| ISS-001 | P1 | OPEN — plan limitation; recovery references added | GitHub displayed a warning that branch-protection rules on this private repository will not be enforced unless moved to a Team or Enterprise organization account. The user chose not to upgrade. Original Master and Alpha branches remain unprotected (`protected: false`). Two additional archive branches were created and read-back verified at the exact original commit SHAs: `archive/myai-2.0-v0.2.2-master` -> `8e1cd51f6c849fe95c8ebb3daed7ce9373eef878`; `archive/known-good-myai-alpha-v0.00-with-bundled-model` -> `48a972b288dfe88d1b622a1169c826e10ff44f79`. Archive branches are recovery references only; they do not prevent deletion, force-push or edits. | Keep original and archive refs unchanged by procedure; periodically verify their SHAs and retain independent copies where practical. Do not claim technical protection or close the issue as resolved. | T-041/T-044 |
| ISS-002 | P1 | IN_PROGRESS | GitHub Actions runner/job startup failures: runs #699, #700, #708, #712, #725, #726, #727, #728, #729, #730, #731 and #732 failed before steps/logs were available. Latest run #732 (ID `50126888864`) targeted docs-only HEAD `bf438fdd47052340a1c54bb3db6efd301143cfcf`; its job object has `steps: null` and `logs_url: null`. Root cause remains unconfirmed; do not assume a billing restriction without owner-side evidence. If the user confirms GitHub Actions billing/runner limits, Termux may be considered only for a local build/test task GitHub cannot perform, using the approved Termux Interface and preserving Sketchware Pro as the selected app-building environment. Root cause is unconfirmed; no source compile/test step has been shown to fail. | Inspect #712 job assignment/result. If it starts, verify exact-head unit/native compile steps. If it fails before steps again, use the visible job annotation or owner-side GitHub Actions settings evidence; do not blindly change source or increase paid usage. | T-041/T-043 |
| ISS-003 | P1 | OPEN — user save still needed; Library limit reached | Historical Alpha V0.00 bundled-model APK artifact ID `16861650778`, SHA-256 `1f9b76324a52e16106d562844f2b6d32cdf7c12206bb5c01a926d654cdada296`, expires 15 March 2027. The exact artifact ZIP has now been downloaded and its SHA-256 verified; extracted APK contents and APK SHA-256 are verified and recorded in the checkpoint. The Library upload was rejected because the user's Library storage limit has been reached. The current session workspace copy is not a durable Library/release backup. | Download the exact workflow artifact and retain a durable copy in approved storage; verify ZIP/APK contents and checksum after transfer. Do not rebuild it as a substitute for preserving the historical binary. | T-041/T-044 |
| ISS-004 | P1 | OPEN — compatibility proof | Sketchware Pro is the approved app-building environment, and the user has confirmed the installed major version is **v7**. Exact v7 point/build number and release channel remain unrecorded. Official docs confirm Kotlin support only on minApi26 and Local Library support, but not direct Compose import or NDK/JNI support. Upstream issue #1904 requesting full JNI/NDK support was closed as `not planned`; this warns of a major blocker but does not prove prebuilt `.so` packaging impossible. Actual ARM64 `.so`/GGUF handling remains unverified. | When ready to perform the on-device compatibility proof, confirm installed Sketchware Pro version; test export/import round trip, Kotlin/library support, prebuilt ARM64 JNI packaging/loading and large asset/private-storage handling in a disposable project. Record evidence before migration. | T-040/T-043 |
| ISS-005 | P2 | OPEN | Public `PeareMichael/MyAi-source-code` is an earlier/incomplete source snapshot relative to private `myai-growing-mind`; it lacks newer Brain, conversation, Identity and Personality areas. | Decide and document whether this repository remains a public mirror, is retired, or is synchronised from the private canonical source. Do not overwrite it until a publication/sync policy is explicit and differences are reviewed. | T-042/T-043 |
| ISS-006 | P2 | OPEN | `PeareMichael/MyAi-2.0-beta` inspected root contains only README.md; repository size reported as 0 and no release artifact was evidenced. | Confirm its intended future release role and define release contents/evidence before publishing. No release publication during G-00. | T-042/T-044 |
| ISS-007 | P1 | DEFERRED to G-03 / T-043 | Current app source contains Brain contract, GGUF store/validator, llama.cpp Kotlin engine, C++ JNI and pinned native runtime; real target GGUF import/load/inference and handset performance remain unverified. | Under T-043, map approved Brain requirements to source/tests and confirm CI evidence; actual phone inference remains a later user-performed acceptance test. Do not rebuild the Brain unnecessarily or claim runtime success from source presence. | T-043; later G-03 |
| ISS-008 | P1 | RESOLVED for G-00 | The approved requirements-to-code/test traceability map is complete and read-back verified in `docs/G00_REQUIREMENTS_TO_SOURCE_TEST_MAP.md` on `myai-2.0-v0.2-foundation`. Each mapped requirement is linked to source/modules, tests and available CI/device evidence, with implementation and verification gaps labelled. Runtime/device gaps remain separately tracked under ISS-004/007 and the later G-03 acceptance tasks. | Reopen only if a new approved requirement or source change makes the map incomplete. | T-043 |
| ISS-009 | P2 | RESOLVED for current authority | Key current records and technical plans now identify G-00/G-03 priority, private source baseline, Galaxy A14 4G and no-emulator rule. Dated historical snapshots are retained and explicitly labelled where they conflict; they are not to be bulk-rewritten. | Continue auditing dated records. Preserve historical entries but label them as historical/superseded; do not bulk rewrite evidence or delete history. | T-042 |
| ISS-010 | P2 | RESOLVED for current Task Line | Duplicate task IDs are corrected; all 48 task rows are unique; G-00/G-03/G-16 dependency order and app-task deferrals are recorded in TASKS.md. Historical task snapshots remain dated evidence. | Finish checking active/paused/deferred status, dependencies and acceptance criteria. Ensure G-03 app tasks are sequenced behind G-00 without losing their requirements. | T-042 |
| ISS-011 | P2 | OPEN | Exact current Sketchware project export/backup and restore workflow has not been proven. Proposed folder layout and recovery steps are documented but not executed. | After compatibility proof, export and re-import a disposable project, record version/project ID/hash and prove recovery. Do not claim the proposed workflow is tested yet. | T-040/T-043 |
| ISS-012 | P3 | DEFERRED | Actual public mirror sync, beta release publishing, advanced Learning/Personality adaptation, secure direct cloud update communication and full app development are outside current G-00 scope. | Retain in approved goals/ideas; only start when the relevant goal and approval boundary permits. | Later goals |


| ISS-013 | P2 | DEFERRED to T-043 | Current approved visual direction is grey-slate with blue accents, but the audited `MyAiOriginalSkin.kt` still sets `Accent = #71C7B2` and `AccentDeep = #285B55` (teal). The prior visual spec/README described teal and contradicted the later user-approved blue-accent direction. | Visual spec and README corrected; T-043 must map all source colour usage and propose a focused source correction without changing functionality. Verify with source readback and permitted automated checks; physical visual acceptance remains user-performed. | T-042/T-043 |


| ISS-014 | P2 | DEFERRED to G-17/G-18 | Current Personality source persists a static character description, tendencies and preferences and supplies optional default-off context. No gradual adaptive-learning/evolving-personality engine is present in the audited source, despite the approved longer-term human-like Personality direction. | Preserve the approved requirement; define observable adaptation rules, user control/consent, provenance and rollback in the relevant later goal. Do not label the current static profile as a completed evolving Personality system. | T-045/T-046; later G-17/G-18 |


| ISS-015 | P2 | DEFERRED to security/privacy goal | Conversation history is stored as app-private JSON files and the diagnostics capability report explicitly states it is not encrypted at rest. App-private storage limits access but is not equivalent to encryption at rest. | Preserve local-only behaviour; define an approved encryption/key-management and migration strategy under the later security/privacy goal. Do not introduce cryptography or change existing data format during G-00/T-043 without approval and recovery tests. | Later security/privacy goal; T-043 traceability |

## Resolved during T-042

- **Duplicate task IDs:** resolved in TASKS.md. Original G-13 T-035 command-directory task and G-17/G-18 T-033/T-034 tasks retained. Later conflicting tasks assigned T-045, T-046, T-047 and T-048. ROADMAP_SUGGESTIONS.md references updated. All 48 task rows were checked for uniqueness.
- **Current programme authority:** opening sections of MASTER_RECORD.md and RECOVERY.md updated to G-00 active; G-03 remains next app-delivery priority.
- **Source-of-truth clarification:** private `myai-growing-mind` is the current development workspace; public `MyAi-source-code` is an incomplete mirror candidate, not the current baseline.
- **Device and test policy:** current device is Galaxy A14 4G (SM-A145P, 4 GB RAM); no emulator tests; physical testing is user-performed.
- **Technical workstream naming:** source-project WS1–WS6 retained as technical subsystem ownership map; programme workstreams remain COORD/SFD/ARC/TST/ADM/SYS.

## Review rule

Update this register whenever a material issue is found, resolved, deferred, blocked or reprioritised. Link the exact commit, workflow run, file or decision. Never close an issue based solely on intention or source presence. T-044 must link this register from the final G-00 checkpoint.


## Resolved during T-043

- **ISS-008 — Requirements-to-source/test traceability:** resolved for G-00. `docs/G00_REQUIREMENTS_TO_SOURCE_TEST_MAP.md` was created and read-back verified; T-043 is recorded complete in `TASKS.md`. This closes the mapping deliverable, not the separate runtime/device verification gaps, which remain open under their own issues and G-03 acceptance tasks.
