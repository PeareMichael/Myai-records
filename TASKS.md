# MYAI 2.0 — PERMANENT TASK REGISTER

Last reviewed: 17 December 2026 — G-00 completed with accepted ISS-001 exception; T-041 through T-044 complete; GitHub Free retained; archive branches created/verified; user confirms Alpha V0.00 APK is saved in phone Downloads (ISS-003 USER-SAVED; transferred-file checksum unverified); Sketchware Pro v7.0.0 (version code 150, min API 26+) confirmed by user; disposable-project/native compatibility proofs pending; 15-item issue register; Alpha V0.00 APK recovered and checksum/content verified; current source code validated by historical CI run #679 on same app-source snapshot, while latest exact-head CI #732 failed before steps/logs; no application source code changed during G-00.

This is the assistant-maintained execution roadmap for the user-owned Goal Line and major milestone roadmap in [GOALS.md](GOALS.md). It shows how to reach each goal through practical tasks, dependencies, priorities and acceptance evidence. Whenever the user changes a goal or milestone, reassess and update this Task Line before continuing. Keep tasks linked to Goal IDs and milestone IDs; do not preserve obsolete work as active. Tasks remain visible until verified complete, explicitly cancelled, or superseded. Do not mark proposals or decisions approved merely because they appear here.

## Current dependency-led execution order

1. **T-041 — complete the project/repository audit.** Cross-check the inventory, repository roles, proposed Sketchware layout, GitHub-first workflow and backup/recovery evidence. Do not move or replace application source.
2. **T-042 — complete records/task/decision reconciliation.** Maintain `G00_ISSUES_REGISTER.md`; finish status, dependency, command and idea review; read back all material record changes.
3. **T-043 — verify the live app/source baseline.** Refresh exact branch/commit/build/test evidence; compare the preserved Master and current branch; map approved requirements to source, tests and evidence; classify Sketchware portability/native dependencies. Refresh T-039 here.
4. **T-044 — final G-00 checkpoint and handover.** Consolidate evidence, issues, recovery, traceability and the next approved app-delivery step. G-00 closes only after read-back verification.
5. **After G-00: G-03 app delivery.** Reconcile/reuse the Master Brain (T-039/T-007), complete real conversation flow (T-008), close material architecture/test/interface gaps (T-009/T-005/T-032), address the approved visual discrepancy through T-025 only after T-043 review, complete acceptance criteria (T-026/T-027), then prepare the signed release path (T-010). Physical-device checks under T-004 remain user-performed; no APK without explicit approval.
6. **After G-03: G-16 integrated test app.** T-029 scope/acceptance, T-030 build/integration, T-031 physical verification.
7. **Supporting/future work:** G-13 command/collaboration tasks T-020–T-024 and T-035 remain separate from the app critical path; G-17–G-19 and T-045–T-048 remain in their approved later-goal order. Do not let deferred ideas interrupt G-00 or G-03.

This order is the current execution sequence; task IDs and historical records are retained. Reassess only when new evidence or an explicit user decision changes dependencies.

## Current active goal — G-00 / M0: MYAI 2.0 Project Reorganisation

### Newly identified known-good app baseline — 17 December 2026

The user confirmed the earlier working/installable version is the build with the installed language model. Identified and preserved **MyAi://Alpha V 0.00** at source commit `48a972b288dfe88d1b622a1169c826e10ff44f79` on the preserved reference branch `known-good/myai-alpha-v0.00-with-bundled-model` (procedurally read-only; GitHub-side branch protection is not enabled/verified) in `PeareMichael/myai-growing-mind`. Its successful Actions run #49502344514 uploaded artifact `MyAi-Alpha-V-0.00-APK` (artifact ID `16861650778`, 269,156,077 bytes; SHA-256 `1f9b76324a52e16106d562844f2b6d32cdf7c12206bb5c01a926d654cdada296`). The build configuration bundles `SmolLM2-360M-Instruct-Q4_K_M.gguf`; its workflow checks for that asset and both ARM native libraries. Full evidence and limits: [known-good build checkpoint](CHECKPOINTS/2026-12-17-known-good-alpha-v0.00-model-build.md). This is the selected historical baseline; no fresh phone installation/runtime test is claimed. Preserve it unchanged and compare later versions against it.


The user approved Goal 0 on 17 December 2026. This goal takes priority before further app construction. Preserve the existing source and product requirements; reorganise safely and verify every substantive record change. G-00 completion additionally requires a protected known-good baseline, requirements-to-code traceability, a prioritised issues register, truthful separation of test evidence, a repeatable recovery workflow and one verified authoritative starting checkpoint.

