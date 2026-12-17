> **Current acceptance update — 17 December 2026:** This checklist was approved on 15 December as the Foundation Test Beta baseline. On 16 December the user changed the next APK requirement: it must include a genuinely working Brain, reusing the preserved Master implementation. Therefore, the foundation checks below remain required, but the next candidate also requires genuine typed Brain responses and multi-turn conversation verification; the old exclusion of Brain applies only to the earlier foundation-only definition and is superseded for the next APK. The user also directed no debug APK: only an explicitly authorised, signed release APK may be produced for handset testing. Do not run emulator tests. Physical-device testing is user-performed on the Samsung Galaxy A14 4G (SM-A145P, 4 GB RAM). T-043 must reconcile this checklist with the live source and exact acceptance evidence before G-03 resumes.

# MYAI 2.0 — FOUNDATION TEST BETA ACCEPTANCE CHECKLIST

Date: 15 December 2026
Goal: G-03 / M2
Approved target: Foundation Test Beta
Target baseline confirmed by user: Samsung Galaxy A14 4G, 4 GB RAM, Android 15. Runtime model identifier `SM-A145P` is consistent with the MediaTek Helio G80 4G variant. Exact regional suffix/storage configuration remains unconfirmed; the 4 GB 4G baseline is sufficient for current planning.

## Acceptance boundary

This beta is a practical, installable foundation test build. Its required functional areas are Orientation, Memory, Diagnostics and Speech (text-to-speech output). Genuine AI conversation, offline inference, speech recognition/input, Learning, evolving Personality/Mood and the full integrated feature set are not required for G-03 acceptance; they remain future work, including G-16's integrated minimal-feature test app.

A feature is not accepted merely because its screen, status label or code exists. The relevant action must be exercised and its result observed. CI evidence and physical-device evidence must be reported separately.

## Required functional checks

### 1. App launch and navigation
- [ ] An explicitly authorised signed release APK builds reproducibly from the recorded source revision; do not build or provide a debug APK.
- [ ] APK installs and launches on the confirmed Samsung Galaxy A14 model (4 GB RAM).
- [ ] Home, Orientation, Memory and Diagnostics pages can be opened and navigated without a crash.
- [ ] App remains usable after navigating between pages and returning Home.

### 2. Orientation
- [ ] Five orientation questions are displayed.
- [ ] User can enter answers and save all five.
- [ ] Saved answers remain after leaving the page and restarting the app.
- [ ] A second save cannot silently overwrite the original answers in this foundation prototype.
- [ ] Empty/incomplete answers cannot be saved.

### 3. Memory
- [ ] User can create and save records in the distinct Fact, Experience and Imagination categories.
- [ ] Saved records remain after leaving the page and restarting the app.
- [ ] User can view and search saved records.
- [ ] User can export records as JSON.
- [ ] User can delete a selected record only after confirming the delete action.
- [ ] Malformed stored JSON is surfaced safely; save/delete are disabled and original stored content is not silently replaced.
- [ ] The three memory categories remain distinct.

### 4. Diagnostics
- [ ] User can generate and share a diagnostics report from the app.
- [ ] Report identifies app/build and device/Android details, available resource information, Orientation state, Memory record count, Speech readiness, recent operational event names and crash status.
- [ ] Report includes the privacy disclosure.
- [ ] Report excludes memory text, orientation answers and conversation transcripts; it must not expose credentials, account identifiers or private user content.
- [ ] Report accurately reflects the real Brain integration/runtime state; do not label it absent if present in source, and do not claim working inference until exercised on the target phone.

### 5. Speech — current scope is text-to-speech output
- [ ] Speech engine initialisation result is reflected accurately in the UI/status.
- [ ] User can request spoken output for non-empty typed text.
- [ ] On the target phone, audible speech is produced through the available Android TTS engine.
- [ ] Completion, failure and unavailable/not-ready states are handled without crashing.
- [ ] Speech controller shuts down safely when the Activity is destroyed.

## Verification evidence required

### Automated / CI
- [ ] Relevant unit tests pass for Memory repository/rules, Orientation persistence, Speech lifecycle/request policy and Diagnostics report formatting/privacy.
- [ ] The approved signed release APK build and signature verification pass.
- [ ] CI run URL/ID, source commit and artifact identity are recorded.
- Automated tests do not substitute for the device checks below.

### Physical target-device verification
- [ ] Install the exact recorded APK on the confirmed Samsung Galaxy A14 model (4 GB baseline).
- [ ] Exercise all five functional areas above on-device, including persistence across app restart.
- [ ] Confirm actual audible TTS output on the phone.
- [ ] Generate and inspect/share the diagnostics report from the phone.
- [ ] Record Android version, app version, APK/source commit, pass/fail/warn outcomes and any defects.
- [ ] Re-test any fixed failures before acceptance.

## Additional next-APK Brain acceptance — approved 16 December 2026
- [ ] The existing Master Brain implementation is reused; no placeholder or canned response is accepted.
- [ ] The approved Qwen2 1.5B Instruct GGUF Q3_K_M model is imported/validated and loads through the real llama.cpp runtime on the physical Galaxy A14 4G.
- [ ] Typed user messages produce genuine model-generated responses through the normal chat path.
- [ ] Multi-turn conversation context, streaming/Stop, errors and unavailable states behave correctly.
- [ ] Model/runtime, memory use, startup, latency, stability and offline behaviour are recorded from the physical device.
- [ ] Do not claim Brain acceptance from source presence, GGUF metadata validation, fake-engine tests or CI compilation alone.

