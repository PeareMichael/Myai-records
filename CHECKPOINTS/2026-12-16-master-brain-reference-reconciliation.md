# MYAI 2.0 — Master Brain reference reconciliation checkpoint

**Date:** 16 December 2026  
**Status:** Saved; source inspection and branch comparison completed. Continue from this checkpoint.

## Permanent source reference
- Repository: `PeareMichael/myai-growing-mind`
- Preserved Master branch: `myai-2.0-v0.2.2-master`
- Saved Build 4 snapshot commit: `60e99d339afc9d6c603f8d24279606e62203bbc0`
- Current Master branch tip observed: `8e1cd51f6c849fe95c8ebb3daed7ce9373eef878` (three commits ahead of saved snapshot; the inspected additions are Master-record/checkpoint documentation).
- Active development branch: `myai-2.0-v0.2-foundation`
- Current development HEAD observed: `82e51218b6a0e399698f4f970c5b6f3affd9ee02`
- The separate repository `PeareMichael/MyAi-source-code` on `main` is NOT the source baseline. Earlier inspection of it caused the incorrect conclusion that no Brain runtime was integrated. Do not use it as a substitute for the saved Master.

## User-approved direction
- The next APK must include the Brain.
- Always use the preserved Master build as the reference.
- Preserve the Master; make development changes on the active development branch only.
- Reuse existing working components; do not recreate the Brain stack.
- No APK build/package until the user explicitly approves the build. No debug APK unless explicitly approved.
- Physical target: Samsung Galaxy A14 4G, 4 GB RAM baseline.

## Master Brain implementation verified in source
The Master contains 108 tracked files and includes:
- `BrainContract.kt`, `BrainRules.kt`, `ConversationCoordinator.kt`.
- `BrainModelStore.kt`, private GGUF model import/storage and integrity/metadata validation.
- `LlamaCppBrainEngine.kt`, Kotlin adapter with serial worker, load/unload lifecycle, streamed generation and cancellation.
- `app/src/main/cpp/llama_jni.cpp` and `CMakeLists.txt`, JNI bridge and CPU llama.cpp native build.
- `third_party/llama.cpp` Git submodule, pinned per `docs/OFFLINE_BRAIN_PLAN.md` to `08c00f2becc85024ef5cb4d705e402bf9a65b0a0`.
- ARM64-only ABI configuration, NDK 27.2.12479018 and CMake 3.22.1.
- MainActivity/Home chat wiring, GGUF picker/import, model loading/status, streamed responses and stop/cancel.
- Tests for Brain contracts/rules, model integrity, GGUF metadata and conversation coordination.

This establishes substantial source implementation, NOT successful real model inference on the physical phone.

## Development branch comparison
- Development tree: 110 tracked files.
- Tree comparison against current Master: 12 paths differ.
- Brain runtime, JNI, model store, CMake, Gradle app build configuration and other core Brain files have matching blob SHAs between branches.
- Meaningful Kotlin differences:
  - `MainActivity.kt`: development branch adds `SettingsPageScrollPolicy` handling for nested settings scrolling; it has a corresponding `SettingsPageScrollPolicyTest.kt`.
  - `ConversationCoordinator.kt`: development branch adds a saved-record name/term matching instruction to the rendered system context; its coordinator tests differ accordingly.
- Other differences are project memory/changelog/command/checkpoint and build-protocol documentation, plus the corresponding test and command-centre spec.
- No broad Brain rewrite or missing runtime gap was found in this comparison.

## CI evidence
- Exact development HEAD `82e51218b6a0e399698f4f970c5b6f3affd9ee02`.
- GitHub Actions run #679, ID `49925741345`: completed successfully on that exact HEAD.
- Workflow steps include native Brain build (`externalNativeBuildRelease`), release Kotlin compilation, Android JVM unit tests and Android test-source compilation.
- Run #679 produced no Actions artifact; it did NOT package an APK.
- Run: https://github.com/PeareMichael/myai-growing-mind/actions/runs/49925741345

## What remains unverified
1. Whether the exact approved GGUF model file is present, supported and passes the native model load on the Galaxy A14 4G.
2. Genuine model-generated replies through the normal Home chat, including streamed output and stop/cancel.
3. Multi-turn context in real inference, plus permitted Identity/Personality/opt-in Memory effects.
4. Model load failure/recovery, lifecycle and out-of-memory handling on the actual handset.
5. Real RAM usage, generation speed, thermal/battery behaviour and sustained stability on the Galaxy A14 4G.
6. Next signed APK preparation and artifact verification, which remain separate from CI source compilation and require explicit user approval at the build gate.