| ID | Task | Goal | Status | Remaining work / acceptance evidence |
|---|---|---|---|---|
| T-041 | Audit and reorganise the MYAI 2.0 project into a clear, protected and automation-ready structure for Sketchware Pro development. | G-00 | Completed with user-approved exception — GitHub Free retained; ISS-001 remains open as an accepted technical limitation; ISS-003 user-save action confirmed | Completed live repository/source audit; created and read-back-verified `docs/G00_FEATURE_MODULE_INVENTORY.md` and `docs/G00_REPOSITORY_AND_RECOVERY_WORKFLOW.md`; recovered and checksum/content-verified the Alpha V0.00 APK artifact. User confirmed the APK is saved in phone Downloads, satisfying the durable local-retention action (ISS-003 USER-SAVED); the transferred copy checksum remains unverified. The GitHub plan limitation prevents enforcement of branch protection on this private repository (ISS-001). Two archive branches were created and read-back verified at the exact preserved commits: `archive/myai-2.0-v0.2.2-master` -> `8e1cd51f6c849fe95c8ebb3daed7ce9373eef878`; `archive/known-good-myai-alpha-v0.00-with-bundled-model` -> `48a972b288dfe88d1b622a1169c826e10ff44f79`. These are recovery references, not enforced protection. No further independent audit/design work remains. Preserve all source/Master history; no destructive edits, migration or new APK build. |
| T-042 | Review, reconcile, fix and reorder all unfinished MYAI 2.0 tasks, discussions, decisions and development ideas up to 17 December 2026. | G-00 | Completed — current records, tasks, decisions, commands and ideas reconciled; read-back verified | Corrected stale active-goal/source/device/test/Brain statements; preserved dated history; resolved duplicate IDs by assigning T-045–T-048 while retaining original tasks; verified all 48 task rows are unique; aligned G-13 status with T-035; updated `/goal`, G-03 next-APK Brain/signed-release/no-emulator acceptance, and dependency-led task order; reviewed roadmap/future ideas; created and verified `G00_ISSUES_REGISTER.md` (14 issues at T-042 closure; ISS-015 was added under T-043). Historical records remain preserved; open risks are tracked, not silently cancelled. |
| T-043 | Review the current MYAI 2.0 app build and complete source baseline, then establish a verified foundation for continued development in Sketchware Pro. | G-00, G-03, G-16, T-038 | Completed — source/build baseline, requirement traceability and Sketchware compatibility map verified | Created and read-back-verified `docs/G00_REQUIREMENTS_TO_SOURCE_TEST_MAP.md` (commit `4a2716630aabb0af6864157b537c5b427883ef10`), `docs/G00_SKETCHWARE_COMPATIBILITY_MATRIX.md` (commit `39d523d7f62e787f7e3ba09a9a6b6f86bbbde4b9`) and `docs/G00_SOURCE_BUILD_BASELINE_REPORT.md` (commit `bf438fdd47052340a1c54bb3db6efd301143cfcf`). Audited source snapshot `924bf3091c09e15e6833a3a07857373b17d5e828`: 38 Kotlin production files, 28 JVM tests, 2 instrumentation test files, C++/CMake JNI and pinned llama.cpp. Current development branch compares 91 commits ahead/3 behind Master; only two production Kotlin files differ, native Brain source is unchanged. CI #679 passed the same app-source snapshot (19 commits from tested SHA to audited source were documentation-only); latest #732 failed before steps/logs. Official Sketchware docs confirm Kotlin/minApi26 and local libraries; upstream full JNI/NDK request #1904 was closed as not planned, so native Brain migration is a high-risk unverified gate. T-039 comparison refreshed and recorded. All T-043 outputs were read back: source/module inventory, requirements-to-source/test map, Sketchware compatibility matrix, source/build baseline report and prioritised issues register. Current application source was verified unchanged from the last successful CI source snapshot. Runtime, native-compatibility and device actions remain explicitly open for later approval/verification. Added ISS-015 for conversation history not encrypted at rest, deferred to the security/privacy goal. Preserve all source/history and user data; do not assume direct Compose import, rebuild Brain unnecessarily, perform destructive refactors, build/provide APK, or claim model/device verification without evidence and approval. |
| T-044 | Produce and verify the single authoritative G-00 foundation checkpoint and development handover. | G-00 | Completed — final checkpoint and all governing records read-back verified; G-00 closed with the user's accepted ISS-001 exception | Created and read-back-verified `CHECKPOINTS/2026-12-17-G00-foundation-checkpoint.md` (commit `c610008f0c3be31cd778fc18148fd12244326d17`). It consolidates T-041 to T-043 findings, exact repository/branch/commit baselines, backup/recovery, requirements-to-source/test map, feature inventory, 15-item issue register, evidence boundaries, Sketchware compatibility and the next sequence. It records that Alpha/Master reference branches are not GitHub-protected; the user explicitly chose to retain GitHub Free and accept procedural archive protection as a documented exception (ISS-001 remains open, not technically resolved). User-confirmed phone Downloads retention satisfies the ISS-003 save action; checksum of the transferred phone copy remains unverified. No APK build, device test or source migration is claimed. |
 
## G-13 — ChatGPT collaboration and command interface

