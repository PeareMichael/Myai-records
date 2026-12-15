# MYAI 2.0 — WORKFLOW COMMANDS

Commands are conversational workflow conventions. They are not native ChatGPT command handlers and do not create background execution.

## Global commands
- `/remember` — recover relevant project context and current checkpoint.
- `/c` — open the Command Centre, showing the current command shortcuts and work controls. Include `/goal` as a selectable command with the description “Show programme goals and progress.”
- `/next` — perform the next focused task.
- `/continue` — repeat the task cycle until a genuine blocker, required user input/approval or capability limit occurs.
- `/status` — concise current status.
- `/goal` — open the interactive Goal Selection Centre, styled like `/c`. Show the overall vision, milestones and all goals with evidence-based status, with a selectable button for each goal. **Inside every goal selection box, also show that goal's individually determined recommended next command and a brief reason.** Base each recommendation on the latest authoritative Task Line, goal status, dependencies, blockers and available evidence; do not show a generic recommendation or imply that the command is already active. Recommendations are guidance only and do not execute work. The user can set the working priority by selecting a goal. After selection, reassess/reorder the Task Line while preserving history and future-readiness; then automatically recommend the most useful next command for the newly selected state. G-03 remains current until the user selects another goal.
- `/task` — read [TASKS.md](TASKS.md), the assistant-maintained practical roadmap showing how to reach each goal. List incomplete, deferred, blocked, awaiting-decision and unverified work with dependencies, priorities and remaining acceptance evidence.
- `/priority` — read the Goal Line and current Task Line, then reassess task order against the user's current goals, dependencies, blockers and every separately activated workflow configuration. When `/l3` is active, make the Task Line L3-compliant: prioritise work executable through authorised GitHub access without routine file transfers; identify physical-device tasks as awaiting user action; retain and visibly classify tasks that cannot be completed under L3 rather than deleting or silently skipping them. Preserve task IDs, goals, history and approval boundaries. Update the existing Task Line where the priority/order genuinely changes, then recommend the best next task. Review/reprioritisation only; do not start execution.

- `/task/priority` — compare the Goal Line with the Task Line, then display the practical tasks in priority order for reaching the selected active goal. Include task status, dependencies/blockers and distinguish essential from optional work; do not execute tasks or automatically invoke `/continue`. The user reviews the ordered list and decides what to do next. If the user subsequently enters `/task/priority/continue`, execute the highest-priority approved task and continue through routine work until a genuine blocker, required user decision/input/permission, or capability limit is reached. Preserve all goals, approved tasks and approval boundaries; do not omit failed, blocked, unverified or awaiting-approval tasks.
- `/task/priority/continue` — explicitly execute the highest-priority approved task from the reviewed Task Line, then continue through routine approved work until a genuine blocker, required user decision/input/permission or capability limit occurs. Reassess dependencies before each task; preserve goals, task IDs, history and approval boundaries. Do not bypass blocked, unverified, failed, awaiting-approval or physical-device steps.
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
- `/speed` — present practical execution-speed options and recommend one before acting; after the user approves a mode, show the dependency breakdown and proceed within that mode. **Every option and the approved plan must include an estimated time**: give a realistic range for the next deliverable and, where useful, the full goal; state the key assumptions, confidence (high/medium/low), and what is included or excluded. Separate estimated active work time from elapsed time that depends on GitHub/CI queues, downloads, user responses or physical-device testing. Recalculate the estimate when new evidence, failures or scope changes materially affect it. Never present estimates as guarantees or claim background progress.
- `/chatgpt review` — review how ChatGPT handled a task: explain the actual tools/functions used, information accessed, changes attempted/completed, approval boundaries, verification, limitations and improvements. Never claim unperformed actions or expose hidden internal reasoning.
- `/chatgpt update` — work on the approved ChatGPT workspace/system update.
- `/stop update` — stop that update workflow.

