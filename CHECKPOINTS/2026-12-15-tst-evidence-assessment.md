# MYAI 2.0 — TST TESTING AND VERIFICATION CHECKPOINT

Date: 15 December 2026
Owner: TST — Testing and Verification
Status: Operational baseline completed for the current G-03 evidence assessment; physical-device acceptance remains outstanding.

## Scope and authority

- Active goal remains G-03 / M2 — Foundation Test Beta.
- Approved functional scope: Orientation, Memory, Diagnostics and Speech text-to-speech output, plus launch/navigation and installable build.
- Emulator startup/instrumentation testing remains skipped under the user's instruction.
- Physical target remains Samsung Galaxy A14 5G (4 GB RAM); installation and on-device checks require the user.
- This checkpoint assesses existing evidence. It does not change source code, mark G-03 complete or replace ADM's responsibility for reconciling authoritative roadmap records.

## Exact automated/CI evidence inspected

Repository: PeareMichael/myai-growing-mind (legacy repository; read-only preservation constraint remains in force)
Branch: myai-2.0-v0.2-foundation
Source commit: 7772c0d1fb83ad9210329ce86eafafbc273bdd16
Workflow run #191 / ID: 49512901768
Run URL: https://github.com/PeareMichael/myai-growing-mind/actions/runs/49512901768
Run conclusion: completed / success.
Job: build — completed / success.
Steps:
- Android unit tests — success.
- Android emulator startup tests — skipped (as instructed; not passed).
- Debug APK build — success.
- APK upload — success.

Artifact:
- Name: myai-2.0-debug
- Artifact ID: 16863779843
- Size: 9,157,421 bytes
- Digest: sha256:e54e10eaed48e5cf3d09e8e2abea12f9898e2abea12f9895b5d85032159ae793bf3244e51711c
- Created: 15 December 2026
- Expires: 15 March 2027
- Artifact URL: https://api.github.com/repos/PeareMichael/myai-growing-mind/actions/artifacts/16863779843

This is automated unit-test/build/artifact evidence for the exact source commit above. It is not proof of APK installation, real Android runtime behaviour, audible TTS or physical-device acceptance.

## Requirement-to-test traceability

| G-03 requirement area | Available test/evidence | Assessment |
|---|---|---|
| Reproducible debug build | Run #191 debug APK build and upload succeeded for exact source commit | CI/build PASS |
| Orientation answer rules | OrientationAnswerRulesTest covers five-answer restoration, malformed/missing input defaults, completeness, trimming/JSON round-trip and length bound | JVM rule coverage PASS; actual SharedPreferences persistence/restart and UI flow remain unverified on device |
| Memory rules and repository | MemoryRulesTest, MemoryRecordTest and MemoryRepositoryTest cover categories/validation, JSON compatibility/unknown fields, append/delete/export, limits and malformed-data safeguards | JVM coverage present; actual Android persistence/restart, UI search and export/share remain unverified on device |
| Diagnostics privacy/reporting | MemoryRecordCountTest checks aggregate count without content and malformed-data handling; StartupRecoveryStoreTest checks startup marker recovery, bounded crash report and omission of exception message; automated diagnostics report tests are present in the tree | Partial automated coverage; complete generated report content, device details and actual share/export flow are not independently verified on device |
| Speech TTS | SpeechTextPolicyTest covers blank/trimmed/bounded requests, readiness/released guard and request result handling | Policy tests PASS; Android TTS engine lifecycle, callback behaviour, failure handling and actual audible output remain unverified on physical device |
| Launch/navigation and screen interactions | No emulator startup/instrumentation test was run; CI build alone cannot verify UI runtime | Unverified; physical Galaxy A14 smoke test required |
| Startup recovery | StartupRecoveryStoreTest covers interrupted startup detection, persisted marker and retry cleanup | JVM logic coverage PASS; real process/activity lifecycle behaviour remains unverified on device |
| Brain / genuine AI conversation | Out of G-03 Foundation Test Beta acceptance scope | Not required for G-03; do not treat as a failed G-03 check |

## Defects and gaps

- No new failure was observed in run #191.
- The available CI result does not establish full end-to-end app behaviour.
- Dedicated physical Android TTS output and lifecycle verification remains outstanding.
- Full Diagnostics report generation/privacy/share flow needs device-level observation.
- Actual Orientation and Memory persistence across app process restart needs physical-device verification.
- Emulator checks remain intentionally skipped and must not be scheduled or claimed as passed.
- No new source fix is recommended by this evidence assessment alone. Any implementation fix belongs to SFD; architecture questions to ARC; administrative record reconciliation to ADM.

## TST conclusion

- [x] Active G-03 requirements reviewed against the approved acceptance checklist.
- [x] Existing test classes and exact CI run inspected.
- [x] Unit-test, build, emulator-skip and artifact-upload outcomes distinguished.
- [x] Untested physical/runtime requirements remain visible.
- [x] No unsupported completion claim or defect closure made.

**TST result:** Operational evidence-assessment baseline completed. CI run #191 is a successful unit-test/build/artifact-upload run for commit 7772c0d1fb83ad9210329ce86eafafbc273bdd16. G-03 remains unaccepted because physical-device checks and some runtime behaviours remain outstanding.

**Next workstream:** /ADM — reconcile TASKS.md and related authoritative records against this verified evidence; resolve the stale run #191 status and the L3 status discrepancy without changing L3 activation.