This approved workflow task is sequenced after operational completion of the six specialist workstreams. It does not alter G-03, G-16 or the active app-development priority.

| ID | Task | Goal | Status | Remaining work / acceptance evidence |
|---|---|---|---|---|
| T-035 | Complete the six specialist workstreams, then implement and verify the full MYAI command button directory in the ChatGPT collaboration interface. | G-13 | In progress — all six specialist workstreams operationalised; 56 distinct slash-command forms reconciled and rendered in `/c`; exact command-to-button mapping structurally verified | Specialist sequence complete: SFD is user-confirmed finished; COORD, ARC, TST, ADM and SYS operational baselines are recorded in WORKSTREAMS.md and their checkpoints. Reconciled the authoritative register, including restoring the previously approved `/menu` entry and retaining inactive L3 commands. The current `/c` response displays all 56 distinct slash-command forms, each with its exact label and one-tap action; callback mapping uses the same command string shown. Implementation and count are recorded in CHECKPOINTS/2026-12-15-command-directory-implementation.md. The assistant cannot simulate host-level button taps, so actual client click round-trip remains not independently verified; correct any user-reported mismatch. Preserve existing command behaviour and approval boundaries. These are in-message conversational buttons, not native ChatGPT settings or persistent application controls. |

## Current goal being advanced

**M2 / G-03 — Get the MyAi 2.0 app testable: build a working, installable and testable beta app.** See [GOALS.md](GOALS.md) for the full user-owned Goal Line and major milestones.

The user originally approved the **Foundation Test Beta** as the G-03 acceptance target on 15 December 2026. On 16 December 2026, the user explicitly changed the next-build requirement: the next APK build must include a genuinely working Brain. The earlier exclusion of Brain from the next APK is superseded for that build. Keep the existing Orientation, Memory, Diagnostics and Speech foundation requirements; bring the Brain implementation work forward so the next APK candidate includes a real response-generating Brain, not a placeholder. G-16 remains a programme goal, but the user has now prioritised Brain inclusion in the next APK build.

## Priority 1 — Programme baseline and scope

| ID | Task | Goal | Status | Remaining work / acceptance evidence |
|---|---|---|---|---|
| T-001 | Reconcile current programme records so Master Record, Recovery, Source Inventory, Library Reconciliation, Timeline and latest checkpoint agree with the active working-beta priority. Preserve historical decisions and label superseded instructions; do not erase history. | G-03 | Completed — read-back verified | Updated and verified current-state wording and checkpoint pointers across the authoritative records. Older records-only/source-work stop instructions and obsolete goal sequences remain preserved as dated history but are clearly superseded. See CHECKPOINTS/2026-12-15-priority-continue.md. |
| T-002 | Decide and record the acceptance-level distinction between a **Foundation test beta** (installable foundation with verified Orientation, Memory, Diagnostics and Speech) and **MyAi Beta 1** (a functioning assistant with genuine offline AI conversation and the agreed broader capabilities). | G-03 | Completed — user approved Foundation Test Beta (15 Dec 2026) | Decision recorded in DECISIONS.md, Master Record, Goals and Timeline; detailed acceptance criteria move to T-003. |
| T-003 | Define the minimum acceptance scope and release criteria for the next testable beta, based on existing implementation and the user's decision in T-002. | G-03 | Completed — checklist created and recorded | Created [BETA_ACCEPTANCE.md](BETA_ACCEPTANCE.md): app launch/navigation; Orientation; Memory; Diagnostics/privacy; Speech text-to-speech; separate CI and physical-device evidence. Source inspection confirms the relevant implementation areas exist, but functional and target-device acceptance remains unverified. |

## Priority 1 — Temporary one-tap automated quick test (G-15)

This is a temporary short-term objective supporting G-03. It does not replace the main G-03 goal or the additional G-14 appearance goal. The requested 15-minute target is an aim for a rapid first implementation, not a guarantee of complete app validation.

| ID | Task | Goal | Status | Remaining work / acceptance evidence |
|---|---|---|---|---|
| T-027 | Add a temporary in-app **Quick Test** button integrated with the existing Data Report. | G-15, G-03 | Implemented and merged; CI build verified; physical/runtime report workflow still requires device verification | Quick Test/Data Report integration and startup fixes are merged. Run #184 (ID `49509004110`) on branch `myai-2.0-v0.2-foundation`, commit `d12de1919c3bf01c94eee6a3d0747841103b35b8`, passed Android unit tests, debug APK build and artifact upload. Emulator instrumentation was skipped under the user-approved opt-in workflow. Artifact `myai-2.0-debug`, ID `16864645221`, 9,155,398 bytes, expires 15 March 2027. Physical report generation/export/share and on-device Quick Test behaviour remain unverified pending T-004. Run URL: https://github.com/PeareMichael/myai-growing-mind/actions/runs/49509004110. |

## Priority 2 — Transfer the old MYAI appearance into the testable app

