# MYAI 2.0 — ARC ARCHITECTURE AND INTEGRATION CHECKPOINT

Date: 15 December 2026
Owner: ARC — Architecture and Integration
Status: Operational baseline completed for current G-03 scope; no architecture blocker identified.

## Authority and scope

- Active programme goal remains G-03 / M2 — Foundation Test Beta.
- G-16 remains next after G-03. This checkpoint does not change programme priorities.
- The approved architecture direction remains one native Android app, one central Core, six functional module packages and shared contracts, with package-level separation before considering separate Gradle modules.
- This is a milestone-sized architecture baseline, not a complete Source Code Map or final architecture blueprint.
- No source code was changed and no new material architecture decision was made or approved.

## Live source inspected

Repository: PeareMichael/MyAi-source-code
Branch: main
HEAD commit: 1e6123af7664489695d4ef978c90eef5e37c9ec3
Commit message: refactor: isolate diagnostics report formatting for unit tests
Tree: 5cdf6813c36c8e321981315135d06227c01a9a9b
Relevant live files and observed responsibilities:
- app/src/main/java/com/myai/app/MainActivity.kt — Android activity, app composition root, navigation and substantial Compose screen/UI wiring; constructs and connects diagnostics and speech services.
- core/data/MemoryRepository.kt — SharedPreferences/JSON memory persistence adapter; retains the existing "memories" key and record JSON format.
- core/data/OrientationStore.kt — owns Orientation saved-state and answer keys and first-save behaviour.
- core/diagnostics/AppEventLogger.kt and related diagnostics files — bounded operational event capture and privacy-bounded diagnostics report construction/formatting.
- core/speech/SpeechController.kt and speech lifecycle/policy files — owns Android TextToSpeech lifecycle and exposes UI-facing state/operations.
- feature/memory/MemoryPage.kt and MemoryRules.kt — Memory presentation and feature rules.
- app/build.gradle.kts and settings.gradle.kts — one Android application module, :app; no separate Gradle feature modules.

The live repository tree confirms these are the current packages/files. The older SOURCE_INVENTORY.md and some earlier architecture documentation describe historical snapshots; this checkpoint is tied to the live HEAD above.

## Current G-03 architecture baseline

| Area | Current responsibility / boundary | Status |
|---|---|---|
| Android app / composition | MainActivity creates and wires app services, navigation and screen callbacks | Present; composition/UI responsibilities remain concentrated |
| Memory | Memory feature rules/UI; Core data repository owns SharedPreferences/JSON persistence | Present |
| Orientation | OrientationStore owns existing answer keys and one-time save behaviour; UI invokes it | Present |
| Diagnostics | Core diagnostics owns event logging and report construction/formatting; report excludes private memory contents and Orientation answers | Present |
| Speech | Core speech controller owns TextToSpeech lifecycle; UI receives state and invokes callbacks | Present |
| Brain, Identity, Personality, Learning, Mindmap | Approved future functional module boundaries; no corresponding independent module packages are present in this live source tree | Planned / not implemented |

## Interfaces, data flow and dependencies

- MainActivity is currently the composition/wiring boundary. It creates or supplies dependencies and passes callbacks/state into Compose UI.
- Memory UI uses the existing repository/rules boundary rather than directly owning JSON persistence.
- Orientation persistence is encapsulated by OrientationStore, while the UI owns presentation and invokes its save/load operations.
- Diagnostics report construction consumes Android/system information, event history and privacy-safe aggregate memory/orientation state; it must not export memory text, Orientation answers or conversation content.
- SpeechController owns Android TTS engine operations and lifecycle; the UI consumes exposed status/speaking state and calls speak through the supplied callback.
- The current implementation uses concrete classes and callbacks; a complete formal Core-to-module contract/manifest layer is not yet present.
- Current dependency direction is suitable for the Foundation Test Beta: UI/composition calls the existing feature/Core components; persistence and platform-specific TTS/diagnostics remain behind their current classes.
- Preserve existing SharedPreferences/JSON formats and keys. SQLite/Room remains an unapproved proposal; no migration is needed or authorised for G-03.

## Integration order for G-03

1. Preserve the current single-app composition and existing data compatibility.
2. Complete focused source changes only where needed for the approved G-03 acceptance scope.
3. Hand changed code and exact commits to TST for requirement-linked test/evidence assessment.
4. Keep automated CI/build evidence distinct from emulator (currently skipped by user instruction) and physical Samsung Galaxy A14 5G evidence.
5. Defer broad MainActivity extraction, formal six-module contracts, and Brain/Personality/other future module implementation unless a concrete G-03 blocker is demonstrated.

## Risks and constraints

- MainActivity remains large and combines composition, navigation and multiple screen responsibilities. This is a maintainability concern, but no evidence currently shows it blocks G-03 acceptance; do not refactor it solely for architectural neatness.
- Formal shared contracts and module manifests are design work still outstanding for later integrated milestones; they are not required to claim the current Foundation features are architecturally complete.
- The approved six functional module packages must not be described as already implemented: only the existing Memory feature and Core support packages are visible in the live tree.
- Do not introduce separate Gradle modules, Room/SQLite, new technologies, migrations or material architecture changes without explicit approval.
- Emulator startup/instrumentation testing remains skipped under user instruction. Physical-device testing remains awaiting the user.

## ARC acceptance and handoff

- [x] Current live source tree and relevant architecture records inspected.
- [x] Current G-03 components and ownership boundaries identified.
- [x] Existing interfaces, data flow and integration dependencies described.
- [x] Approved decisions distinguished from future proposals.
- [x] G-03 integration order and architecture risks recorded.
- [x] No unnecessary architecture prerequisite or source refactor introduced.

**ARC result:** Operational baseline completed for G-03. No architecture blocker identified from the inspected source and records.

**Next workstream:** /TST — assess requirement-to-test traceability and live CI evidence; keep physical-device acceptance pending user action.
