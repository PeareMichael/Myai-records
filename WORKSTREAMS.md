# MYAI 2.0 — WORKSTREAMS

All six workstreams are peers. They coordinate through the shared project records and do not silently take ownership of another line's decisions.

## COORD — Coordination
Owns programme-level sequencing, cross-workstream coordination, current priorities, dependencies, checkpoints and continuity. Maintains a clear view of the next practical task.

## SFD — Source-First Development
Owns source-code implementation and repository-level development. Inspects existing code before edits, protects working versions, makes focused changes and records meaningful commits.

## ARC — Architecture and Integration
Owns system architecture, module boundaries, interfaces, data flow and integration decisions. Keeps the design practical for the target device and current milestone.

## TST — Testing and Verification
Owns test planning, test execution, evidence and defect verification. Separates automated/build checks from physical-device testing and never claims tests that were not run.

## ADM — Development Administration
Owns repository/workspace structure, durable records, release administration, backup discipline and development-process housekeeping. Minimises overhead and avoids duplicate sources of truth.

## SYS — In-app System Administration
Owns the administration and diagnostics capabilities that belong inside the MyAi application, including operational status, recovery and user-facing system controls.

## Direct workstream commands

Use each workstream's own prefix as its command to continue work in that workstream:
- `/COORD` — continue Coordination work.
- `/SFD` — continue Source-First Development work.
- `/ARC` — continue Architecture and Integration work.
- `/TST` — continue Testing and Verification work.
- `/ADM` — continue Development Administration work.
- `/SYS` — continue In-app System Administration work.

These direct commands retain the previous `/continue <workstream>` functionality. The general `/continue` command remains available for continuing the current overall task; it is not required as a prefix for specialist workstream commands.

## Coordination rules
- Workstreams remain at the same organisational level.
- COORD coordinates; it does not replace specialist ownership.
- Changes affecting multiple lines are discussed and recorded with the relevant owners.
- Preserve existing working code and records until a replacement is verified.
- Record decisions and meaningful changes in the authoritative project records.