These additional G-14 tasks directly support the user's desired testable app outcome. They do not change the active programme goal G-03 or replace any existing goals.

| ID | Task | Goal | Status | Remaining work / acceptance evidence |
|---|---|---|---|---|
| T-025 | Restore the user's sole approved grey-slate-and-blue MYAI visual identity across the current MyAi 2.0 app, without replacing or regressing functionality. | G-14 | Deferred behind G-00 — approved grey-slate/blue direction retained; live skin source still contains teal tokens (ISS-013); T-043 must reconcile source before any visual correction | The approved current direction is dark grey-slate with blue accents and an animated blue speech wave; yellow/gold and teal accents are not used. MainActivity and MemoryPage now use background `#101923`, panel `#1B2936`, raised panel `#243443`, blue accent `#2589D8`, muted text `#B0BEC8` and primary text `#F1F5F9`. MainActivity Home layout follows the read-only reference structure at legacy commit `9bd28676dd02f900049c1e5bb67e533e2bfaab7d`, with the current blue-accent correction. Changes read back verified; run #69 (ID `49931537853`) passed unit tests and source compilation for commit `e33dc98d7a28d24ef651e9168fdd6e7012e7b771`. `docs/MYAI_ORIGINAL_SKIN.md` records the approved tokens and protected reference. Do not claim pixel-equivalence until matched screenshots and target-device comparison are completed. |
| T-026 | Define acceptance criteria for G-14's testable app using the old-version appearance. | G-14 | Criteria defined — screenshot and physical-device verification pending | Created and read-back verified `docs/MYAI_VISUAL_ACCEPTANCE.md` in `MyAi-source-code`. It defines palette, per-screen visual checks, functional regression checks, matched screenshot requirements and separate CI/device evidence. No pixel-equivalence or physical-device claim is made. |

## Priority 2 — Complete and test the logical MYAI interface

This work expands the approved Foundation test beta interface into a coherent, practically navigable app. It must not imply that unimplemented Brain/ASR/cloud features are already functional.

| ID | Task | Goal | Status | Remaining work / acceptance evidence |
|---|---|---|---|---|
| T-032 | Complete and verify the logical MYAI interface so the app is ready for structured user testing. | G-03, G-14 | Deferred behind G-00 — TEST/DATA REPORT and chat-first UI source work recorded; exact current integration/build baseline to be refreshed under T-043; device verification remains pending | Preserve the sole approved grey-slate-and-blue design and animated blue speech wave. Inspect and complete the interface flow: Home/chat and honest Brain-not-connected state; message composition/send and clear response limitations; speech status/TTS controls; Orientation; Memory; Settings and section navigation; Diagnostics, TEST and DATA REPORT; startup recovery. TEST now writes structured, privacy-safe checks to app-private myai-test-runs.json, appends multiple runs, retains the latest 20, saves each check as it completes, and marks abandoned runs INTERRUPTED on next launch. DATA REPORT includes device diagnostics and retained test history without rerunning tests or clearing history. The checks explicitly mark Brain, speech recognition, multi-turn context, evolving Personality and secure updates NOT_INTEGRATED; TTS engine readiness is not represented as proof of audible playback. Added unit tests for multiple-run retention, partial/interrupted recovery, corrupt-history preservation, safe check fields and report-history inclusion/privacy. CI run #51 (ID 49671597063) for source commit 472387372ec44041754ac92fc32701d4a802258e passed Android unit tests and compileDebugKotlin; emulator tests and debug APK packaging were not run under the updated workflow. Earlier run #47 also passed tests and source build but used the prior workflow that packaged a CI debug artifact; no APK is being offered. The G-16 spec now records the TEST/DATA REPORT contract. Manual Galaxy A14 checks of TEST persistence/restart, DATA REPORT export/share and audible TTS remain outstanding. Home now has a chat-first composer and right/left message bubbles based on the old reference layout. The composer is explicitly local-only: it does not send to an AI model, save messages as Memory, or generate an AI reply; its system notice is labelled as not an AI response. It retains only the latest 20 in-session entries and displays the latest 8. Run #67 (ID `49931481200`) passed unit tests and source compilation for commit `f39c1353638741d6ce7788dc25473d47f33efef2`; run #69 (ID `49931537853`) passed for the later code commit `e33dc98d7a28d24ef651e9168fdd6e7012e7b771`. Current UI still needs target-device interaction checks; matched visual screenshots remain T-026. Diagnostics Memory-count correction remains verified in commit 1e6123af7664489695d4ef978c90eef5e37c9ec3.

## Priority 2 — Programme baseline and scope

