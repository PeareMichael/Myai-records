# MYAI 2.0 — Future Development Ideas

Last updated: 15 December 2026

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

Suggested sequencing: establish module boundaries first; define evidence and user controls before enabling adaptation; then implement independent module tests and integration tests as the relevant goals are scheduled. Link these ideas to deferred tasks T-032–T-034 in TASKS.md and future goals G-05, G-11 and G-12. Do not create an active parallel workstream or delay G-03.
