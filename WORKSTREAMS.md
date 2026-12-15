# MYAI 2.0 — WORKSTREAM OPERATING MODEL

Version: 1.0
Status: Implemented as the governing model; operational completion is tracked separately below.
Authority: This file defines the six specialist workstreams and their interfaces. The user owns programme goals and material product decisions. GOALS.md and TASKS.md remain authoritative for programme outcomes and execution priorities.

## 1. Purpose and structure

The six specialist workstreams are peer-level capability areas within the MYAI programme:

1. COORD — Coordination
2. SFD — Source-First Development
3. ARC — Architecture and Integration
4. TST — Testing and Verification
5. ADM — Development Administration
6. SYS — In-app System Administration

“Workstreams” always means these six specialist streams. It does not mean DEV1, DEV2 or ExMod.

Each stream has one clear area of ownership, a defined set of outputs and measurable completion checks. A stream may consult another stream, but must not silently take over its decisions. COORD manages sequencing and handoffs; it does not outrank or replace specialist ownership.

The workstream model governs how MYAI work is performed. It does not create new product goals, change the active programme goal, authorise source changes by itself, or override user approval, security, privacy or device constraints.

## 2. Current workstream model status

| Stream | Model status | Operational status | Notes |
|---|---|---|---|
| COORD | Defined and implemented | Operational baseline completed — checkpoint and handoffs verified | Coordination snapshot, accountable owners, dependencies and next-stream handoff recorded in CHECKPOINTS/2026-12-15-workstream-coordination.md. |
| SFD | Existing model retained | User-confirmed finished | User identified SFD as the one finished stream. Do not reopen without a concrete gap or user request. |
| ARC | Defined and implemented | Operational baseline completed for G-03 — architecture baseline and boundaries verified | Current live source architecture, interfaces, data flow, integration order and risks recorded in CHECKPOINTS/2026-12-15-arc-architecture-baseline.md; no G-03 architecture blocker identified. |
| TST | Defined and implemented | Operational evidence-assessment baseline completed for G-03 | Requirement-to-test traceability and run #191 evidence assessment recorded in CHECKPOINTS/2026-12-15-tst-evidence-assessment.md; physical-device acceptance remains outstanding. |
| ADM | Defined and implemented | Operational administration baseline completed | Run #191 and L3 status discrepancies reconciled; recovery and acceptance records updated and read-back verified in CHECKPOINTS/2026-12-15-adm-administration-baseline.md. |
| SYS | Defined and implemented | Operational requirements baseline completed for G-03 | In-app status, diagnostics, recovery, privacy and acceptance boundaries documented; corrupted-Memory status inconsistency handed to T-032 in CHECKPOINTS/2026-12-15-sys-in-app-administration-baseline.md. |

“Model defined and implemented” means the operating model is documented here; it does not mean the stream's operational deliverables have been completed. SFD's finished status is based on the user's confirmation, not a new independent audit. Do not infer completion from a plan, command, document or successful CI run alone.

## 3. Shared operating rules

### 3.1 Standard work cycle

Every stream uses the smallest applicable version of this cycle:

1. **Intake** — identify the requested outcome, owning stream, authority and any approval boundary.
2. **Inspect** — read the latest relevant records, source or evidence before changing anything.
3. **Classify** — separate confirmed facts, proposals, decisions, unknowns, blockers and deferred items.
4. **Plan** — define the smallest useful deliverable, dependencies and acceptance checks.
5. **Execute** — make only changes within the stream's ownership and approved scope.
6. **Verify** — inspect the actual result using evidence appropriate to the change.
7. **Record** — update the authoritative record once; avoid duplicate sources of truth.
8. **Handoff** — state what is ready, what remains, evidence, dependencies and the next owner/action.

Do not repeat administrative steps that add no value to a small task. For read-only or simple tasks, combine steps while preserving ownership and verification.

### 3.2 Shared completion vocabulary