| ID | Task | Goal | Status | Remaining work / acceptance evidence |
|---|---|---|---|---|
| T-004 | Prepare and carry out a manual physical-device smoke test on the confirmed Samsung Galaxy A14 4G target (4 GB RAM baseline). | G-03 | Confirmed by user: Samsung Galaxy A14 4G; physical-device test still pending | The user has confirmed the physical target is Samsung Galaxy A14 4G. The runtime identifier `SM-A145P` is consistent with the MediaTek Helio G80 4G variant; exact regional suffix/storage configuration is not required for the current 4 GB baseline. Historical run #191 / artifact `16863779843` belongs to the preserved legacy repository `myai-growing-mind`, not the current `MyAi-source-code` repository. Current-source run #69 passed unit tests and `compileDebugKotlin` only and did not build or upload an APK. After a separately approved and verified APK build, the user must test launch/navigation, Orientation save/restart, Memory categories/persistence/export/delete/corruption handling, actual audible TTS and Diagnostics report privacy/export. Do not treat CI/source compilation as device acceptance. |
| T-005 | Review and fill the important automated-test gaps in Speech lifecycle/error handling, Diagnostics privacy and report accuracy, Orientation persistence, app lifecycle/recovery and end-to-end behaviour. | G-03 | Current-source CI run #69 passed unit tests and source compilation; physical Android lifecycle/device checks remain outstanding | Current source commit `e33dc98d7a28d24ef651e9168fdd6e7012e7b771`; GitHub Actions run #69 (ID `49931537853`) completed successfully with Android unit tests and `compileDebugKotlin` passing. This workflow does not package a debug APK; no APK was built or uploaded. Emulator/instrumentation tests were not run. Historical legacy run #191 remains separate and must not be treated as an artifact from `MyAi-source-code`. Artifact `myai-2.0-debug`, ID `16863779843`, 9,157,421 bytes, SHA-256 `e54e10eaed48e5cf3d09e8e2abea12f9895b5d85032159ae793bf3244e51711c`, expires 15 March 2027. Focused Orientation rules and Speech request-policy JVM tests are included. Diagnostics memory-count privacy and startup-recovery tests are present. Android TTS engine callbacks/resource release, actual SharedPreferences persistence/restart and audible TTS remain unverified on the physical target device under T-004. The user has confirmed the target is Galaxy A14 4G; `SM-A145P` is consistent with the 4G/Helio G80 family. The exact suffix is not yet user-confirmed. T-007 must use the 4 GB 4G hardware baseline. See `CHECKPOINTS/2026-12-15-tst-evidence-assessment.md`. |
| T-006 | Review diagnostics edge cases, including malformed-memory reporting and crash-handler lifecycle/re-registration behaviour. | G-03 | Completed (CI verified) | Commit 97a36bc2c873116e5a84727739d791e237636053; regression tests, Android unit tests, debug APK build and artifact upload all passed in GitHub Actions run #7. Physical-device behaviour remains covered separately by T-004. |

## Priority 5 — Define the minimum working Brain

| ID | Task | Goal | Status | Remaining work / acceptance evidence |
|---|---|---|---|---|
| T-007 | Select and integrate a practical local Brain runtime/model for the Galaxy A14 4G 4 GB RAM baseline. | G-03, G-10, G-19 | Deferred behind G-00 — runtime implementation present; target-model load/inference remains unverified | The preserved Master build's approved initial model target is Qwen2 1.5B Instruct, GGUF Q3_K_M, using the existing CPU-only llama.cpp runtime, 2,048-token context and four native threads. This supersedes the earlier general assistant feasibility suggestion of 0.3B–0.6B; do not silently substitute a different model/runtime or rewrite the Master implementation. The current source already includes the NDK/CMake/JNI runtime and model import/validation. Verify the exact Qwen2 GGUF file against the pinned runtime, confirm native model loading and genuine generation, then measure peak memory, generation speed, battery/thermal behaviour and stability on the physical Galaxy A14 4G (4 GB RAM). The plan specifies user-controlled GGUF import into private app storage; model weights are not bundled in the APK. Physical-device measurements remain mandatory; results from other phones are not a substitute. |
| T-008 | Implement the minimum end-to-end assistant conversation flow and connect it to the local Brain. | G-03, G-10, G-19 | Deferred behind G-00 — specification and source integration exist; end-to-end real-model behaviour remains unverified | `CONVERSATION_FLOW_SPEC.md` defines bounded multi-turn text input; coordinator and correlation IDs; policy-scoped Memory retrieval with provenance; provider-neutral local Brain adapter; truthful unavailable/error states; optional TTS output; controlled Memory writes; separate session history and persistent Memory; protected Identity; privacy-safe Diagnostics; and physical Galaxy A14 4G acceptance tests. The user has now explicitly required a working Brain in the next APK, so implement this flow and connect it to a genuine local model. Preserve privacy, Identity and Memory boundaries; test real generated responses and multi-turn context. |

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
| T-036 | Define, document and verify the ChatGPT Settings Menu, User Action Button System and Silent Resume workflow. | G-13 | Approved; documented; operational verification pending | Use CHATGPT_SETTINGS_MENU.md and CHATGPT_USER_ACTION_BUTTON_SYSTEM.md as separate G-13 specifications. `/chatgpt` opens the settings menu; its navigation buttons expose the button rules, silent-resume rules and ChatGPT Review. Show clear action panels with relevant buttons whenever user approval, a choice, information, physical-device action or user verification is genuinely required. On return after interruption or in a new chat, silently recover the latest available checkpoint and offer the correct continuation button when safe; never bypass a genuine user-action blocker. Enforce scoped approval, truthful status, tool/read-back verification, user-reported versus independently verified outcomes, decline/defer/stop paths and text fallback. Reuse relevant registered MYAI commands where appropriate; suggest a new command when it would materially improve the workflow, but register/use it only after explicit user approval. Verify through representative real conversations; do not claim persistent app UI, guaranteed hard-termination recovery or background execution. |