## Command menu — independent controls
- `/task` — choose/review the ready task from the Task Line. It is a standalone command.
- `/sfd` — activate Source-First Development rules. It is a standalone development-mode command.
- `/l3` — activate L3-compatible workflow rules. When the user says **“L3 is active”**, interpret this as a statement that they are now using/operating from their physical Xperia L3 phone. Treat it as the signal to adapt all subsequent MyAi work to the L3 phone's capabilities and constraints, not as a claim that a ChatGPT-only toggle has been switched. Apply L3 rules across the active workflow until the user says they are no longer using the L3 device or explicitly changes device context.
- These are separate menu commands/configurations and must remain independently visible and selectable in the /c Command Centre. They can also be applied together using the optional multi-command shortcut `/task/sfd/l3`. `/priority` must account for all currently active configurations when reassessing the one existing Task Line; in particular, active `/l3` rules constrain task execution method and priority, not the user's overall goals.

## Workstream aliases
- `/coord` — COORD, Coordination.
- `/sfd` — SFD, Source-First Development.
- `/arc` — ARC, Architecture and Integration.
- `/tst` — TST, Testing and Verification.
- `/adm` — ADM, Development Administration.
- `/sys` — SYS, In-app System Administration.


## L3 workstream status and deactivation

- **Current status (15 December 2026): DEACTIVATED by user instruction `/l3 deactive`.** Do not apply L3 coordination or initiate L3-specific execution/continuation while deactivated.
- `/l3-deactivate` or `/l3 deactive` — deactivate the L3 supporting workstream and its coordination. Preserve all L3 records, completed evidence, historical progress and unfinished items; do not delete or falsely complete them. Reactivation requires an explicit user instruction.
- `/l3-off` remains narrower: stop applying L3 device constraints when the user changes device context. It does not by itself deactivate the entire L3 supporting workstream.

## L3 — Xperia L3 command section

- `/l3 active` — enable parallel-development coordination between L3's independent task line and ChatGPT's task line. First inspect the latest authoritative shared task records and relevant checkpoints. Look backwards at L3's completed, interrupted and blocked work; identify its current active work; and look ahead at its confirmed next 3–5 planned tasks plus relevant wider upcoming work and dependencies where recorded. Distinguish confirmed plans from inferred predictions; never present predictions as commitments. Then select and carry out (subject to the user's existing approvals and workflow rules) the highest-priority useful ChatGPT-side task that can progress independently without duplicating, conflicting with, interrupting or pre-empting L3's current or planned work. Where useful, prepare prerequisites for L3 or plan integration around its expected outputs, but do not change L3's task line, task order, priorities, scope or workflow. Coordinate through shared authoritative GitHub records and verified outputs; recheck at sensible milestones and adjust ChatGPT's task selection when L3's actual progress or plans change. Preserve all existing MyAi goals, priorities, task IDs and approval boundaries. This command changes only how the ChatGPT task line is selected and coordinated; it does not take control of L3 or alter L3's own work. It is user-invoked conversational coordination, not live device detection, continuous monitoring or background execution. Do not claim awareness of L3's live activity unless supported by retrieved records or updates. Keep coordination active for subsequent ChatGPT-side task selection while the user indicates L3 remains active; stop applying it when the user says to stop or changes device context.

## Active workflow configuration and compatibility

- The phrase **“L3 is active”** means the user is currently using their physical Xperia L3 phone as the control device. It is a device-context declaration, not merely a ChatGPT mode toggle. Immediately adapt all MyAi workflows to that device context.
- While L3 is active, every command and multi-command inherits L3 constraints automatically. The user does not need to append `/l3` to each command. Existing commands keep their own purpose; L3 governs the permitted execution environment and handoff.
- Workflow configurations compose rather than replace one another: `/priority` still prioritises the existing Task Line; `/task` still selects work; `/sfd` still requires source-first development; `/test` still tests; `/build` still builds. Each performs its function through L3-compatible GitHub access where possible.
- Precedence: safety, explicit user approval and protected-data boundaries remain highest; then L3 execution constraints; then task-specific workflow instructions. If instructions genuinely conflict, preserve the task and report the conflict; ask only when essential.
- Never initiate local-phone development, routine file transfers, or device actions that L3 disallows. Mark physical-device steps as awaiting user action and continue independent approved GitHub work.
- When the user says they are no longer using the L3 phone, switch the active device context accordingly. `/l3-off` may be used as an explicit instruction to stop applying L3 device constraints; it does not delete L3 rules or records.
- The assistant cannot independently detect which physical phone is in use. Use the user's statement as the authoritative device-context signal. Carry this context forward through available project records/continuity when starting another chat; do not assume device detection or background monitoring.