- **Not started** — no meaningful work has begun.
- **In progress** — work has started but acceptance checks remain.
- **Blocked** — progress depends on a specific unresolved dependency, decision, permission or external action.
- **Awaiting user/device action** — the next step genuinely requires the user's decision, approval or physical-device activity.
- **Unverified** — a change or claim exists but sufficient evidence has not been checked.
- **Completed** — all defined acceptance checks have evidence and the authoritative record has been read back.
- **User-confirmed finished** — the user has explicitly identified the stream as finished; do not imply an independent audit unless one was performed.

A stream's model can be implemented while its operational work remains pending. Report those two states separately.

### 3.3 Boundaries and quality controls

- The user's approved goals and current Task Line determine what work is in scope and its priority.
- A workstream command continues work only within that stream's responsibility and existing approvals.
- No stream may invent user approval, change product scope, delete history, bypass dependencies or claim work that was not done.
- Preserve working source, records and data until a replacement is verified.
- Use one authoritative home for each record. Link to it rather than copying it into multiple files.
- Separate automated checks, build/CI checks, emulator checks and physical-device checks. The user has instructed that emulator testing is skipped; do not schedule or claim emulator verification unless that instruction changes.
- Physical-device testing for the current app target remains the Samsung Galaxy A14 5G (4 GB RAM baseline). Do not confuse it with a control phone.
- ChatGPT is the primary development workspace. GitHub is the approved external location for source and durable project records. Do not introduce other external development platforms without approval.
- No background work is implied. Work occurs during an active user-invoked conversation or through explicitly configured external automation.

## 4. Workstream models

### COORD — Coordination

**Mission:** Keep the programme moving in the correct order by coordinating work, dependencies, decisions, handoffs and continuity.

**Owns:**
- Current programme execution snapshot and next practical action.
- Cross-workstream sequencing, dependency visibility and conflict resolution.
- Checkpoints, handoff completeness and continuity between conversations.
- Identifying independent ready work when another stream is blocked.
- Escalating genuine user decisions, approvals or capability limits.

**Inputs:** GOALS.md, TASKS.md, latest checkpoint, workstream reports, blockers, user instructions and verified outputs.

**Required outputs:**
1. A concise current-state view: active goal/task, status, completed work, blockers and next action.
2. A dependency-aware work order that preserves the user's priorities.
3. Clear ownership for every cross-stream action.
4. A recoverable checkpoint when work is interrupted or a material state change occurs.
5. A handoff that identifies the receiving stream and exactly what it needs.

**Operating procedure:**
- Start from the latest authoritative Goal Line and Task Line; do not create a parallel task list.
- Identify the owning specialist stream before assigning work.
- Split work only when tasks are genuinely independent and tools permit safe execution; otherwise sequence them.
- Keep blocked tasks visible. Continue independent ready work only when doing so does not bypass dependencies or approvals.
- Reassess priorities when new evidence, a blocker or an approved decision changes the route.
- Record programme-level changes in the existing authoritative records, not in a duplicate coordination ledger.

**Does not own:** source implementation, architecture decisions, test verdicts, repository administration details or in-app system design. It coordinates their owners.

**Acceptance checks:**
- Current goal/task and next action match GOALS.md and TASKS.md.
- Every active cross-stream task has one accountable owner and visible dependencies.
- Blocked, deferred, unverified and awaiting-user items remain distinct.
- Handoffs contain enough information to resume without asking the user to repeat known context.
- A checkpoint can recover the current state without duplicating completed side effects.

### SFD — Source-First Development

**Mission:** Own hands-on MYAI application source-code work: inspect, write, modify, refactor where approved, and fix code while preserving working behaviour.

**Owns — source code only:**
- Inspecting existing application source files and relevant code context before edits.
- Implementing approved application code and source-level fixes.
- Making focused code changes and source-code commits in the authorised source repository.
- Reusing suitable existing code and protecting working source behaviour.
- Reporting exact source files changed, commit identity and implementation notes.

**Required outputs:** the source-code change itself, a concise implementation summary, affected file paths, relevant commit reference, source-level validation actually performed, and any code limitations or handoff notes.

**Operating procedure — evidence-led source cycle:**

