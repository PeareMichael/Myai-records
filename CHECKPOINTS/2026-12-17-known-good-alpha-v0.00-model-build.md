# Known-good build baseline — MyAi://Alpha V 0.00 with bundled offline model

**Recorded:** 17 December 2026  
**Purpose:** Preserve the earlier working/installable MYAI build identified by the user as the version with the installed language model. This is a protected reference for Goal 0 and future comparisons, not a claim that the APK has been reinstalled or re-tested on the phone today.

## Exact source baseline

- Repository: `PeareMichael/myai-growing-mind`
- Original branch: `alpha-local-mind-engine`
- Preserved baseline branch: `known-good/myai-alpha-v0.00-with-bundled-model`
- Exact commit: `48a972b288dfe88d1b622a1169c826e10ff44f79`
- Source commit: https://github.com/PeareMichael/myai-growing-mind/commit/48a972b288dfe88d1b622a1169c826e10ff44f79
- Build run: https://github.com/PeareMichael/myai-growing-mind/actions/runs/49502344514
- Workflow: `.github/workflows/android-build.yml`
- APK artifact: `MyAi-Alpha-V-0.00-APK`
- Artifact ID: `16861650778`
- Artifact SHA-256: `1f9b76324a52e16106d562844f2b6d32cdf7c12206bb5c01a926d654cdada296`
- Artifact size: 269,156,077 bytes
- Artifact created: 15 December 2026
- Artifact expiry shown by GitHub: 15 March 2027

## Why this is the selected model build

At the exact source commit:
- `app/build.gradle.kts` configures a pre-build task to download `SmolLM2-360M-Instruct-Q4_K_M.gguf` into app assets and refuses to continue if the model is incomplete.
- The APK packages GGUF assets without compression.
- The Android workflow runs `assembleDebug`, then explicitly checks that the APK contains `assets/SmolLM2-360M-Instruct-Q4_K_M.gguf`, `lib/arm64-v8a/libmyai_native.so` and `lib/armeabi-v7a/libmyai_native.so`.
- The workflow run completed successfully and uploaded the named 269 MB APK artifact.
- `LocalModelInstaller.kt` also describes a separate app-private model-download path; the APK build itself is configured to bundle the model.

## Evidence boundaries

**Verified from GitHub:** exact source commit, successful workflow run, APK artifact metadata and SHA-256, source build configuration, and workflow checks for bundled model/native libraries.

**Newly verified on 17 December 2026:** downloaded the exact Actions artifact ZIP for artifact ID `16861650778`. Its SHA-256 is `1f9b76324a52e16106d562844f2b6d32cdf7c12206bb5c01a926d654cdada296`, matching the recorded artifact digest. The ZIP contains `app-debug.apk` (276,613,069 bytes); extracted APK SHA-256 is `ad528408bb9f26e72064a600739f956f81dc5e9e037564a5f57f9dadff359663`. Inspected the APK archive and verified it contains `assets/SmolLM2-360M-Instruct-Q4_K_M.gguf` (270,590,912 bytes), `lib/arm64-v8a/libmyai_native.so`, `lib/armeabi-v7a/libmyai_native.so` and `AndroidManifest.xml`. This verifies the binary package contents, not installation, launch, runtime model load or inference.

**Still not verified:** installing this exact artifact on the user's phone, launching it, loading the bundled model at runtime or exercising inference. The user identifies this as the previously working installed-model build; preserve that historical user confirmation without upgrading it into a fresh device-test claim.

**Durable retention limitation:** an upload of the extracted APK to the ChatGPT Library was attempted but rejected because the Library storage limit has been reached. The extracted APK is available in the current conversation workspace for the user to save locally, but this does not yet establish a durable Library or release archive. The original GitHub Actions artifact still expires 15 March 2027.

## Preservation rule

Treat the preserved branch and exact commit above as read-only known-good reference. Do not merge, reset, overwrite, delete or rebase it. Future development must proceed on a separate working branch and be compared against this baseline. Retain the artifact ID and digest; the Actions artifact is temporary and should be copied to durable release/file storage before its expiry if the original APK binary must remain available long-term.

## Next use in Goal 0

Use this build as the comparison baseline when reviewing later MYAI versions: identify what changed, what improved, what regressed, and which existing functionality/model integration should be reused rather than rebuilt.
