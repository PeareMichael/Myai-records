# MyAi 2.0 — Device Baseline Confirmation and Offline Brain Feasibility

Date: 16 December 2026

## User-confirmed device
The user confirmed that the target handset is a **Samsung Galaxy A14 4G**. The programme target baseline is now Galaxy A14 4G with 4 GB RAM. The runtime identifier previously observed, `SM-A145P`, is consistent with the MediaTek Helio G80 4G family. The exact regional suffix and storage capacity have not been independently confirmed and are not required to establish the current 4 GB 4G baseline.

This supersedes the earlier assumption that the target was a Galaxy A14 5G. Historical records are retained as historical evidence; current goals and execution tasks now use the 4G target.

## Offline Brain — initial feasibility assessment (T-007)
- Samsung's official A14 4G product listing confirms a 4 GB memory configuration and 4G LTE connectivity: https://www.samsung.com/ae/business/smartphones/galaxy-a/galaxy-a14-black-mist-64gb-sm-a145pzkdmea/
- The device family uses a MediaTek Helio G80; the 4 GB variant is documented here: https://www.o2.co.uk/help/phones-sims-and-devices/samsung/galaxy-a14-android-13/specifications
- The G80 is a modest CPU/GPU platform and the phone has only 4 GB physical RAM shared with Android. Therefore the first experiment should be deliberately small:
  - 0.3B–0.6B parameter quantised model (GGUF), preferably Q4 or smaller.
  - CPU inference as the reliable initial path.
  - 1,024–2,048 token context to constrain KV-cache memory.
  - Foreground-only short sessions; close memory-heavy apps; monitor heat and battery.
  - A 1B model is a later experimental ceiling only if the measured free RAM, load stability and thermal behaviour support it. Do not target 2B+ initially.
- llama.cpp documents Android builds and arm64 support: https://github.com/ggml-org/llama.cpp/blob/master/docs/android.md
- GGUF/model size alone does not establish runtime feasibility. The physical phone must be tested for ABI compatibility, successful load, peak memory, response speed, context stability, battery use and thermal throttling. Published speeds from other devices are not evidence for this handset.
- This is a feasibility recommendation, not a claim that a model has already run on the user's phone.

## Programme records updated
Updated and read-back verified:
- `GOALS.md`: active device references changed to Galaxy A14 4G.
- `TASKS.md`: T-004 target confirmed; T-007 updated with the 4G/4 GB feasibility baseline and cautious initial model envelope.
- `BETA_ACCEPTANCE.md`: target baseline confirmed; physical test remains pending.
- `RECOVERY.md`: recovery baseline and T-004 status reconciled.
- `MASTER_RECORD.md` and `TIMELINE.md`: confirmation recorded.

## Unchanged boundaries and next work
- G-03 remains the active goal; G-16 remains next.
- No source code was changed in this device-baseline update.
- No APK was built or installed; no emulator or physical-device tests were performed.
- A debug APK build still requires the user's explicit approval.
- Continue with T-007 runtime/integration planning, then T-008 minimum end-to-end conversation flow. Physical performance validation waits until an approved APK/runtime test can be installed on the phone.

## Source integration inspection
Current source at the checkpoint remains `PeareMichael/MyAi-source-code` branch `main`, HEAD `c5249611f4250b06ad94dcdcfe9cdba828577301`. The Android project is one Kotlin/Jetpack Compose app module, `minSdk 26`, `compileSdk 35`; it currently has no NDK/CMake/JNI integration or local inference runtime dependency. The manifest has no Internet permission, consistent with the local-only preview and current no-network design. Integrating llama.cpp would be a material native-runtime change requiring NDK/CMake/JNI setup and arm64-v8a packaging; it has not been implemented or approved in this assessment.

T-007's feasibility assessment is now complete. Its implementation-level runtime benchmark is deferred until an approved physical-device integration test. This is not evidence that any model has been loaded or run on the phone.

## T-008 — minimum conversation flow specification
Created and read-back verified `CONVERSATION_FLOW_SPEC.md`. It defines bounded multi-turn input, a conversation coordinator, policy-scoped Memory retrieval, provider-neutral local Brain adapter, honest unavailable/error states, optional TTS, controlled Memory writes, separation of session history from persistent Memory, protected Identity and privacy-safe Diagnostics. It includes acceptance tests and explicitly distinguishes the later genuine Brain work from G-03 Foundation Test Beta. T-008 is marked specification complete; implementation remains later work and is not authorised by the specification alone.


## Superseding next-APK priority — 16 December 2026
The user explicitly instructed that the next MyAi 2.0 APK must include a genuinely working Brain. This supersedes the earlier plan to deliver a Foundation-only APK and defer Brain. T-039 now tracks local runtime/model selection, integration through T-008, real response/multi-turn tests, model delivery, CI and physical Galaxy A14 4G verification. The Foundation acceptance checks remain required alongside Brain. The current source still has no inference runtime; no Brain implementation or APK build is claimed. APK packaging still requires explicit user approval. `GOALS.md`, `TASKS.md`, `DECISIONS.md`, `TIMELINE.md`, `MASTER_RECORD.md`, `BETA_ACCEPTANCE.md` and `CONVERSATION_FLOW_SPEC.md` were updated to align with this decision.