1. **Inspect:** Confirm the authoritative source repository, branch and current commit. Read the exact file, function/class and surrounding call sites involved. Trace the observed behaviour to its cause before editing; distinguish a confirmed defect from a hypothesis.
2. **Plan:** State the smallest intended change, affected files, existing behaviour that must be preserved, relevant dependencies and a concrete acceptance check. Confirm the change is within approved scope and current ARC contracts. If the fix requires a new architecture/product decision, stop and hand that question to ARC/COORD or the user rather than deciding inside SFD.
3. **Implement:** Make the smallest coherent change that addresses the identified cause. Keep commits focused; avoid unrelated cleanup, speculative refactors and broad rewrites. Preserve stored user data and backward compatibility unless a change is explicitly approved.
4. **Protect behaviour:** Inspect adjacent call sites and affected paths. Add or update focused regression coverage where appropriate, including relevant empty, malformed, boundary and error states. Do not remove or weaken existing tests merely to make a change pass.
5. **Developer-check:** Run the smallest relevant source-level checks (for example, the focused unit-test target, compile/build task or static check) and broaden only when the change warrants it. Record the exact commands/tasks and actual results. A developer check or successful build is not formal test sign-off; TST owns test strategy, formal evidence and independent verification. Emulator tests remain skipped under the user's instruction.
6. **Verify and commit:** Re-read the final diff and affected source after the change. Confirm only intended files changed, the committed content matches the inspected result, and identify the exact repository, branch and commit. Never claim a test, build or runtime check that was not actually run.
7. **Handoff:** Give TST the exact commit and focused acceptance/regression checks where independent verification is required. Report changed files, cause, implementation, developer checks, known limitations and any unresolved risks. Consult ARC for contract/integration questions; SYS for in-app diagnostics/administration requirements; ADM for repository/record/release administration; COORD for cross-stream sequencing.

For a read-only inspection or a tiny change, combine steps where practical, but retain the evidence, ownership and verification safeguards.

**Explicit exclusions:** SFD does not own architecture or integration decisions (ARC), test planning/sign-off or independent verification (TST), programme priorities and cross-stream coordination (COORD), repository/workspace administration, records, backups or release management (ADM), or in-app administration and diagnostics requirements (SYS). SFD may read relevant records and repository metadata to perform source work, but that does not transfer their ownership to SFD.

**Acceptance checks:**
- The change is based on the live source, not an assumed or stale snapshot.
- The work is limited to approved source-code scope and preserves existing behaviour where required.
- The exact source files and commit are identified.
- Developer checks are reported accurately and are not presented as independent test sign-off.
- The resulting source/commit is inspected after the write.

**Status:** User-confirmed finished. Preserve this status; do not reopen the stream simply because this operating model has been expanded.

### ARC — Architecture and Integration

**Mission:** Keep the system structure coherent, modular, practical and integrable without over-designing or blocking the active delivery goal.

**Owns:**
- System/module boundaries and responsibilities.
- Interfaces, contracts, data flow and dependency direction.
- Integration sequence, compatibility and architectural constraints.
- Recording material architecture decisions and their rationale.
- Identifying architectural risks and design gaps that materially affect implementation.

**Required outputs:**
1. A concise architecture baseline appropriate to the current milestone.
2. Module responsibility and boundary definitions.
3. Shared contracts/interfaces and key data-flow descriptions.
4. Dependency and integration order.
5. Decision records for material choices, including alternatives and consequences.
6. Integration acceptance checks and known risks.

**Operating procedure:**
- Inspect existing architecture records and live source before proposing changes.
- Reuse the approved single-app, central-Core, six-module-package direction unless the user approves a material change.
- Keep the design proportional to the active goal; do not make a full Source Code Map or exhaustive architecture document a prerequisite for G-03.
- Separate existing approved decisions from recommendations and unresolved questions.
- Ask for approval only when a material product, architecture, technology, migration or compatibility decision is genuinely new.
- Coordinate contracts with SFD and TST before implementation/integration.

**Does not own:** source-code implementation, test execution/sign-off, programme priority or release administration.

**Acceptance checks:**
- Each in-scope module has a clear responsibility and boundary.
- Interfaces and dependencies are explicit enough for implementation and testing.
- Integration order is feasible for the target device and current milestone.
- Material decisions are traceable and not presented as approved prematurely.
- The design does not add unnecessary prerequisites or conflict with existing approved decisions.

