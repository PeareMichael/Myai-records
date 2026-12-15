# MYAI 2.0 — CONTINUATION CHECKPOINT
Date: 15 December 2026
Status: G-03 remains active. APK run #184 is verified and downloaded by the user. Focused Orientation and Speech policy improvements are committed; run #191 has passed unit tests and is building the APK.

## Current goal and sequence
- Active goal: G-03 / M2 — Foundation Test Beta for Samsung Galaxy A14 5G (4 GB RAM baseline).
- Approved next goal: G-16 — integrated test app with basic working versions of Brain, Memory, Personality, Mood, Orientation/Identity, Body/UI, Speech and Diagnostics/Recovery. G-16 does not replace G-03.
- G-03 acceptance requires Orientation, Memory, Diagnostics and Speech text-to-speech output. Genuine AI conversation/offline Brain is excluded from G-03 acceptance.
- User issued /continue. Continue authorised G-03 work until a genuine user action or decision is required.

## Current source state
- Source repository: `PeareMichael/myai-growing-mind`.
- Active branch: `myai-2.0-v0.2-foundation`.
- Latest branch HEAD: `7772c0d1fb83ad9210329ce86eafafbc273bdd16`.
- Latest application source changes are in commit `8d95c726de0ef98be35973221aa18f4334d51a97`; the later `7772...` commit refreshes `docs/SOURCE_CODE_MAP.md`.
- Current build configuration: application ID `com.myai.app`, version `0.2.2`, versionCode `4`, min SDK 26, target SDK 35.

## Verified APK evidence
- GitHub Actions run #184, ID `49509004110`, source commit `d12de1919c3bf01c94eee6a3d0747841103b35b8`, completed successfully.
- Android unit tests passed; debug APK build and artifact upload passed.
- Emulator instrumentation was skipped under the user's approved workflow setting. It is deferred, not passed.
- Artifact: `myai-2.0-debug`, ID `16864645221`, 9,155,398 bytes; ZIP digest `sha256:c73ed531cd4b7737ad857f8e6611cad1eb46d881a8d4b30ffa209f1138cc1af8`; expiry 15 March 2027.
- Downloaded APK path `/mnt/data/MyAI-2.0-debug.apk` was verified in the runtime. APK SHA-256: `77995b53548d0ab5a03b20cfcf30ef0a766e2f4f407fc59219b8335a4634b7ae`.
- User confirmed the download completed. Physical installation and testing on the Galaxy A14 5G remain outstanding. Do not claim G-03 complete.

## G-03 work performed in this continuation
- Read live `TASKS.md`, `BETA_ACCEPTANCE.md`, `RECOVERY.md`, `MASTER_RECORD.md`, the source map and current source.
- Updated `TASKS.md` to record run #184, the downloaded APK, the physical-device action required, and the remaining automated-test gaps. Read-back verified.
- Updated `BETA_ACCEPTANCE.md` with exact run #184, commit, artifact and APK hash; clarified emulator and physical-device evidence. Write completed; read-back still to be checked.
- Added `core/orientation/OrientationAnswerRules.kt`, integrated it into `MainActivity.kt`, and added five JVM tests covering five-answer restore, malformed/missing JSON, completion, JSON round-trip and input length.
- Added `core/speech/SpeechTextPolicy.kt`, integrated it into `SpeechController.kt`, and added four JVM tests covering blank/trimmed text, request length, ready/released guard and TTS request result handling.
- Updated `docs/SOURCE_CODE_MAP.md` for new helpers/tests and version 0.2.2. All source files were fetched back and their content/paths verified.
- Updated `TASKS.md` T-005 to record these test additions as pending CI; read-back verified.
- These changes do not yet test Android SharedPreferences persistence directly or TextToSpeech engine callbacks/resource release directly; physical TTS remains under T-004.

## Current CI validation
- Workflow run #191, ID `49512901768`, URL: https://github.com/PeareMichael/myai-growing-mind/actions/runs/49512901768.
- Run head commit: `7772c0d1fb83ad9210329ce86eafafbc273bdd16`.
- Latest observed state: Android unit tests passed; emulator instrumentation skipped as requested; debug APK build is in progress; upload is pending. No final run conclusion or new artifact is claimed yet.
- Runs #186–#190 were cancelled as subsequent commits superseded them; run #191 is the consolidated validation.
- Do not make further source-branch commits while #191 is running unless a real failure requires a fix.

## Outstanding tasks
1. Poll run #191. If successful, verify test step, APK build and artifact upload; download/extract and hash the new APK; then update T-005, T-004, BETA_ACCEPTANCE and this checkpoint with verified evidence. If it fails, inspect the failing step, fix the specific issue and rerun.
2. Provide the newest verified APK to the user. The earlier run #184 APK is superseded once a newer validated APK exists.
3. User must install the latest APK on Samsung Galaxy A14 5G and report results for app launch/navigation, Orientation save/restart, Memory categories/persistence/export/delete/corruption, audible TTS, Diagnostics privacy/export and offline status.
4. Continue remaining G-03 interface/report verification and automated test gaps only where useful; keep CI and physical-device evidence distinct.
5. Do not start G-16 until G-03 acceptance is complete.

## Boundaries and preferences
- User requested skipping emulator tests. Keep emulator instrumentation opt-in; do not turn it back on or claim it passed.
- Do not add an Orientation Skip button without explicit approval.
- Preserve grey-slate-and-blue UI and animated blue speech wave.
- Samsung Galaxy A14 5G is the target device.
- L3 is deactivated; Pocket Dude remains paused; do not resume either.
- The archived Goal Model must not be used.
- ChatGPT is the primary development workspace; GitHub is the approved external source/records exception.
- Verify every substantive GitHub write by fetching it back. Be transparent about completed, pending and unverified work.
- No background work is claimed between messages.