G-13 is approved but does not automatically become the active development priority. Revisit it when selected through the Goal Selection Centre or when the user explicitly asks for a ChatGPT review. Lightweight transparency practices may be applied immediately without falsely marking G-13 complete or displacing G-03.

## Added tasks for the merged five-goal sequence

These tasks operationalise the newly consolidated goals without duplicating existing work. Existing T-011 covers G-02; T-029 to T-031 cover G-16; T-007 and T-008 cover the underlying Brain/conversation evaluation and flow.

| ID | Task | Goal | Status | Remaining work / acceptance evidence |
|---|---|---|---|---|
| T-033 | Define and build the minimum System Management Foundation for MyAi. | G-17 | Approved; pending | Inspect and reuse current Diagnostics, settings, module status and lifecycle code. Define management responsibilities and contracts; implement only the minimum needed for coherent configuration/status and controlled operations. Include permissions, error handling and tests. Do not introduce new Gradle modules or unapproved technologies. |
| T-034 | Design, implement and verify the controlled Update File System. | G-18 | Approved; pending | Define package format, version/compatibility metadata, integrity/authenticity validation, preview, explicit user approval, safe apply boundaries, result reporting and recovery/rollback strategy. Keep Data Report and Update File distinct but interoperable. Preserve the current ChatGPT-mediated user-controlled transfer workflow; no direct cloud channel is implied. Obtain approval for security-sensitive design decisions before implementation. |
| T-047 | Integrate and physically verify end-to-end message understanding and response on the target phone. | G-19, G-10 | Approved; deferred until G-03/G-10/G-19 delivery sequence after G-00 | Build on T-007/T-008 and the G-16 minimum Brain baseline. Verify user text input, relevant generated response and multi-turn context on the Samsung Galaxy A14 4G. Record model/runtime, RAM/storage/performance, offline or connectivity requirements, failure behaviour and exact device/build evidence. Do not count scripted or placeholder replies as genuine understanding; clearly label constrained prototypes. |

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
| T-029 | Define the minimal-feature inventory and acceptance checks for the G-16 all-features test app. | G-16 | Draft prepared — scope approval outstanding; T-030 remains gated by G-03 | Drafted `docs/G16_MINIMAL_FEATURE_SPEC.md` in `PeareMichael/MyAi-source-code`. It maps current evidence and gaps for Brain, Memory, Personality, Orientation/Identity, Body/UI, Speech, and Diagnostics/Recovery; defines an integrated exercise flow and verification rules. Brain and Personality remain explicit scope/decision gaps; no placeholder intelligence or unapproved Personality implementation is claimed. |
| T-030 | Build and integrate the minimal-feature test app. | G-16 | Pending — after T-029 and G-03 | Reuse existing modules and preserve behaviour. Implement only the agreed minimum missing functionality, integrate all feature baselines in the existing single app/central-Core architecture, then build and test the integrated app. No new Gradle modules, migrations, new technologies or material architecture changes without explicit approval. |
| T-031 | Verify the integrated G-16 test app on the target device. | G-16 | Pending — after T-030 | Run automated tests and a physical Samsung Galaxy A14 4G smoke test; verify each minimal feature independently and in an end-to-end flow. Record APK/commit, PASS/FAIL/WARN/SKIP results, limitations, memory/performance observations and device evidence. Do not claim physical testing until the user performs it and reports results. |


## Deferred roadmap tasks — Personality, Identity, Memory and Learning (recorded 15 December 2026)

These tasks capture future design and verification work arising from the user's request to retain the latest recommendations in the MYAI Development Roadmap. They are **deferred**, are not current blockers, and must not interrupt G-03 or change G-16 scope. Refine their acceptance criteria when the linked goals are scheduled.