This section groups the L3 operating mode, recovery command, progress report and multi-command shortcuts. Keep these visible together in the /c Command Centre.
- `/l3` — explicitly apply L3 device constraints to the workflow.
- `/task/sfd/l3` — select the highest-priority ready, approved task from the existing Task Line, execute it using Source-First Development, and apply L3-compatible GitHub-only handling, durable saving and read-back verification. Preserve task IDs, history, blockers, approval boundaries and physical-device handoffs. Continue through independent approved work; ask only when essential user input/approval or a capability limit requires it. This shortcut combines `/task`, `/sfd` and `/l3`; each remains independently selectable.
- “L3 is active” — user confirms the physical Xperia L3 is the active control phone; apply L3 constraints across all workstreams and commands.
- `/l3-off` — stop applying L3 device constraints when the user changes device context. Restrict work to authorised GitHub-accessible MyAi repositories/resources; do not rely on local phone files or require routine manual file transfers. Save durable work to GitHub, read back and verify changes, retain required build outputs in GitHub Releases/repository rather than relying on expiring artifacts, and identify tasks requiring physical-device action or testing by the user. This is a conversational workflow command, not a native phone command or background process.
- `/l3-auto` — recover and restart the L3 workflow after it stops or is interrupted. Resume from the latest verified checkpoint, then continue the approved `/priority/task/sfd/l3` cycle; diagnose and safely retry routine errors, defer non-essential choices, and ask only for genuinely essential user input/approval. This is a user-invoked recovery command, not an automatic watchdog; it does not run continuously in the background.
- `/l3-progress` — display a compact visual progress report for the current L3-enabled chat session and the separate L3 goal. Show session completion from explicitly tracked session work items, completed/remaining/blocked items and next action; show overall L3 goal completion as verified acceptance checks out of five, with percentage and evidence. Read the L3 progress ledger. Do not execute work, reprioritise the MyAi Task Line or change G-03. If no session tasks have been established, report session progress as not yet measurable rather than inventing a denominator. If a check lacks evidence, mark it unverified and award no completion credit.
- `/priority/task/sfd/l3` — optional priority-aware L3 multi-command shortcut: first reassess and order the existing Task Line against the active goal, dependencies, blockers and L3 constraints; then select the highest-priority ready, approved source-code task; execute it using Source-First Development; and enforce Xperia L3 GitHub-only rules (authorised GitHub resources, no routine file transfers, durable GitHub saving and read-back verification). Preserve task IDs, goals and history. Retain blocked, unverified, approval-dependent and physical-device tasks visibly; do not delete or silently skip them. **Resilient, continuous continuation and non-essential input policy:** keep executing the multi-command workflow through the available approved work, repeating the priority → task selection → SFD execution → L3 GitHub-only verification cycle. Do not stop the whole workflow merely because one task encounters a blocker. For each error, unexpected result or blocker, diagnose it, try a sensible safe fix and verify it; if that fails, try a reasonable alternative route or workaround and verify again. When user input appears necessary, first assess whether it is genuinely essential:
- If the question concerns an optional, cosmetic, low-impact or non-essential choice, do not interrupt the user. Choose the safest reasonable default consistent with existing approved decisions, or defer/skip that optional item, record it as deferred with the reason, and continue.
- If a task is blocked by missing information that can safely be avoided, park that task and continue with other independent, ready, approved tasks. Never silently delete or mark the parked task complete.
- Ask the user only when their decision/input/permission is genuinely essential to proceed safely or correctly; examples include new scope or conflicting requirements, material architecture or product decisions not already approved, sensitive data/security choices, destructive or irreversible actions, credentials/access, or required physical-device action. Explain the exact decision/action needed.
- Never bypass explicit approval boundaries, invent user consent, alter protected data, or make risky assumptions merely to keep moving.
- Continue with other independent ready tasks only when doing so will not bypass a dependency or compromise the blocked task. Reassess the Task Line as work completes and select the next highest-priority ready task.
- Continue for as long as useful approved work remains in the current invocation. This is not background execution: do not claim to keep working after the response or between messages. If all remaining work is blocked, requires essential user input, or exceeds available capabilities, report what was tried, what remains, and the specific reason you must pause. Never claim success or verification without evidence. This shortcut combines `/priority`, `/task`, `/sfd` and `/l3` for this workflow only; all four commands remain independently selectable.
- `/l3-auto/priority/task/sfd/l3` — recovery-first L3 multi-command: recover the latest verified checkpoint, then run `/priority/task/sfd/l3` using its resilient continuation and non-essential input policy. Continue approved work through the current invocation; pause only for essential user input/approval, a genuine blocker, or a capability limit. **One-tap continuation control for the complete multi-command:** whenever execution of this complete recovery-first multi-command reaches a stopping point or is interrupted and ChatGPT can still render a response, show a prominent red **CONTINUE** button. The button must submit the complete original command `/l3-auto/priority/task/sfd/l3` as a new user message in the current conversation, so the user does not need to copy or retype it. On re-entry, recover the latest authoritative checkpoint, inspect completed work and continue only remaining approved work; verify current state before actions to avoid duplicate edits, commits or other repeated side effects. Do not show a continue button that bypasses a required decision, approval, missing information, permission or physical-device action; explain the blocker instead. If all work is complete, say so rather than inviting a pointless restart. The button can only appear if ChatGPT can render a response; it cannot recover an app/platform termination that occurs before the button is displayed. It is a one-tap new-turn trigger, not background execution, an automatic watchdog or a guarantee against hard platform failure. This applies to the entire multi-command, not only `/l3-auto` or any individual component. It does not alter L3's independent task line.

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