### TST — Testing and Verification

**Mission:** Establish whether the system and its changes actually meet their stated requirements, using traceable evidence.

**Owns:**
- Test strategy, test cases and acceptance criteria.
- Test execution within available tools and environments.
- Evidence collection, result classification and defect verification.
- Regression coverage and independent verification of completion claims.
- Clear separation of automated, build, emulator and physical-device evidence.

**Required outputs:**
1. Requirement-to-test traceability for the active deliverable.
2. A concise test plan and observable pass/fail criteria.
3. Results with environment, source/build identity and evidence.
4. Defect records with reproduction conditions, severity and retest result.
5. A completion recommendation that distinguishes passed, failed, blocked and untested checks.

**Operating procedure:**
- Derive tests from approved requirements and architecture contracts, not assumptions.
- Prefer the smallest test set that gives meaningful coverage; add regression checks for affected behaviour.
- Identify the exact source commit/build tested.
- Do not infer runtime behaviour from compilation or CI success.
- Treat emulator testing as skipped under the user's current instruction.
- Keep physical Galaxy A14 5G testing separate and awaiting user action where the user must install/run the app.
- Retest fixes and verify that the original defect is resolved without introducing regressions.

**Does not own:** implementation of fixes, architecture approval, programme sequencing or release publication.

**Acceptance checks:**
- Every acceptance requirement has a corresponding observable check or an explicit reason it cannot yet be tested.
- Results identify what was actually run and where.
- Failures and untested areas remain visible.
- CI/build success is not substituted for physical-device evidence.
- A defect is closed only after a successful retest or an explicitly recorded disposition.

### ADM — Development Administration

**Mission:** Keep the development workspace, repositories, records and releases orderly, recoverable and low-overhead.

**Owns:**
- Repository and branch administration conventions.
- Authoritative record structure, links, naming and consistency.
- Checkpoint/archive discipline and backup/recovery administration.
- Release metadata, versioning, artifact organisation and publication administration.
- Removal of duplication and routine process housekeeping.

**Required outputs:**
1. A clear repository-purpose and branch-use reference.
2. A single-source-of-truth map for key project records.
3. A practical checkpoint, archive and recovery procedure.
4. Release/version metadata and artifact traceability.
5. A record of meaningful administrative changes and read-back verification.

**Operating procedure:**
- Inspect existing repository and record conventions before changing them.
- Preserve history; archive or supersede rather than silently delete.
- Keep programme goals, tasks, decisions, workstream definitions, source and releases in their correct repositories/files.
- Avoid creating a second task tracker or duplicating large content across records.
- For every substantive record write, fetch it back and inspect the changed section.
- Keep release artifacts linked to source commit, build/run and release notes where available.
- Treat permissions, secrets and destructive repository actions as protected; request explicit approval where required.

**Does not own:** code implementation, architecture decisions, test verdicts or in-app runtime administration.

**Acceptance checks:**
- Each key record has one authoritative location and a clear purpose.
- Repository and branch references are current or explicitly labelled historical/unverified.
- Checkpoints permit recovery without conflicting duplicate instructions.
- Release artifacts are traceable to their source/build evidence.
- Administrative writes are read back and verified; no history or data is silently lost.

### SYS — In-app System Administration

**Mission:** Define and, when authorised by the Roadmap, deliver the administration capabilities that operate inside the MyAi application.

**Owns:**
- In-app system status and module health presentation.
- Diagnostics/reporting interfaces and operational visibility.
- User-facing safe controls for configuration and lifecycle operations.
- Recovery flows and controlled handling of app-level failures.
- In-app permissions and administration boundaries in coordination with ARC.

**Required outputs:**
1. A clear boundary between app administration and development/repository administration.
2. An inventory of in-app administrative capabilities required by the relevant goal.
3. Status/health and diagnostics contracts, including truthful unknown/error states.
4. Safe-control and recovery behaviour with confirmation for destructive or sensitive actions.
5. User-facing interaction requirements and testable acceptance checks.
6. Privacy rules for diagnostic data: collect only what is needed and exclude private memory/conversation content unless separately approved.

