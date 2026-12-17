# MYAI 2.0 — G-00 Foundation Checkpoint and Handover

**Checkpoint date:** 17 December 2026  
**Status:** **G-00 COMPLETE — final checkpoint and governing records read-back verified; GitHub Free-plan limitation retained as an explicitly accepted residual risk.**  
**Current active goal:** G-00 — MYAI 2.0 Project Reorganisation  
**Next app-delivery goal:** G-03 after G-00  
**Authoritative records repository:** `PeareMichael/Myai-records`, branch `main`  
**Private development repository:** `PeareMichael/myai-growing-mind`

## 1. Current task status

| Task | Status | Outcome |
|---|---|---|
| T-041 — repository/source audit and operating/recovery design | **Completed with accepted exception** | Inventory, repository roles, recovery design and Alpha artifact verification are complete. User explicitly chose to retain GitHub Free and accept the lack of technical branch protection as a documented residual risk (ISS-001 remains open). User-confirmed local APK retention resolves the save action under ISS-003; on-device checksum verification remains optional. |
| T-042 — reconcile tasks, decisions, ideas and records | **Completed** | Current authority corrected, duplicate IDs resolved, 48 task rows verified unique, command/goal/acceptance/idea references reconciled, dependency-led order recorded. |
| T-043 — source/build baseline and Sketchware compatibility | **Completed** | Source inventory, requirement/test map, compatibility matrix and baseline report created and read-back verified. T-039 Master comparison refreshed. |
| T-044 — final checkpoint and handover | **Completed** | Final checkpoint, task register, issue register and goal/authority records read back successfully. G-00 is closed with ISS-001 retained as an accepted technical residual risk, not a technical resolution. |

**G-00 is complete with an accepted exception:** the user explicitly chose GitHub Free and accepted procedural archive protection instead of paying for technical branch protection. ISS-001 remains open as an accepted residual risk and must never be described as technically resolved. The user confirmed the historical Alpha V0.00 APK is saved in phone Downloads (ISS-003 USER-SAVED); the transferred copy checksum has not been independently verified. Final G-00 closure is subject to read-back verification.

## 2. Repository roles and exact baselines

### Authoritative programme records
- Repository: `PeareMichael/Myai-records`
- Branch: `main`
- Records HEAD at checkpoint preparation: `1dcc542c9e447c6ffb91024bbb80c239f71222ee`
- Core records: `GOALS.md`, `TASKS.md`, `DECISIONS.md`, `MASTER_RECORD.md`, `RECOVERY.md`, `TIMELINE.md`, `G00_ISSUES_REGISTER.md`.

### Private development source
- Repository: `PeareMichael/myai-growing-mind`
- Active branch: `myai-2.0-v0.2-foundation`
- Current branch HEAD: `bf438fdd47052340a1c54bb3db6efd301143cfcf`
- Audited implementation/source-code snapshot: `924bf3091c09e15e6833a3a07857373b17d5e828`
- Commits after the audited implementation snapshot are documentation-only; compare from `924bf...` to `bf438f...` reports no `app/` source changes.
- Preserve the current branch history. No source migration or destructive refactor has occurred during G-00.

### Master reference
- Branch: `myai-2.0-v0.2.2-master`
- Tip: `8e1cd51f6c849fe95c8ebb3daed7ce9373eef878`
- Preserve unchanged. GitHub reports `protected: false`.

### Known-good historical Alpha V0.00 source
- Original source commit: `48a972b288dfe88d1b622a1169c826e10ff44f79`
- Preserved branch: `known-good/myai-alpha-v0.00-with-bundled-model`
- GitHub reports `protected: false`; it is procedurally treated as read-only but not technically protected.
- Do not merge, reset, rebase, delete or overwrite this branch.

### Public source/release candidates
- `PeareMichael/MyAi-source-code`, main commit `c5249611f4250b06ad94dcdcfe9cdba828577301`: 45 blobs, 17 Kotlin production files, no Brain/llama.cpp/ConversationCoordinator or Identity/Personality source. This is an earlier/incomplete publication snapshot, not the current source of truth.
- `PeareMichael/MyAi-2.0-beta`: inspected root contains only README.md (838 bytes); no release artefact evidenced.