| ID | Task | Goal / milestone | Status | Remaining work / acceptance evidence |
|---|---|---|---|---|
| T-048 | Define and verify explicit boundaries and contracts between protected Identity, evolving Personality and Memory. | G-05 / M5; G-12 / M6 | Deferred — future design | Specify ownership, read/write permissions, data provenance, change authority and permitted interactions. Verify that Personality/Learning cannot silently rewrite protected Identity and Memory retrieval does not mutate other modules. |
| T-045 | Design user-controlled, gradual and explainable Personality adaptation with evidence thresholds. | G-05 / M5; G-11 / M4 | Deferred — future design | Define what evidence is sufficient to influence lasting changes; distinguish Fact, Experience, subjective interpretation and Imagination; provide user visibility, review, correction and reversal controls. No adaptation algorithm or implementation is approved yet. |
| T-046 | Create independent and integration tests for Identity, Personality and Memory boundaries and continuity. | G-05 / M5; G-12 / M6 | Deferred — future verification | Test module behaviour independently and together, including permissions, continuity, regression, unwanted-change prevention, protected Identity and recovery. Define measurable acceptance criteria before implementation. |

These tasks are future-readiness items only. They do not authorise current source changes, do not add Mood to G-16, and do not supersede existing task IDs or priorities.


## Recurring supporting task — G-20 MYAI Project Maintenance

G-20 is a standing recurring goal. T-037 is reopened only when the assistant identifies a meaningful maintenance trigger during active work or a relevant checkpoint. It does not run as a background monitor, does not interrupt the current priority without good reason, and does not require a fixed calendar schedule. Each cycle is closed with a dated report when the warranted checks and any separately approved fixes are complete; the task is reopened for the next justified cycle.

| ID | Task | Goal | Status | Trigger and completion evidence |
|---|---|---|---|---|
| T-037 | Assess and carry out proportionate MYAI project maintenance when warranted. | G-20 | Recurring — dormant between justified cycles | Triggers include material source changes, repeated or unexplained build/test failures, dependency or security advisories, before candidate builds/releases, significant warnings/technical debt, or source/record drift. Inspect repository/branch state; review relevant source health, formatting/lint/static analysis where available, focused and permitted unit tests, debug build/package checks, dependencies/security, housekeeping and record consistency. Run only checks proportionate to the trigger; distinguish PASS/FAIL/WARN/SKIP and unavailable checks. Complete the cycle with a dated report recording evidence, findings/severity, actions, approvals, limitations and next trigger. Cleanup/deletion, behaviour changes, upgrades and material architecture changes require separate approval. Preserve the emulator-test skip instruction and separate physical-device evidence. Do not imply background monitoring. |

## Full application source build — approved delivery direction

| ID | Task | Goal | Status | Remaining work / acceptance evidence |
|---|---|---|---|---|
| T-038 | Carry the integrated G-16 foundation directly into a complete, source-first MYAI 2.0 application build. | G-16; G-04; G-10–G-12; G-17–G-19 | Approved — full-speed continuous execution; sequenced after G-16; not started | Build the full app as integrated, maintainable source rather than a throwaway prototype. Use the approved finished-app end reference in GOALS.md: Brain, Memory, Personality, Orientation/Identity, Body/UI, Speech, Diagnostics/recovery and controlled updates. Work in small buildable increments; reuse current source; preserve existing behaviour and data formats; add focused automated tests and CI verification. Distinguish constrained prototypes from genuine capability. Keep device checks separate and awaiting the user's physical-device action; do not use an emulator. Ask after each major change whether the user wants a debug APK; do not build one unless explicitly requested. Record per-feature acceptance evidence and do not mark the full app complete until integrated behaviour is verified. |



## Full-speed execution instruction — approved 15 December 2026

The user has explicitly instructed: **“Full speed everything until this goal is achieved.”** Apply this to the complete MYAI 2.0 application source-build objective (T-038), while preserving the approved G-03 → G-16 → T-038 dependency sequence.

Execution mode:
- Continue through all achievable development work without waiting for routine user prompts or asking permission for ordinary in-scope source edits, builds, automated tests, fixes and verification.
- Choose the fastest practical route; avoid unnecessary planning, paperwork, repeated confirmations and idle pauses.
- After each meaningful increment, inspect the result, run proportionate automated verification, fix failures where safe, and continue.
- If one task is blocked, continue other independent, useful work rather than stopping the entire programme.
- Stop and ask only for a genuine user decision/approval, required physical-device action, missing essential information, access/permission, or hard technical/safety boundary.
- Preserve existing explicit constraints: no emulator testing; no debug APK build/provision unless the user explicitly says yes after being asked following a major change; no secrets in records; no unapproved security-sensitive implementation; no false completion claims.
- Keep the source repository as the working implementation target and records repository as the authoritative roadmap.
- Continue until the full application scope and integrated acceptance evidence in GOALS.md / T-038 are achieved, not merely until G-16 or a successful CI build.

This is an execution-priority instruction, not permission to bypass safety, security approvals or user-only physical-device testing.


## Next APK — genuine Brain integration (user priority changed 16 December 2026)

