# MYAI 2.0 — WORKFLOW COMMANDS

Commands are conversational workflow conventions. They are not native ChatGPT command handlers and do not create background execution.

## Global commands
- `/remember` — recover relevant project context and current checkpoint.
- `/next` — perform the next focused task.
- `/continue` — repeat the task cycle until a genuine blocker, required user input/approval or capability limit occurs.
- `/status` — concise current status.
- `/goal` — open the interactive Goal Selection Centre, styled like `/c`. Show the overall vision, milestones and all goals with evidence-based status, with a selectable button for each goal. The user can set the working priority by selecting a goal. After selection, reassess/reorder the Task Line while preserving history and future-readiness; then automatically recommend the most useful next command. Recommendation never executes work. G-03 remains current until the user selects another goal.
- `/task` — read [TASKS.md](TASKS.md), the assistant-maintained practical roadmap showing how to reach each goal. List incomplete, deferred, blocked, awaiting-decision and unverified work with dependencies, priorities and remaining acceptance evidence.
- `/priority` — read the Goal Line first, then assess the Task Line against it. Recommend the best next task by contribution to the user's current goals, dependencies and blockers. If a goal has changed, revise the affected Task Line before recommending execution.

- `/task/priority` — compare the Goal Line with the Task Line, then display the practical tasks in priority order for reaching the selected active goal. Include task status, dependencies/blockers and distinguish essential from optional work; do not execute tasks or automatically invoke `/continue`. The user reviews the ordered list and decides what to do next. If the user subsequently enters `/task/priority/continue`, execute the highest-priority approved task and continue through routine work until a genuine blocker, required user decision/input/permission, or capability limit is reached. Preserve all goals, approved tasks and approval boundaries; do not omit failed, blocked, unverified or awaiting-approval tasks.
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


## Automatic next-command recommendation
- At the end of a /goal selection/reassessment, and at the end of relevant MyAi task/progress reports, recommend the single most useful next command based on the current goal, task order, blockers and evidence.
- Explain briefly why that command is appropriate. Keep recommendations actionable and specific; do not present a long command menu when one next step is clear.
- Recommendation is advisory only. Never execute the recommended command until the user explicitly invokes it.
- Do not create or use a separate /nextcmd command unless the user approves that command name.
- /task/priority is review-only. /task/priority/continue is the explicit task-execution instruction; it continues until a genuine blocker or user input/approval is required.
- These are ChatGPT conversational workflow conventions, not native Android commands or background processes.
