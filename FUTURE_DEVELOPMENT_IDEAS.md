> **Current authority notice — 17 December 2026:** This is a future-ideas register, not an active task list. G-00 — MYAI 2.0 Project Reorganisation is the current active goal; do not let future ideas interrupt it. Current approved goals/tasks are in GOALS.md and TASKS.md. Duplicate deferred task IDs have been reconciled: Identity/Personality/Memory boundaries T-048, Personality adaptation T-045, and module tests T-046. No emulator tests; physical-device testing is user-performed on Galaxy A14 4G.

# MYAI 2.0 — Future Development Ideas

Last updated: 17 December 2026

This register preserves future ideas for later review. Entries here are proposals/ideas, not approval to implement, active goals, or changes to the current Task Line. Promote an idea into an approved goal/task only after the user explicitly chooses to do so.

## Reusable in-app automated test engine

**Idea:** Build a reusable automated test engine into the MYAI Android source code. The engine should be independent of its user interface so it can be launched from a temporary Quick Test button initially, and later from a developer tools panel, other supported interfaces, or automated workflows. The button is a trigger/control surface; the test engine and test library remain useful after the temporary button is removed.

### Suggested test groups

1. **App health checks**
   - App startup and essential initialisation.
   - Availability/readiness of essential screens and services.
   - Responsiveness and recent errors/crashes.
   - Available memory and app storage, reported as measurements rather than arbitrary pass/fail thresholds.

2. **Module tests**
   - Orientation: safely save and retrieve an isolated test value.
   - Memory: create, retrieve, search and delete an isolated test record.
   - Speech: check Text-to-Speech initialisation, readiness and language availability.
   - Diagnostics: verify report generation and expected safe fields.

3. **Integration tests**
   - Verify that modules communicate correctly.
   - Check that saved changes are reflected in the relevant UI.
   - Check persistence across restart where safely testable.
   - Check that one module's failure does not unexpectedly break another.

4. **Functionality and regression tests**
   - Buttons, navigation, screen transitions and input validation.
   - Recheck existing features after code changes.
   - Retain repeatable checks for previously fixed defects.
   - Use Android instrumentation/UI tests or CI for tests that cannot safely run inside the installed app.

5. **Performance and stability checks**
   - Startup time, memory use, storage use and responsiveness.
   - Repeated screen opening/closing.
   - Lifecycle interruptions and recovery.
   - Record measurements and device/build context so comparisons are meaningful.

### Suggested interfaces

- **Quick Test:** one tap, fast essential checks, concise result.
- **Full Test:** broader module, integration and regression suite.
- **Individual Test:** run a selected module or check.
- **Test History:** retain timestamped outcomes, failures, skips and relevant build/version context.

### Result reporting

Each check should report PASS, FAIL, WARN or SKIP with a short explanation. Show totals and actionable failure details. A check must only report PASS after actually exercising and verifying the behaviour; module presence alone is not evidence of correct operation. Clearly distinguish runtime checks, build-time tests, emulator/instrumentation tests and physical-device tests.

### Integration with the existing Data Report

The Quick Test should feed its structured results into the existing Data Report/Diagnostics report pipeline. The button triggers the tests; the existing report builder produces one combined report containing the normal app/device/module diagnostics and a clearly labelled Quick Test section. Include run timestamp, overall outcome, totals, per-check status, duration where available and concise details. If no test has run, say so; never present stale results as the latest run. Keep execution separate from report formatting and do not create a competing report destination. Preserve all existing privacy boundaries.

### Architecture and implementation notes

- Prefer a reusable source-code test engine and separately maintained test definitions/checks; do not bury test logic in the button's click handler.
- Reuse and extend the existing diagnostics/reporting capability where practical, rather than duplicating it.
- Keep checks bounded, non-destructive and safe to repeat.
- Use isolated temporary test data and clean it up; never overwrite or expose real user data.
- Do not collect conversation text, memory contents, credentials, contacts or location for test reporting.
- The installed app cannot run Gradle/JUnit build-time tests. Keep GitHub Actions responsible for unit tests and APK builds; use Android instrumentation/UI tests where appropriate.
- The initial Quick Test prototype may target approximately 15 minutes as a rapid-delivery aim, not a guarantee of complete app validation. Expand the test library incrementally.