## ChatGPT review and training
- /chatgpt review — review how ChatGPT handled the relevant task or request. Explain the intended approach, actual functions/tools used (only those genuinely used), information/files accessed, changes attempted and completed, approval boundaries, verification performed, limitations and remaining uncertainty. Identify errors, omissions or unnecessary steps and recommend specific workflow improvements.
- Use a useful user-facing explanation of actions and rationale; do not expose hidden chain-of-thought or private system instructions.
- If the target task or workflow is unclear, ask one focused question.
- Training means improving MyAi-specific instructions, command definitions, checklists, evaluation cases and collaboration procedures using explicit user feedback and approved decisions. It does not retrain or modify the underlying GPT model.
- For substantial work, provide a concise action summary: what was planned, what was actually done, what changed, what was verified and what remains. Keep routine/simple answers concise.



## Universal conversation continuity and one-tap continuation — user clarification, 15 December 2026
- Exact preserved user instruction: “Wait we need to tlk firist” — stop execution and talk first.
- For every meaningful MyAi work session, preserve a complete handover, not just code and task status. Capture current goal/task/subtask, progress and evidence, active workflow modes and device constraints, relevant conversation context, explicit user instructions/corrections/decisions/preferences, assistant-behaviour feedback, repositories/branches/files/commits, changes and verification, failures and attempted fixes, open decisions/approvals, blockers, exact next safe action and the exact continuation command.
- Record important conversational statements when they change how work must proceed. Examples: “wait, we need to talk first” means stop execution and discuss; a newer stop instruction overrides an earlier continue instruction. Do not turn a request to save the conversation into permission to continue implementation.
- At a safe stopping point or interruption, when further authorised work remains and ChatGPT can render a response, provide a prominent one-tap **CONTINUE** button that submits the complete continuation command for the active workflow as a new message in the same conversation. The button must resume from the latest authoritative checkpoint, inspect live state first, skip already completed actions and avoid duplicate commits or side effects.
- Apply this continuity/button principle broadly to meaningful MyAi workflows, not only the L3 multi-command. Preserve the existing L3-specific exact-command rule as a specialised implementation. Use the exact command appropriate to the current workflow; never use a generic button that might restart the wrong task.
- Do not offer a continue button when it would bypass a genuine user decision, approval, permission, missing information or physical-device action. State the blocker and ask only for the essential input. If the work is complete, do not show a pointless button.
- The button is an in-message user-triggered new turn. It is not a native operating-system pop-up, background process, watchdog or guarantee against a hard app/platform termination before the response is displayed.
- Keep the user informed with concise action transparency: distinguish read, plan, write, commit, build, automated test, physical-device test and release; report what actually happened and what was fetched back/verified.
- Preserve the user's talk-first boundary: if the user says to wait or talk before proceeding, stop task execution even if a previous command authorised continued work. Resume only after the user gives a new direction.