| ID | Task | Goal | Status | Remaining work / acceptance evidence |
|---|---|---|---|---|
| T-039 | Reconcile the approved Master Brain implementation with the active development branch and verify next-APK readiness. | G-03, G-10, G-19 | Deferred behind G-00 — Master comparison refreshed under T-043; resume for G-03 only after G-00 | Always use `PeareMichael/myai-growing-mind` branch `myai-2.0-v0.2.2-master` as the source reference (saved master snapshot `60e99d339afc9d6c603f8d24279606e62203bbc0`; current branch tip `8e1cd51f6c849fe95c8ebb3daed7ce9373eef878`) and work on `myai-2.0-v0.2-foundation` (implementation source snapshot `924bf3091c09e15e6833a3a07857373b17d5e828`; current docs-only head `bf438fdd47052340a1c54bb3db6efd301143cfcf`). The Master already contains the Brain contract, private GGUF model store/import and validation, Kotlin llama.cpp engine, C++ JNI runtime, ARM64 native build configuration, chat UI wiring, streaming and cancellation. Do not rebuild or replace these components. The branches compare 91 commits ahead/3 behind; only two production Kotlin files differ (`MainActivity.kt` settings-scroll behaviour and `ConversationCoordinator.kt` saved-memory attribution), plus corresponding tests/docs. The native Brain engine/runtime/build files are unchanged. CI run #679 passed on the same application source snapshot (the 19 commits from its tested SHA to `924bf...` were documentation-only): native Brain build, Kotlin release compile, JVM tests and Android test-source compile; no APK artifact. Current docs-only CI #732 failed before steps/logs and does not indicate source failure. Continue by inspecting the exact Master-vs-development diffs and acceptance gaps, then propose only minimal evidence-based fixes under the approved build protocol. Genuine model load/generation and physical Galaxy A14 4G performance remain unverified. The next APK must retain the Master Brain; no APK packaging until the required explicit build approval. See `CHECKPOINTS/2026-12-16-master-brain-reference-reconciliation.md`.

## Sketchware Pro implementation transition — approved 17 December 2026

| ID | Task | Goal | Status | Remaining work / acceptance evidence |
|---|---|---|---|---|
| T-040 | Prepare and execute a controlled transition of MYAI 2.0 Android app construction into Sketchware Pro. | G-00, G-03, G-16, T-038 | Approved — subordinate to G-00; not started | Confirm installed Sketchware Pro release and target-device compatibility; inspect current MYAI source/master and feature inventory; map existing Kotlin/Compose screens, Brain runtime/native dependencies, storage, contracts and tests to Sketchware Pro capabilities; identify components that can be ported directly versus rebuilt; define a small first vertical slice and repeatable GitHub backup/export workflow; preserve the existing source/master unchanged; implement incrementally inside Sketchware Pro and verify against existing acceptance criteria. Do not assume Android Studio project import is supported. Do not build/provide an APK without explicit user approval; no emulator testing; physical-device checks remain user-performed. |

The user's approved direction is to use Sketchware Pro as the actual Android app-building environment, not only as an APK test tool. GitHub remains authoritative for records and preserved source/reference material; ChatGPT supports design and implementation; Termux is reserved for device-only tasks that cannot be handled elsewhere. This transition does not change MYAI product scope or waive existing Brain, privacy, security, device-target or APK-approval requirements.


## G-21 — GitHub preparation and Termux final build

| ID | Task | Goal | Status | Remaining work / acceptance evidence |
|---|---|---|---|---|
| T-049 | Prepare and verify the GitHub-to-Termux Android build workflow. | G-21, G-03, G-20 | In progress — user-approved project-position checkpoint and readiness-first, one-command Termux release-build workflow; technical implementation pending | Preserve all existing source changes. Hosted GitHub Actions failure is confirmed by the user as a billing/usage restriction: do not retry paid/blocked hosted runners or make the repository public. Before every build attempt, inspect and report the verified current project position to establish a safe starting point: authoritative repository and active branch, current commit/source snapshot, relevant master/reference baseline, retained changes, build scripts/configuration, existing native/llama.cpp components, prior build/test evidence, uncommitted or unverified work where accessible, and any source/record drift. Distinguish verified facts from assumptions; identify risks and recommend the safest baseline. Never reset, revert, overwrite or discard existing work without explicit user approval. Then run a concise readiness review with PASS/FAIL/WARN/SKIP for native inputs, dependencies/toolchain compatibility, Gradle/AGP/JDK, Android SDK/build-tools, signing, required tests and release safeguards; recommend what remains to complete, fix or verify. Do not package an APK during either review. Only after the user explicitly confirms following the review may the workflow proceed. Target one Termux command that prepares dependencies, compiles the native library locally, builds the release APK and verifies integrity/output. Replace hosted-artifact dependency if direct Termux ARM64 build is feasible; self-hosted runner remains fallback only if unsuitable. Preserve signing/privacy/no-debug-APK/no-emulator/device safeguards. Never claim build success without evidence. Current script depends on a successful Actions artifact and invokes assembleRelease, so do not run it as-is. |