### Relationship to current work

This is a future development idea and design direction only. It does not by itself authorise source-code changes or make the full engine an active goal. The separately recorded temporary G-15 objective remains the current approved quick-test task and should be handled according to its own scope and priority. The user has explicitly directed that its results must integrate into the existing Data Report as one combined diagnostics-and-test report; this is part of G-15/T-027, not a separate report system. Any broader permanent engine, Full Test, Individual Test and Test History interface implementation should be reviewed and explicitly approved before being added to the active Task Line.


## Future design ideas — Personality, Identity, Memory and Learning (15 December 2026)

These ideas were added to the MYAI Development Roadmap for later design review. They are not active implementation approval.

1. **Clear module separation and contracts:** keep protected Identity, evolving Personality and Memory distinct, with explicit ownership, permissions, provenance and controlled interfaces.
2. **User-controlled Personality development:** make lasting adaptations gradual, explainable and visible; allow the user to inspect, correct and reverse changes.
3. **Evidence thresholds and provenance:** define what evidence is sufficient before experiences or feedback can influence lasting Personality or Learning changes. Keep observed facts, remembered experiences, subjective interpretations and Imagination distinct.
4. **Hard behavioural boundaries:** ensure Personality and Learning cannot override user instructions, safety or protected Identity; ensure Memory retrieval does not silently mutate other systems.
5. **Independent and integrated verification:** test Identity, Personality and Memory independently and together for permissions, continuity, regression, unwanted-change prevention and recovery.
6. **Mood remains deferred:** Mood is not part of current development or G-16. Any later Mood subsystem requires a fresh design review and explicit approval.

Suggested sequencing: establish module boundaries first; define evidence and user controls before enabling adaptation; then implement independent module tests and integration tests as the relevant goals are scheduled. Link these ideas to deferred tasks T-045, T-046 and T-048 in TASKS.md and future goals G-05, G-11 and G-12. Do not create an active parallel workstream or interrupt G-00; G-03 remains next app-delivery priority after G-00.

## MYAI Project Maintenance System — codebase and build health

**Suggestion RS-009 — recorded 15 December 2026**

**Purpose:** Establish a repeatable, evidence-led maintenance system for the MYAI source repository and Android build so the project remains clean, understandable, secure, reproducible and easy to develop. This is a development-support capability, not a replacement for SFD, TST, ARC or ADM ownership.

### Proposed maintenance areas

1. **Source-code health**
   - Detect unused imports, unreachable/dead code, obsolete classes/functions, duplicate logic, stale TODO/FIXME markers and abandoned experimental files.
   - Identify overly complex or oversized files/functions, inconsistent patterns, risky coupling and avoidable technical debt.
   - Check naming, package structure, formatting, lint/static-analysis findings and documentation/source drift.
   - Trace references and runtime/reflection/manifest/DI/resource usage before labelling code as unused. Static search alone is not sufficient evidence for deletion.

2. **Safe code-cleanup and removal**
   - Provide a dedicated cleanup workflow that first scans and produces a proposed removal list with evidence, dependencies, affected files and risk.
   - Separate safe mechanical cleanup (such as confirmed unused imports) from behaviour-affecting removal (classes, methods, resources, dependencies or feature code).
   - Require a preview/dry-run and explicit approval before destructive or behaviour-affecting deletion. Never silently remove code because a tool reports it as unused.
   - Make focused changes on the authorised branch, preserve a recoverable Git history, inspect the diff, run relevant regression tests/build checks and verify the result.
   - Keep uncertain, dynamically referenced or externally consumed code rather than guessing. Record deferred cleanup with its reason.

3. **Build-system health and maintenance**
   - Check Gradle wrapper, Android Gradle Plugin, Kotlin/JDK compatibility, plugin and dependency declarations, repositories and build configuration.
   - Detect dependency updates, obsolete/transitive dependencies, known vulnerability advisories where supported, version conflicts and unnecessary libraries.
   - Review build warnings, deprecations, configuration errors, task failures, build reproducibility and avoidable build-time growth.
   - Maintain debug/release build configuration, signing/secrets boundaries, versionCode/versionName, manifest/resources, packaging and APK size.
   - Keep generated outputs, caches, temporary files and build artefacts out of source control unless intentionally required; use Gradle's supported clean tasks rather than ad-hoc deletion.
   - Keep build-tool upgrades controlled and compatible; do not upgrade everything automatically.