## 3. Master and development comparison

- Active development is 91 commits ahead and 3 commits behind Master at the comparison recorded in the baseline report.
- 24 files differ overall. Only two production Kotlin files differ: `MainActivity.kt` (settings scroll behaviour) and `ConversationCoordinator.kt` (saved-memory retrieval/attribution), with corresponding tests.
- The native Brain contract, GGUF model store/validator, Kotlin llama.cpp engine, C++ JNI adapter, CMake setup and pinned llama.cpp submodule are unchanged between Master and active development.
- The 3 Master-only commits are project-memory/documentation changes.
- This supports reusing the existing Master Brain implementation; do not rebuild it unnecessarily.
- The exact comparison and source details are in `docs/G00_SOURCE_BUILD_BASELINE_REPORT.md` in the private development repository.

## 4. Source/build/test evidence

The audited implementation tree has:
- 38 Kotlin production source files.
- 28 JVM unit-test source files.
- 2 Android instrumentation test source files.
- C++/CMake JNI integration and pinned llama.cpp submodule `08c00f2becc85024ef5cb4d705e402bf9a65b0a0`.
- One Gradle `:app` module; Jetpack Compose UI.
- minSdk 26; compile/target SDK 35; Java/Kotlin 17; NDK 27.2.12479018; CMake 3.22.1; ARM64-only ABI filter.

**Last successful app-source CI evidence:** run #679, ID `49925741345`, on commit `82e51218b6a0e399698f4f970c5b6f3affd9ee02`. It passed native Brain compilation, Kotlin release compilation, JVM unit tests and Android instrumentation test-source compilation. It did not build/upload an APK or run emulator tests. The 19 commits from that tested SHA to implementation snapshot `924bf...` changed documentation only, so run #679 validates the same application source code as the audited implementation snapshot.

**Latest exact-head CI evidence:** run #732, ID `50126888864`, on docs-only head `bf438fdd47052340a1c54bb3db6efd301143cfcf`, failed before job steps. Job response had `steps: null` and `logs_url: null`. Runs #699–#732 repeatedly show the same pre-step failure pattern. Root cause is unconfirmed; no source compile/test step was executed. Do not call this a source-code failure or assume billing is the cause without owner-side evidence.

## 5. Feature and requirements evidence

Read-back-verified private source documents:
- `docs/G00_FEATURE_MODULE_INVENTORY.md`
- `docs/G00_REQUIREMENTS_TO_SOURCE_TEST_MAP.md`
- `docs/G00_SKETCHWARE_COMPATIBILITY_MATRIX.md`
- `docs/G00_SOURCE_BUILD_BASELINE_REPORT.md`
- `docs/G00_REPOSITORY_AND_RECOVERY_WORKFLOW.md`

Key findings:
- **Brain:** real GGUF/llama.cpp/JNI architecture and model import/validation are present. Current development app imports a user-selected GGUF into app-private storage; it does not bundle the target Qwen2 model. Context is configured for 2,048 tokens and 4 native threads. Qwen2 1.5B Instruct Q3_K_M runtime load/inference on the target phone remains unverified.
- **Historical Alpha:** Alpha V0.00 is a separate build with a bundled SmolLM2-360M GGUF. Do not conflate its verified package contents with the current Qwen2 Brain target.
- **Conversation:** coordinator, streaming/cancel paths and local JSON history repository exist; end-to-end real-Brain UI flow and device restart/restore remain unverified.
- **Memory:** repository, rules and default-off/read-only Brain context provider exist.
- **Identity:** profile/repository/rules and default-off context provider exist.
- **Personality:** static profile (description, tendencies, preferences) and default-off context provider exist. No gradual adaptive/evolving-personality engine is present (ISS-014).
- **Mood:** no production module or tests found in the audited source.
- **Orientation:** rules and saved-answer flow exist; full device/UI acceptance remains unverified.
- **Speech:** Android TextToSpeech exists; speech recognition/voice input is not integrated.
- **Diagnostics/Data Report and startup recovery:** source and unit-test coverage exist; actual device export/recovery remains unverified.
- **Privacy:** current manifest has no INTERNET or RECORD_AUDIO permission. Conversation history is app-private JSON but is not encrypted at rest (ISS-015).
- **Visuals:** approved grey-slate/blue-accent direction conflicts with teal tokens still in `MyAiOriginalSkin.kt` (ISS-013).
- **Testing:** source/test files exist; CI run #679 passed on the same app source snapshot; current exact-head CI is blocked before steps; no emulator or physical-device testing was performed by ChatGPT.