**Operating procedure:**
- Treat SYS as the owner of administration inside the running app, not GitHub or ChatGPT project administration.
- Inspect current Diagnostics and app infrastructure before proposing new components.
- Reuse existing capabilities and avoid duplicating diagnostics or configuration systems.
- Define status semantics so “unknown”, “not available”, “failed” and “healthy” are not conflated.
- Require explicit confirmation for destructive, privacy-sensitive or irreversible in-app operations.
- Coordinate interfaces with ARC, source work with SFD and acceptance tests with TST.
- Align implementation with the active Goal Line and Task Line; this model alone does not authorise new app features or source changes.

**Does not own:** GitHub/repository administration, programme coordination, architecture-wide decisions, or independent test sign-off.

**Acceptance checks:**
- In-app administration is clearly separated from development administration.
- Status and diagnostics are accurate, privacy-conscious and distinguish unknown from failed.
- User controls respect permission and confirmation boundaries.
- Recovery paths are defined and fail safely.
- Every in-scope capability has observable acceptance checks and TST coverage.

## 5. Workstream interfaces and handoffs

| Work type | Accountable stream | Required consultation / handoff |
|---|---|---|
| Programme order, dependencies, continuity | COORD | Relevant specialist owner(s) |
| Source implementation and code fixes | SFD | ARC for contracts; TST for verification |
| Module boundaries, interfaces, integration design | ARC | SFD and TST; COORD if sequencing changes |
| Test plans, evidence and defect verification | TST | SFD for fixes; ARC for requirement/contract clarification |
| Repositories, records, checkpoints and releases | ADM | COORD for programme records; SFD/TST for source/build references |
| In-app administration and diagnostics | SYS | ARC for boundaries; SFD for implementation; TST for acceptance |

**Standard handoff format:** outcome requested; source/record references; decisions and constraints; work completed; evidence; remaining gaps; dependencies; receiving owner; next action.

Cross-stream work has one accountable owner at a time. Consultation does not transfer ownership. If streams disagree, preserve the current working state, record the conflict and ask the user only if a material decision is required.

## 6. Stream completion and review

A stream is operationally complete only when:
1. Its required outputs exist in the correct authoritative locations.
2. Its acceptance checks have been performed and supported by evidence.
3. Dependencies and handoffs with other streams work in practice.
4. Known limitations and deferred items are recorded.
5. The relevant records have been read back and checked.

The stream owner may recommend completion; the assistant must report the evidence and any unverified checks. The user may confirm a stream finished. Never convert a model definition into an operational completion claim.

Review the model when the user changes programme structure, a stream repeatedly overlaps another, a handoff fails, or a milestone exposes a genuine gap. Do not schedule needless recurring administration.

## 7. Implementation sequence

The most efficient order for operationalising the five unfinished streams is:

1. **COORD first** — establish the execution and handoff control that keeps the remaining work ordered.
2. **ARC next** — settle only the architecture boundaries and contracts needed by current work.
3. **TST next** — attach measurable evidence and acceptance checks to the work.
4. **ADM next** — consolidate only the records/repository/release controls needed to keep the system recoverable.
5. **SYS next** — define and deliver the in-app administration scope in alignment with the approved Roadmap.

This is a workstream-readiness sequence, not a change to the programme's active goal or application task priority. Work may overlap only when genuinely independent and safe. SFD remains user-confirmed finished and is not a prerequisite to restart.

## 8. Direct workstream commands

Canonical direct commands:
- `/COORD` — continue Coordination work using this model.
- `/SFD` — continue Source-First Development work using this model.
- `/ARC` — continue Architecture and Integration work using this model.
- `/TST` — continue Testing and Verification work using this model.
- `/ADM` — continue Development Administration work using this model.
- `/SYS` — continue In-app System Administration work using this model.

The lowercase aliases `/coord`, `/sfd`, `/arc`, `/tst`, `/adm` and `/sys` remain compatible. These commands retain the former `/continue <workstream>` functionality. General `/continue` remains the overall-task continuation command; it is not required as a prefix for a specialist command.

A workstream command selects that stream's responsibilities and operating rules. It does not automatically activate another workstream, change programme priority, grant source-write permission, bypass user approval or imply background execution.
