# MYAI 2.0 — WORKFLOW COMMANDS

Commands are conversational workflow conventions. They are not native ChatGPT command handlers and do not create background execution.

## Global commands
- `/remember` — recover relevant project context and current checkpoint.
- `/next` — perform the next focused task.
- `/continue` — repeat the task cycle until a genuine blocker, required user input/approval or capability limit occurs.
- `/status` — concise current status.
- `/goal` — show all programme goals and evidence-based progress, distinguishing completed, in-progress, pending, blocked and unverified work.
- `/task` — read the single permanent task register in [TASKS.md](TASKS.md) and list all incomplete tasks, including discussed/planned but unimplemented, failed, deferred, blocked, awaiting-decision and unverified work, with evidence-based status, associated goal and remaining work. Update that register rather than creating a competing task list.
- `/priority` — first use `/goal` to identify the next active programme goal and its success criteria, then use `/task` as the authoritative inventory of all outstanding work, including discussed/planned but unimplemented, failed, blocked, awaiting approval and unverified tasks. Rank those tasks by contribution to the next goal, dependencies and blockers; separate essential from optional work; recommend the single best next task. Do not create a separate task inventory, omit tasks found by `/task`, change goals, discard approved tasks or bypass approval boundaries. Reassess priorities when progress or blockers change.

- `/task/priority` — run `/goal` and `/task` internally, then display the outstanding tasks in priority order for reaching the next active programme goal. Include task status, dependencies/blockers and distinguish essential from optional work; do not execute tasks or automatically invoke `/continue`. The user reviews the ordered list and decides what to do next. If the user subsequently enters `/continue` (or explicitly appends it as a separate instruction), execute the highest-priority approved task and continue through routine work until a genuine blocker, required user decision/input/permission, or capability limit is reached. Preserve all goals, approved tasks and approval boundaries; do not omit failed, blocked, unverified or awaiting-approval tasks.
- `/report` — progress report with current task, completed work, blockers and next action.
- `/resume` — recover the latest authoritative checkpoint and continue directly.
- `/test` — run or prepare manual testing and report evidence.
- `/verify` — independently verify a change or claim.
- `/checkpoint` — create a recoverable checkpoint.
- `/f` — continue the last interrupted action and report the result.
- `/review` — review current work for correctness and gaps.
- `/build` — build the current approved target.
- `/debug` — diagnose an error and attempt a safe fix.
- `/plan` — create or revise a practical task plan.
- `/audit` — inspect records, repositories or process consistency.
- `/optimise` — find the fastest practical improvement without unnecessary scope.
- `/chatgpt update` — work on the approved ChatGPT workspace/system update.
- `/stop update` — stop that update workflow.

## Workstream aliases
- `/coord` — COORD, Coordination.
- `/sfd` — SFD, Source-First Development.
- `/arc` — ARC, Architecture and Integration.
- `/tst` — TST, Testing and Verification.
- `/adm` — ADM, Development Administration.
- `/sys` — SYS, In-app System Administration.

## Execution rules
- Keep tasks focused and split larger tasks into manageable steps.
- Continue automatically through routine work; ask only when user input, approval or a hard capability limit is genuinely required.
- Do not claim background work between messages.
- Verify material changes after saving.
- Recommend the next command at the end of a MyAi task/report.