## 6. Sketchware Pro compatibility decision

Sketchware Pro remains the approved app-building environment. The compatibility map classifies:
- Compose UI/screens: rebuild-required.
- Pure Kotlin/domain rules and local persistence: potentially portable/adaptable.
- Android TTS, SAF/file import and diagnostics: adaptable but require proof.
- llama.cpp C++/CMake/JNI Brain: native-library dependent and **high risk**.
- Large GGUF asset/storage and project export/import: unverified.

Official docs confirm Kotlin support for minApi26 and Local Library support. They do not document direct Compose/Gradle import or full JNI/NDK project support. Upstream full JNI/NDK support request #1904 was closed as not planned. This is a major risk signal, not proof that prebuilt ARM64 `.so` packaging is impossible.

**Required proof gate before migration:** record the installed Sketchware Pro version; round-trip a disposable project; compile a small Kotlin class; package a harmless prebuilt ARM64 test `.so`, load it and call a JNI function; test large-file import/private storage and TTS. If JNI fails, stop and request a user decision. Do not replace the Brain with a fake, cloud service or unrelated runtime.

## 7. Known-good Alpha V0.00 APK preservation

The exact Actions artifact ZIP for artifact ID `16861650778` was downloaded and verified:
- ZIP SHA-256: `1f9b76324a52e16106d562844f2b6d32cdf7c12206bb5c01a926d654cdada296`.
- Extracted APK: 276,613,069 bytes.
- APK SHA-256: `ad528408bb9f26e72064a600739f956f81dc5e9e037564a5f57f9dadff359663`.
- Verified contents: `assets/SmolLM2-360M-Instruct-Q4_K_M.gguf` (270,590,912 bytes), `lib/arm64-v8a/libmyai_native.so`, `lib/armeabi-v7a/libmyai_native.so` and `AndroidManifest.xml`.

No fresh install, launch, model load or inference test was performed. The ChatGPT Library upload failed because the user's Library storage limit is full. The verified APK was shared through a temporary conversation download link; the user must save it locally or free Library space for a durable copy. The original GitHub Actions artifact expires **15 March 2027**.

## 8. Current outstanding issues

The single authoritative register is `G00_ISSUES_REGISTER.md` (15 items). Highest priority:
- **ISS-001:** Alpha and Master reference branches both report `protected: false`. User chose GitHub Free and accepted this as a documented technical limitation. Archive branches are procedural recovery refs only; preserve all four refs unchanged and verify their SHAs periodically. Do not imply enforcement.
- **ISS-002:** GitHub Actions runner/job startup failures; root cause unconfirmed. Do not assume billing. If the user confirms an Actions billing restriction, Termux may be considered only for local build/test tasks GitHub cannot perform, while preserving Sketchware Pro as the app-building environment.
- **ISS-003:** User confirmed the verified Alpha V0.00 APK is saved in phone Downloads; transferred-copy checksum remains unverified (user-save action satisfied).
- **ISS-004:** Installed Sketchware Pro version and prebuilt ARM64 JNI/GGUF proof remain unknown.
- **ISS-007:** Real Qwen2 model inference on the target phone remains a later G-03 acceptance item.
- **ISS-013:** approved blue-accent/source-teal discrepancy.
- **ISS-014:** static-only Personality profile versus later evolving-Personality requirement.
- **ISS-015:** local conversation JSON history is not encrypted at rest; deferred to security/privacy goal.

Other mirror/release, backup, future-goal and acceptance issues are recorded in the register with priorities, owners and criteria.

## 9. Current user-approved constraints and decisions