## Continue from here — no repeat baseline work
1. Keep Master branch `myai-2.0-v0.2.2-master` as the permanent comparison reference and development branch `myai-2.0-v0.2-foundation` as the working branch.
2. Inspect the full diff for the two meaningful Kotlin deltas and associated tests; preserve both unless a demonstrated regression is found.
3. Audit the existing Master Brain against the approved conversation-flow and next-APK acceptance criteria. Identify only real gaps; do not reimplement the runtime.
4. Review the latest exact-head CI/workflow and signed-release gates; establish whether the approved Qwen2 GGUF target/model provisioning path is ready.
5. Present only any material source change proposal required by the approved Build & Verification Protocol; do not bypass its implementation/inspection gates.
6. Keep all records consistent with this checkpoint and report evidence/status honestly.

**Important correction:** Earlier notes in the records repository stated that the app had no inference runtime and that Brain integration needed to be created. Those statements were based on the wrong repository and are superseded by this checkpoint. The correct status is: Brain infrastructure and chat wiring already exist in the preserved Master; exact model load/genuine inference and handset acceptance remain unverified.


## Additional audit — crash recovery, settings scroll and Data Report
- The development branch includes a SettingsPageScrollPolicy in MainActivity.kt; Identity and Personality pages are excluded from the outer vertical-scroll host because they manage their own scrolling. SettingsPageScrollPolicyTest.kt covers the settings menu, Identity/Personality and other secondary pages. This is a targeted source fix for the previously reported Compose nested-scroll crash candidate. It has exact-head CI coverage, but the original triggering page/device stack has not been reproduced and the physical crash is not yet declared fixed.
- The Master contains StartupRecoveryStore: an early startup-in-progress marker, allowlisted startup stages, bounded exception stack report (exception message omitted), recovery screen, explicit share and retry cleanup. JVM tests cover interrupted startup detection, privacy/bounds and retry cleanup. This is recovery/reporting, not prevention of every crash.
- The Master contains DiagnosticsReportBuilder and the development MainActivity exposes a separate Generate Data Report action. It creates a privacy-bounded text report with app/device details, capability status, recent event names, latest automated test report, retained local test summaries and bounded last-crash evidence; the action writes a local copy and opens Android's share chooser. It explicitly excludes conversation text, Memory contents, orientation answers, audio/transcripts, contacts, location, account identifiers, serial/IMEI and credentials.
- The separate saved startup crash report action can include an interrupted-startup marker even when no Java/Kotlin exception was captured. Data Report itself includes the bounded last-crash file.
- Current tests cover the report formatter, automated test summaries, startup recovery store and privacy helpers. The tree does not show a dedicated end-to-end Android test proving that the Data Report chooser successfully shares on the Galaxy A14. Actual sharing and physical-device behaviour remain pending.
- The development ConversationCoordinator.kt adds a system-context instruction to actively check matching saved name/term records and attribute them as user-saved rather than independently verified; the modified unit test checks the instruction is present. This is a source-level prompt/context change, not proof that real inference now recalls the record correctly.
- Next audit sequence: inspect exact diff/test intent for the two development Kotlin changes; then review the approved Qwen2 model target and JNI prompt-template handling, identify any documentation/runtime mismatches, and only propose material changes through the approved protocol.


## Approved model target and source/documentation mismatches
- The preserved Master’s approved model target is **Qwen2 1.5B Instruct, GGUF Q3_K_M**, CPU-only llama.cpp, 2,048-token context and four native threads. The earlier 0.3B–0.6B suggestion in the records was a general feasibility recommendation and is superseded for the Master-based build. T-007 and MASTER_RECORD.md have been corrected and read back.
- Model weights are not bundled in the APK: the existing app provides user-selected GGUF import into app-private storage, validates the file, and then loads it. The next APK can include the Brain runtime and import/load capability, but a compatible GGUF model file must be imported before local chat can generate responses.
- Master docs/OFFLINE_BRAIN_PLAN.md contains stale summary text: it calls the handset a Galaxy A14 5G (the user's confirmed target is 4G) and says JNI falls back to a generic role prompt. Actual llama_jni.cpp uses the model's embedded chat template and returns an error/empty prompt if it cannot format it; it deliberately does not use a generic fallback. The older sections of that plan also contain historical statements that the Brain is not implemented. Correct the development-branch documentation during a future approved documentation change; do not modify the preserved Master.
- The pinned llama.cpp submodule gitlink is 08c00f2becc85024ef5cb4d705e402bf9a65b0a0. The source has a Qwen2 GGUF metadata validator, but structural metadata validation does not prove exact model/tokenizer/tensor compatibility or successful load.
- Current status therefore: Brain source and CI are present; the intended model remains to be supplied/imported and tested; physical-device inference is still PENDING.