## Explicitly outside the original Foundation Test Beta baseline
- Speech recognition / voice input.
- Speech recognition / voice input.
- Complete Learning, Personality, Mood or all-feature integrated operation.
- Secure direct cloud communication, encryption migration or full backup/recovery.

These remain future programme work; G-16 is the approved next goal after G-03.

## Current evidence state at checklist creation
- CI run #32 (run ID `49469203354`) passed Android unit tests, debug APK build and artifact upload at source commit `1e6123af7664489695d4ef978c90eef5e37c9ec3`. The uploaded artifact is `myai-2.0-debug` (artifact ID `16847105768`, 9,117,458 bytes; SHA-256 `6826bdfe1ee4fd8df3cef1e3a51dd1f21640fec608f0b9b4f92170a0fd547590`; expiry 15 March 2027).
- Existing source inspection confirms implementations for Orientation, local Memory, Diagnostics report generation and Android TextToSpeech output, plus focused unit tests.
- The above evidence does not establish physical installation, actual audible TTS, full on-device workflows or final beta acceptance.
- Current APK application ID: `com.myai.app`; version name `0.2.0`, version code `2`; min SDK 26, target SDK 35. CI artifact download: `https://api.github.com/repos/PeareMichael/MyAi-source-code/actions/artifacts/16847105768/zip` (GitHub may require sign-in).
- Physical-device smoke testing remains pending under T-004. The user has confirmed the target as Galaxy A14 4G. After a separately approved and verified artifact is available, the user installs it on that phone and reports observed outcomes. Do not mark G-03 complete until all required checks have evidence and outstanding failures are resolved or explicitly dispositioned.


## Previous candidate evidence — run #184 (15 December 2026)

- Live source branch: `PeareMichael/myai-growing-mind` / `myai-2.0-v0.2-foundation`.
- Source commit: `d12de1919c3bf01c94eee6a3d0747841103b35b8`.
- GitHub Actions run #184 (ID `49509004110`) completed successfully. Android unit tests passed; debug APK build and artifact upload passed. The Android emulator startup/instrumentation step was **skipped** by the user-approved workflow configuration, so emulator tests are not claimed as passed.
- APK artifact: `myai-2.0-debug`, artifact ID `16864645221`, 9,155,398 bytes; artifact ZIP digest `sha256:c73ed531cd4b7737ad857f8e6611cad1eb46d881a8d4b30ffa209f1138cc1af8`; expires 15 March 2027.
- APK file SHA-256 (downloaded and extracted): `77995b53548d0ab5a03b20cfcf30ef0a766e2f4f407fc59219b8335a4634b7ae`.
- Source build configuration identifies this candidate as version `0.2.2`, versionCode `4`, application ID `com.myai.app`.
- The user previously confirmed an APK download completed. Installation, launch, persistence, audible TTS and diagnostics export on the physical Galaxy A14 4G remain unverified. Historical APK evidence must not be confused with a current-source build.
- Run URL: https://github.com/PeareMichael/myai-growing-mind/actions/runs/49509004110.


## Latest automated candidate evidence — run #191 (15 December 2026)

- Source repository: `PeareMichael/myai-growing-mind` (preserved legacy repository; this record reflects existing historical build evidence and does not authorise further writes to that repository).
- Branch: `myai-2.0-v0.2-foundation`.
- Source commit: `7772c0d1fb83ad9210329ce86eafafbc273bdd16`.
- GitHub Actions run #191 (ID `49512901768`) completed successfully. Android unit tests passed; debug APK build and artifact upload passed. Emulator startup/instrumentation was skipped under the user's instruction.
- Artifact: `myai-2.0-debug`, ID `16863779843`, 9,157,421 bytes, SHA-256 `e54e10eaed48e5cf3d09e8e2abea12f9895b5d85032159ae793bf3244e51711c`; expires 15 March 2027.
- App version remains `0.2.2` (versionCode `4`), application ID `com.myai.app`.
- This is the newest CI artifact identified in the current records. The user confirmed downloading run #184, not run #191; do not assume the latest artifact has been downloaded or installed.
- Run URL: https://github.com/PeareMichael/myai-growing-mind/actions/runs/49512901768.
- This evidence establishes unit-test, debug-build and artifact-upload success only. Installation, launch, real persistence, audible TTS, Diagnostics sharing and physical Galaxy A14 behaviour remain unverified.


## Superseding next-APK requirement — 16 December 2026

The original acceptance boundary above records the Foundation Test Beta scope as approved on 15 December 2026. On 16 December 2026, the user explicitly changed the requirement for the **next APK build**: it must also include a genuinely working Brain with real model-generated responses. Therefore, do not prepare a Foundation-only APK as the next build. Retain all foundation checks in this document and add Brain acceptance from `CONVERSATION_FLOW_SPEC.md` / T-039: local model availability, genuine inference, multi-turn conversation, honest load/error states, no fake replies, and measured physical Galaxy A14 4G memory/performance/thermal behaviour. The original Foundation-only scope remains historical context, not the next-build target. This addendum does not mean Brain is implemented or that the APK build is authorised; explicit user approval is still required before packaging/providing the APK.


## Master Brain baseline correction — 16 December 2026
The previous addendum correctly changed the next-APK acceptance requirement but incorrectly implied the local runtime still needed to be created. The preserved Master source already contains the Brain stack: GGUF import/store/validation, Kotlin llama.cpp engine, C++ JNI runtime, ARM64 build and Home/chat integration. The next APK must reuse this implementation. Acceptance still requires the exact active development branch to retain the Master Brain, CI/native compilation, real model load and genuine model-generated multi-turn responses on the physical Galaxy A14 4G, plus all existing foundation checks. No physical inference is yet claimed. No APK has been built in this checkpoint.