- G-00 is the current active programme goal. G-03 is the next app-delivery priority after G-00; G-16 follows G-03.
- Sketchware Pro is the selected Android app-building environment. No direct import/migration is assumed.
- GitHub is preferred for repository/source/record work. Termux is reserved for tasks that cannot be done through GitHub or Sketchware Pro, including device-local build/test only when needed.
- Target device: Samsung Galaxy A14 4G (SM-A145P), 4 GB RAM, Android 15.
- No emulator testing. Physical-device tests are performed by the user.
- No new APK may be built/provided without explicit user approval; no debug APK. Next app candidate must include a genuinely working Brain.
- Preserve all source, Master branches, historical records, user data and approved decisions. No destructive cleanup or source replacement during G-00.
- The archived Goal Model must not be used.
- Pocket Dude remains paused unless the user explicitly says “carry on with Pocket Dude”.

## 10. Exact next actions and closure gates

1. **User action — protect the reference branches:** in GitHub repository Settings, create branch protection/ruleset coverage for `known-good/myai-alpha-v0.00-with-bundled-model` and `myai-2.0-v0.2.2-master`, preventing deletion and force-push and restricting updates. Then the assistant can re-read the branch protection status and verify it.
2. **User action — retain the APK:** download the verified Alpha V0.00 APK from the conversation link to durable storage, or free Library capacity and request another upload attempt. Keep the recorded SHA-256 to verify the copy.
3. **After those actions:** re-verify ISS-001/ISS-003, update this checkpoint and close G-00 if all criteria pass.
4. **Then begin G-03:** start with the existing Master Brain, the current source snapshot and the Sketchware JNI proof gate. Ask for the installed Sketchware Pro version when beginning that proof.
5. Do not build an APK, migrate source, change signing, or run emulator tests without the required user approval/instruction.

**Handover rule:** On resume, query live branch heads and workflow runs again. Use this checkpoint together with TASKS.md and G00_ISSUES_REGISTER.md; do not rely on old source SHAs or historical status statements.


## Addendum — Sketchware Pro v7 confirmation

**User confirmation received:** the installed app-building environment is **Sketchware Pro v7**. This confirms the major version only; the exact v7 point/build number and release channel have not yet been read from the app's About/version screen.

The following compatibility/recovery records were updated and read-back verified to reflect this:
- `myai-growing-mind/docs/G00_SKETCHWARE_COMPATIBILITY_MATRIX.md` — commit `17ce83ae0f8eb82c671b6177f5daaec5342cc06a`.
- `myai-growing-mind/docs/G00_REPOSITORY_AND_RECOVERY_WORKFLOW.md` — commit `1acedd99743c33b4fd0b1ed16ab2fa33952a96c5`.
- `Myai-records/G00_ISSUES_REGISTER.md` — commit `49bd8a3c55c506f0cf18c9245ce5a39efe19e476`.

This does **not** prove Sketchware compatibility. The disposable project round-trip, Kotlin/library, prebuilt ARM64 JNI, and large-file/private-storage tests remain unperformed. No migration or APK build is authorised or claimed. G-00 remains blocked by ISS-001 (GitHub branch protection) and ISS-003 (durable preservation of the recovered historical Alpha APK).


## 10. GitHub free-plan preservation fallback — 17 December 2026

The user reported GitHub's warning that branch-protection rules on this private repository are not enforced unless upgrading to a Team or Enterprise organization account. The user approved a no-upgrade fallback. Two additional archive branches were created in `PeareMichael/myai-growing-mind` and verified by reading the repository branch list:

- `archive/myai-2.0-v0.2.2-master` -> `8e1cd51f6c849fe95c8ebb3daed7ce9373eef878` (matches original Master reference commit).
- `archive/known-good-myai-alpha-v0.00-with-bundled-model` -> `48a972b288dfe88d1b622a1169c826e10ff44f79` (matches original known-good Alpha source commit).

This adds convenient recovery refs but is not branch protection: both archive refs report `protected: false`, and they can still be modified or deleted. The user explicitly confirmed: **keep GitHub Free**. Do not upgrade, change repository visibility or represent this fallback as equivalent enforcement. ISS-001 remains open as an accepted technical limitation. ISS-003's user-save action is satisfied: the user confirmed the APK is in phone Downloads; only the transferred-copy checksum remains unverified. No application source was changed.