4. **Repeatable verification pipeline**
   - Define a standard maintenance check sequence: repository/branch/working-tree check → source formatting/lint/static analysis → focused unit tests → full permitted unit-test suite → debug build → APK/package checks → dependency/security review → diff and report.
   - Distinguish checks that ran and passed, failed, warned, were skipped or could not be run. Never describe a successful build as proof of runtime or physical-device correctness.
   - Preserve the user's instruction that emulator startup/instrumentation tests remain skipped unless explicitly changed. Physical-device checks remain separate.
   - Run the smallest relevant checks after a focused edit and the broader approved pipeline at suitable maintenance/release checkpoints.

5. **Repository and project housekeeping**
   - Review stale branches, temporary files, duplicate documentation, outdated instructions, obsolete assets and generated files.
   - Check source/record consistency, dependency and module maps, test coverage links, release notes and known-issue lists.
   - Track maintenance findings by severity, impact, evidence, owner and proposed action; avoid turning cosmetic warnings into blockers.
   - Keep backups/recovery through Git history and approved repository practices; never delete legacy repositories, historical records or user data as routine cleanup.

6. **Maintenance reporting and cadence**
   - Provide a concise maintenance report with overall health, findings by severity, checks performed, changes proposed/made, build/test evidence, unresolved risks and next recommended action.
   - Suggested cadence: quick checks on relevant code changes; broader checks before a candidate build/release; periodic dependency/security and technical-debt review. This is a user-invoked or CI-triggered process, not an assumed background monitor.

### Proposed command interface (names are proposals, not active commands)

- `/maint` — maintenance centre and current project-health summary.
- `/maint/check` — run or inspect the standard non-destructive health checks.
- `/maint/cleanup` — scan for unwanted code/files and produce a dry-run removal proposal; require approval before deletion.
- `/maint/deps` — review dependency health, updates, conflicts and security advisories.
- `/maint/build` — inspect build configuration, warnings, reproducibility and APK/package health.
- `/maint/report` — produce the dated maintenance report and track findings.

The command design should avoid implying that ChatGPT can run tools that are unavailable. Where CI or local Gradle execution is required, use the authorised GitHub Actions/source workflow and report its actual evidence. The user should be able to review a proposed cleanup before approving it.

### Ownership and safeguards

- **SFD:** source inspection, implementation and approved code cleanup.
- **TST:** test strategy, regression evidence and independent verification.
- **ARC:** module/dependency boundaries and material architecture decisions.
- **ADM:** repository housekeeping policy, records, branch/release administration and durable maintenance history.
- **SYS:** in-app diagnostics/maintenance functions if any are later exposed inside MYAI.
- **COORD:** sequencing and cross-stream coordination.

No command may bypass these owners, approval boundaries or the user's explicit stop/talk-first instruction. Preserve working behaviour, user data, historical records and the legacy repository. Every material cleanup must have a reviewable diff and verification evidence.

### Suggested delivery stages

1. Define a maintenance checklist, severity model, report format and safe cleanup policy.
2. Establish the baseline checks using existing Gradle/GitHub Actions capabilities; avoid introducing unnecessary tools.
3. Add the review-only scan and dry-run cleanup proposal.
4. Add approval-gated cleanup with focused regression checks and rollback through Git.
5. Add dependency/build health reporting and release-candidate maintenance checks.
6. Only then consider a convenient command-centre interface and any safe CI automation.

**Roadmap status:** Promoted by the user's explicit instruction on 15 December 2026 to approved recurring supporting goal G-20 and recurring task T-037. The assistant should assess maintenance need during active work and relevant checkpoints, then carry out proportionate checks when warranted; there is no fixed calendar cadence or background monitoring. G-20 does not displace G-03 or G-16. Proposed `/maint*` commands remain inactive until separately approved. This promotion does not approve new tools/dependencies or destructive code deletion.

