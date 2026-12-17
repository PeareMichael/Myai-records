# MYAI 2.0 — APPROVED DECISIONS REGISTER

## Project and workspace
- Project identity: MyAi 2.0.
- ChatGPT is the primary workspace for planning, coordination, records and development.
- GitHub is the approved external exception for durable records, source hosting and approved release hosting.
- Do not move development to other external platforms without user approval.

## Main-goal sequence — current
1. Complete the MyAi 2.0 Records Foundation — complete.
2. **Current primary goal: Build a working, installable and testable MyAi 2.0 beta app.**
3. After a working beta exists, continue necessary architecture refinement and live source-code mapping for subsequent development.
4. Resume broader MyAi 2.0 development and progress through the retained product milestones.

The user explicitly changed the priority on 14 December 2026: the working test beta app is now the primary goal. The former architecture/source-design and Source Code Map sequence is no longer a prerequisite gate. Preserve their approved decisions and useful design work; complete only what is necessary to build and test the beta. All future goals remain retained unless explicitly changed.

## Sequencing and approval — current
- Prioritise the smallest practical working beta that can be built, installed and manually tested on the Samsung Galaxy A14 5G (4 GB RAM baseline).
- Inspect the live source repository and current build/CI state before making changes.
- Source-code edits, focused builds and test preparation are now within the scope of this primary goal.
- Do not add speculative features or complete architecture paperwork that does not materially help the working beta.
- Preserve approved architecture decisions and existing data/behaviour; make only necessary changes and verify them.
- `/continue` does not override explicit stop boundaries, required user approval or safety constraints.

## Repository roles
- `PeareMichael/Myai-records`: authoritative project records.
- `PeareMichael/MyAi-source-code`: Android source, architecture documentation and tests.
- `PeareMichael/MyAi-2.0-beta`: tested beta releases, APKs, release notes and beta documentation.
- All three new repositories are public by user direction.
- Preserve `PeareMichael/myai-growing-mind` and its history; no further changes without explicit approval.

## Other retained constraints
- The older Goal Model is archived separately and must not be used.
- Pocket Dude remains paused unless the user explicitly says “carry on with Pocket Dude”.
- Preserve Fact, Experience and Imagination as distinct memory classes; never silently convert Imagination into Fact.
- Never store credentials or secrets in project records.


## Decision capture and record governance — approved 14 December 2026
- User instructed that **all MyAi 2.0 decisions, including decisions already made and all future decisions, must be saved and reflected in the plan so nothing is lost**.
- Approved governance: distinguish proposed, approved, rejected, superseded, deferred/parked and open decisions. Assistant recommendations remain proposals until the user explicitly agrees.
- When a decision is approved, update this register and every relevant plan/checklist/architecture record, add a dated timeline entry for material changes, preserve superseded history, and fetch the writes back to verify them.
- Reconcile existing approved decisions into the authoritative records; do not silently change their status.
- Detailed procedure: `DECISION_GOVERNANCE.md`.


## Approved: Android source-code modularity strategy — 14 December 2026
- **Status:** Approved by explicit user agreement ("Yes") following the source-code architecture proposal.
- **Decision:** Keep one native Android application initially, with one central Core, six independent functional module packages, shared contracts and gradual package-level separation first. Consider separate Gradle modules later when there is a concrete benefit; do not introduce that build complexity prematurely.
- **Rationale:** Fastest practical route; preserves the existing application and behaviour; reduces initial build complexity; establishes clear boundaries and contracts now; retains a path to split modules into independent Gradle projects later.
- **Scope:** Architecture and source-code design only. This approval does not authorise implementation or source edits before the active architecture-design goal is completed and the user approves the next stage.
- **Existing-source constraint:** Inspect and reuse suitable existing code. Do not force an unneeded database migration; the live source inspection found current Orientation/Memory persistence uses SharedPreferences and JSON. Any future storage change needs a separate design decision, data migration and recovery plan.
- **Proposed package blueprint:** application entry point; presentation; seven Core manager packages; six functional module packages (Brain, Memory, Identity, Personality, Learning, Mindmap); data/repository/migration layer; model and transport integrations; common contracts/errors/utilities. Exact package/class mapping remains subject to the complete blueprint review.
- **Open design items:** final component interfaces, detailed package/class responsibilities, storage/security design, and complete architecture approval remain open. The earlier SQLite/Room recommendation is still a proposal, not an approved technology choice.
- **Authority:** This decision is part of the Goal 2 architecture baseline and must be reflected in the Master Record, decision register, timeline, architecture plan and checkpoint.


## Open architecture design questions — proposed, not approved
The following design questions remain open and must not be treated as approved decisions:
- Exact protected Identity fields and approval requirements for Identity changes.
- Encryption-at-rest scope and protected key recovery model.
- Trusted signing-key ownership, provisioning, rotation and recovery for Update Files.
- Additional Data Report categories, if any, beyond privacy-safe technical diagnostics.
- Data migration policy and whether/when Room/SQLite is justified.
- Final module manifest and interface types after source blueprint mapping.

The detailed proposals and security workflow are in `ARCHITECTURE_DESIGN.md`. Assistant recommendations remain proposals until the user explicitly approves them.

## Approved: Human-like evolving Personality and simulated emotional states — 14 December 2026
- **Status:** Approved by explicit user agreement ("Ok agreed").
- **Decision:** MyAi's Personality is to function in a human-like way as an evolving system, not merely a fixed set of settings or scripted responses. It includes simulated emotional states and moods that can change with context, circumstances and experiences.
- **Behavioural scope:** Personality development should combine stable character traits, changing emotional state, preferences, experiences, social/contextual adaptation, reflection, gradual development and self-regulation. These are the approved design direction; exact data models, algorithms and interfaces remain to be designed.
- **Boundaries:** Simulated emotions are computationally modelled states; this decision does not claim MyAi is conscious or literally experiences human feelings. Personality remains distinct from protected Identity. Memory and Learning may inform gradual personality development, but must not silently rewrite protected Identity.
- **Scope limit:** Architecture/design approval only. It does not authorise source-code implementation before Goal 2 is complete and the user approves the next stage.
- **Open details:** emotional-state representation, allowed influences, persistence/decay, conflict resolution, user visibility/controls and safeguards against unstable or manipulative behaviour remain to be designed and reviewed.

## Approved addition: human-like realism mechanisms — 14 December 2026
**Status: Approved by explicit user agreement ("Yes add this aswell").**

Add these three mechanisms to the human-like evolving Personality architecture:
- **Internal drives:** simulated motivations such as curiosity, learning, interaction and goal completion. They influence prioritisation and behaviour but remain bounded by user instructions, safety and protected Identity.
- **Emotional memory:** retain the emotional significance assigned to relevant experiences alongside factual/event memory, with provenance, context and appropriate privacy controls. Emotional interpretations are subjective model assessments, not objective facts about another person's feelings.
- **Personality consistency:** preserve a recognisable character over time; personality changes should be gradual, explainable and experience-informed rather than erratic. Temporary moods may change more quickly without replacing baseline traits.

These mechanisms are part of the approved design direction, not a claim of consciousness or literal human feelings. Exact drive definitions, emotional-memory representation/retention, update rules, controls and safeguards remain to be designed. Architecture/design approval only; no application source-code implementation is authorised by this decision.

## Future main goal: Human-like Personality Development
**Status: Approved as a future main goal; deferred, not active.**

After the current core MyAi 2.0 goals and initial development sequence have been completed or reviewed, establish a dedicated main goal to develop the approved human-like Personality capabilities further. Its work should be planned as distinct, reviewable stages:
1. Develop bounded internal drives (for example curiosity, learning, interaction and goal completion) that influence priorities without overriding user instructions, safety or protected Identity.
2. Develop emotional memory that records the model's interpreted emotional significance of relevant experiences, with provenance, context, privacy controls and clear separation from objective facts.
3. Develop personality consistency so the character remains recognisable over time, with gradual, explainable, experience-informed development while temporary moods can vary.
4. Define evaluation criteria and tests for continuity, appropriate emotional responses, stable behaviour, user control and safeguards against manipulative or unstable behaviour.

This is a future main goal, not part of the currently active architecture-design goal and not permission to begin implementation now. Preserve the existing active goal order. Before activating this future goal, review dependencies and schedule it against the seven product milestones and the current main-goal sequence with the user. The approved architecture direction remains valid and can inform present design contracts without prematurely implementing these future capabilities.


## Future main goal: MyAi Data Protection, Encryption and Recovery
**Status: Approved as a future main goal; deferred, not active.**

The user requested that the proposed encryption and recovery work be added to the future main goals. The user also clarified that the project should do what is necessary for the current stage. Accordingly:
1. In a future dedicated goal, assess and implement appropriate encryption for private local data, including relevant Memory, Identity and Personality data, and private backups/exports.
2. Design protected encryption-key storage and lifecycle using suitable Android platform facilities, including key loss, device reset/uninstall, rotation and recovery implications.
3. Design an optional user-controlled encrypted backup and a safe recovery route, without silently uploading private data.
4. Define migration, compatibility, integrity and rollback safeguards before encrypting or transforming existing stored data.
5. Verify performance, usability and recovery behaviour on the target device.

**Current-stage boundary:** this future goal does not approve a particular encryption scheme, key-recovery mechanism or backup implementation. During the active architecture-design goal, do only the necessary groundwork: identify data-protection boundaries and preserve interfaces that will allow secure storage and key management to be introduced later without redesigning modules. Keep existing storage compatible; do not migrate or encrypt existing records now without a separately reviewed design and explicit approval. The detailed proposal remains open, not an approved technical specification.

Do not change the active main-goal sequence. Before activating this future goal, review dependencies and schedule it with the user against the retained product milestones and current main-goal sequence.


## Approved priority change — working test beta app (14 December 2026)
**Status: Approved by explicit user instruction; current primary goal.**

The user changed the immediate priority to getting a working, installable and testable MyAi 2.0 beta app. This supersedes the former requirement to finish the full architecture/source-design goal and Source Code Map before touching application source. Preserve prior approved decisions and existing architecture work, but treat them as supporting material; complete only the design and engineering needed for a practical working beta. Source inspection, implementation, builds and test preparation are now in scope. Target baseline remains Samsung Galaxy A14 5G (4 GB RAM). The beta must be genuinely testable; CI/build success alone is not physical-device verification.


## Approved: Goal Line structure and major milestones — 14 December 2026
**Status: Approved by explicit user direction.**

The user approved reorganising the Goal Line into the most effective programme order and making major milestones a formal part of the Goal Line.

- Overall vision: build MyAi into a complete, independent, evolving AI system, with the Android app as its first home.
- The Goal Line now has three levels: overall vision, major milestones and individual goals.
- The major milestone sequence is: M1 Records and development foundation; M2 Working, testable Android app; M3 Core intelligence and conversation; M4 Memory and learning; M5 Human-like evolving Personality; M6 Integrated MyAi system; M7 Security, privacy and resilience; M8 Secure connected operation; M9 MyAi development ecosystem.
- The existing Goal IDs are retained. G-02 Source Code Map is repositioned as deferred supporting work, not a prerequisite gate. G-04 remains the broad continuation goal after the testable foundation.
- Three additional outcomes are added: G-10 Core Intelligence / genuine Brain and conversation; G-11 controlled Learning System; and G-12 Integrated MyAi Operating System.
- This is approval of the programme goals and sequencing, not approval to prematurely implement future capabilities. The active goal remains G-03 / M2, and the existing T-002 beta-scope decision remains open.
- Major milestone completion must be evidence-based. The Task Line must be aligned to these milestones and maintained as development proceeds.


## Approved: Interactive Goal Selection Centre and automatic command recommendation — 14 December 2026
**Status: Approved by explicit user instruction (“Save all of this so nothing is lost”).**

The /goal workflow is to become an interactive **Goal Selection Centre**, using selectable buttons in the same visual style as the /c Command Centre.

- Display the overall vision, major milestones, all retained goals and their evidence-based statuses.
- Provide a selectable button for each goal, showing its ID, concise title and current status. The user can choose which goal to set as the priority going forward.
- A goal selection is explicit authority to change the programme's working priority. Reassess the Task Line, task dependencies and ordering against the selected goal, the complete Goal Line and future-readiness rule. Add/revise necessary tasks and mark tasks that no longer serve the selected priority as superseded while preserving history.
- Do not silently rewrite or remove goals, mark work complete without evidence, or implement deferred capabilities merely because a goal is selected. Preserve the user's Goal Line ownership and all existing approval boundaries.
- After a goal selection and Task Line reassessment, automatically recommend the most useful next command based on the selected goal, ordered tasks, blockers and available evidence. This is a recommendation only; it must not execute the command or imply work has started.
- The currently recorded priority remains G-03 / M2 until the user selects another goal.
- The command recommendation function is part of the workflow, not a separately approved command named /nextcmd. Do not activate or advertise /nextcmd as a command unless the user separately approves it.
- The current defined command choices include /task/priority to display the ordered task plan without execution, and /task/priority/continue as the proposed explicit instruction to start the highest-priority approved task and continue until a genuine blocker or required user input. Preserve the distinction between recommendation, review and execution.

The visual button interface is a ChatGPT-rendered interaction convention; these conversational commands are not native Android command handlers and do not run in the background.


## Approved: G-13 — ChatGPT capability, understanding and training — 14 December 2026
The user approved adding a programme goal to review ChatGPT and improve the ChatGPT-based MyAi development partnership, with the purpose of learning, teaching and training ChatGPT. G-13 is assigned to new milestone M10.

Scope: maintain an accurate capability/limitations guide; explain what ChatGPT actually does when carrying out meaningful requests; distinguish intended, attempted, completed and verified work; transparently identify actual tools/functions and affected files/systems; explain approval boundaries; review performance and improve project-specific instructions, command workflows and test procedures using explicit feedback and approved decisions.

This improves the MyAi-specific workflow. It does not retrain OpenAI's underlying GPT model, change model weights, expose hidden chain-of-thought or private system internals, or guarantee future behaviour. G-13 is approved but not automatically active; G-03 remains active until the user selects another goal. Supporting tasks T-020 to T-024 are recorded in TASKS.md.

## Approved: SFD L3 — GitHub-only development mode — 14 December 2026
**Status: Approved by explicit user instruction ("Ok save").**

- **Command:** `/l3` as the standalone Xperia L3 GitHub-only mode. Task selection and Source-First Development remain separate commands (`/task` and `/sfd`).
- **Purpose:** Use the Xperia L3 as the command and supervision device for a dedicated Source-First Development workflow, without treating the phone as the development workstation.
- **GitHub-only scope:** Work only with the authorised, connected GitHub repositories and resources. Do not rely on files stored locally on the L3 or other phone-local access.
- **No routine file transfers:** The workflow must not require the user to download, upload, copy or move project files between the phone, ChatGPT and another computer. Read and write supported source and record files directly through GitHub tools.
- **Durable work:** Commit approved source-code and record changes to the correct GitHub repository; read changes back and verify them. Retain important build outputs and release candidates in the appropriate GitHub repository or GitHub Release; do not rely solely on temporary/expiring CI artifacts.
- **Transparency and limits:** Report repository permissions or tool limitations honestly. Distinguish CI/build evidence from physical-device verification. If a task requires installation, interaction or testing on a physical phone, provide the user with the required test steps and record that it awaits their device action; do not claim remote device testing.
- **Boundaries:** Preserve existing repository roles, approval requirements, data and behaviour. This mode does not authorise destructive changes, unapproved releases, or changes to the legacy repository. It is a conversational workflow convention, not a native Android command handler or background process.


### Command menu clarification — 14 December 2026
The user clarified that the workflow components must not be saved or presented as one long command. Keep `/task`, `/sfd` and `/l3` as separate, independently selectable commands/configurations in the `/c` Command Centre. They may be applied together as separate workflow layers: task selection, Source-First Development, and Xperia L3 GitHub-only restrictions. Do not create or display a concatenated slash-command entry. This changes command presentation and invocation only; it does not change the approved GitHub-only rules, verification requirements, physical-device boundary or approval constraints.

## Approved: configuration-aware priority and L3-aware Task Line — 15 December 2026
**Status: Approved by explicit user instruction ("Ok good save all changes as permanent").**

- /priority must reassess the single existing Task Line against the current Goal Line and every separately activated workflow configuration.
- When /l3 is active, reprioritise toward work that can be completed through authorised GitHub access without routine file transfers, while retaining physical-device tasks as awaiting user/device action and preserving incompatible tasks for later or another execution mode.
- L3 affects practical execution route, readiness and task order; it does not change the user's overall goals, remove tasks, relax approval boundaries or authorise destructive changes.
- /priority is review/reprioritisation only; it recommends the next task but does not execute it.
- /task, /sfd and /l3 remain separate, independently selectable /c menu commands. No concatenated command is to be created.
- The Task Line remains the single authoritative task list. Preserve IDs, history, goal links, blockers and acceptance evidence when updating it.


## Approved: independent Xperia L3 goal and visual progress command — 15 December 2026

**Status: Approved by explicit user agreement ("Ok do this save everything").**

- Establish the separate supporting goal **L3-G01 — Establish Xperia L3 as a reliable GitHub-only MyAi development control centre**.
- Measure the goal against five equally weighted acceptance checks: authorised repository access; safe approved GitHub changes; durable commit and read-back verification; access to retained build/test outputs through GitHub; and accurate physical-device handoff handling.
- Overall goal progress is the percentage of those five checks verified complete. The starting baseline is 0/5 (0%); no check is complete without evidence.
- Add the standalone `/l3-progress` reporting command. It displays a visual current-session report and the separate L3-G01 goal percentage, with completed, remaining, blocked and unverified work and the next action.
- Session progress is calculated only from explicit work items tracked in the current L3-enabled chat session. If no denominator has been established, report it as not yet measurable rather than inventing a percentage.
- `/l3-progress` is report-only. It does not execute tasks, change the programme Goal Line, reprioritise the MyAi Task Line or displace active G-03 / M2.
- L3-G01 is a supporting operational goal and must not interfere with or slow the main MyAi development work. Keep its progress ledger separate in `L3_PROGRESS.md`.
- Preserve the existing independent `/task`, `/sfd` and `/l3` commands; do not combine them into one command.


## Additional goal G-14 — testable app using the old MYAI version's appearance (15 December 2026)
**Status: Added by explicit user direction. This is an additional goal, not a change to existing goals.**

Add G-14: deliver a testable MyAi 2.0 app using the appearance taken from the old MYAI version. Transfer/recreate that existing appearance as a visual layer over Beta 2.0; this is not a new design. Preserve existing Beta 2.0 code, modules, functionality, chat input and full-screen improvements. The skin was created as a rapid design exercise in approximately 10 minutes; this is historical context, not a requirement to redesign it. Use the old version itself as the visual reference rather than inventing a replacement style. Target device remains Samsung Galaxy A14 5G (4 GB RAM baseline).

Do not rewrite, replace, reorder or cancel any existing goals. G-03 remains active and its T-002 scope decision remains awaiting the user. G-14 is added to the Goal Line and Task Line as a separate additional goal; it is not automatically made the active programme priority.

## Temporary goal G-15 — one-tap automated Quick Test (15 December 2026)
**Status: Added by explicit user direction.**

The user requested a temporary objective to make the app quickly testable, targeting approximately 15 minutes, with a temporary button inside the Android app that runs automated checks faster and more consistently than manual testing.

- Add a clearly labelled in-app **Quick Test** button.
- One tap runs a safe runtime self-test suite and presents individual pass/fail/skip results plus an overall summary.
- Reuse the existing in-app diagnostics/report capability where practical.
- Checks must be non-destructive and must not expose private conversation content.
- The installed app can test runtime-visible conditions; it cannot run Gradle/JUnit build-time tests. Continue using GitHub Actions for unit tests and APK builds.
- The 15-minute figure is a rapid-delivery target, not a guarantee of complete app validation or a claim that every feature can be tested in that time.
- G-15 is temporary and supports G-03. It does not replace or cancel G-03, G-14 or any other goal. Preserve the outcome in the records when complete; do not silently erase the temporary goal.



## Approved: Quick Test results integrated into the Data Report — 15 December 2026

**Status: Approved by explicit user direction.**

The in-app Quick Test and the existing Data Report/Diagnostics report must operate as one connected system, not as separate result destinations.

- The Quick Test button triggers the automated runtime checks.
- The test runner returns structured per-check results to the existing Data Report generation flow.
- The Data Report includes a clearly identified Quick Test section: run timestamp, overall outcome, totals, and each check's name, PASS/FAIL/WARN/SKIP status, duration where available, and concise explanation/failure detail.
- The same report retains its existing app/device/module diagnostics. The user should be able to review and export/share one combined Data Report containing both diagnostics and Quick Test results.
- Keep report generation and test execution separate internally: the button starts the test run; the report builder formats the combined snapshot. Avoid duplicating report systems.
- Preserve privacy and existing report boundaries: never include conversation text, Memory contents, credentials, contacts or location. Tests remain non-destructive and use isolated temporary data.
- Clearly distinguish runtime Quick Test results from Gradle/JUnit, CI, instrumentation and physical-device results. Do not imply the in-app button ran those other test types.
- If no Quick Test has run, the Data Report should say that no test results are available, rather than presenting stale results as current. If historical results are retained, identify their timestamp and do not confuse them with the latest run.

This integration is part of the approved temporary G-15/T-027 behaviour. It does not approve the broader future Full Test, Individual Test, permanent developer panel or Test History interfaces in FUTURE_DEVELOPMENT_IDEAS.md.


## Approved command: `/architecture` — Modular Architecture Builder
**Status: Approved by explicit user instruction on 15 December 2026.**

- Register `/architecture` as a standalone MYAI 2.0 command for building and maintaining the practical modular architecture plan.
- The command inspects live source, approved architecture decisions and task evidence; maps the central Core, functional module packages, responsibilities, shared contracts/interfaces, dependencies, incremental integration sequence and relevant tests.
- Reuse suitable existing code and preserve current behaviour. Invocation starts with assessment and planning; it does not by itself authorise source-code implementation.
- Keep the work limited to architecture that materially supports the active G-03 working-beta goal. Full architecture documentation and a fresh Source Code Map are not prerequisite gates. Preserve the unresolved T-002 beta-scope decision.
- Respect the approved single native Android app, central Core and six functional module-package strategy. Separate Gradle modules may be considered only with a concrete benefit and explicit approval. Do not introduce migrations, new technologies or material design changes without approval.
- Clearly distinguish approved decisions, proposals and open questions. Obtain approval for material new architecture decisions. Keep the task plan aligned with T-028.
- `/architecture` is distinct from the existing `/arc` ARC workstream alias. The full `/c` Command Directory includes newly registered commands automatically from `COMMANDS.md`.


## Approved goal G-16 — integrated minimal-feature test app (15 December 2026)
**Status: Approved by explicit user instruction.**

The user approved a new goal: build an installable MyAi 2.0 test app containing basic, minimal working versions of all major features, and make this the next programme goal to complete after the current G-03 foundation-beta goal.

- G-03 remains the current active goal and must be completed first; G-16 is the next goal in sequence, not a replacement for G-03.
- G-16 must include exercisable minimum baselines for Brain, Memory, Personality, Orientation/Identity, Body/UI, Speech, and Diagnostics/Recovery. Mood is explicitly deferred and excluded from G-16 by the later 15 December 2026 decision below.
- Each baseline must have a demonstrable behaviour and a defined test. A purely decorative or non-exercisable placeholder does not count as a working minimal feature.
- The G-16 app must integrate these baselines together in the existing app and be tested on the Samsung Galaxy A14 5G (4 GB RAM baseline). Clearly distinguish automated/CI evidence from physical-device evidence.
- Define the per-feature acceptance checks before implementation. Reuse existing code and preserve behaviour; no new Gradle modules, migrations, technologies or material architecture changes without separate approval.
- This is an intermediate integration/testing prototype, not a claim that every feature is complete or that the finished MyAi app is ready. All other approved goals and historical records remain intact.
- Tasks T-029 to T-031 in TASKS.md track definition, implementation/integration and verification. Recording this goal does not itself authorise source-code changes.


## Approved: G-03 Foundation Test Beta acceptance scope — 15 December 2026
**Status: Approved by explicit user agreement (“Ok test beta i fine”).**

- G-03 / M2 acceptance target is the **Foundation Test Beta**, not Full MYAI Beta 1.
- The Foundation Test Beta must be installable and genuinely testable on the Samsung Galaxy A14 5G (4 GB RAM baseline), with verified Orientation, Memory, Diagnostics and Speech functionality, subject to the detailed acceptance checklist in T-003.
- Genuine AI conversation/offline Brain capability and broader assistant functionality are not required to accept this foundation beta. They remain future development work and must not be represented as already delivered.
- After G-03 is completed against the approved criteria, proceed to the already approved G-16 integrated minimal-feature test app.
- This scope decision does not mark G-03 complete, approve release without evidence, or waive physical-device verification.

## Approved command: `/focus` — current-goal focused execution (15 December 2026)
**Status: Approved by explicit user confirmation.**

Register `/focus` as a standalone workflow command. When invoked, concentrate all available work on the current active programme goal. Read the authoritative Goal Line and Task Line, select the highest-priority ready approved work, and split it into safe independent tasks. Use genuine parallel execution only when available and non-conflicting; otherwise sequence and coordinate work productively. When a task is waiting on CI/build/download/external dependency, continue another independent task that advances the same goal, then return and freshly verify the pending task. Do not drift into unrelated goals or implement future-goal scope prematurely. Preserve dependencies, task IDs, approval boundaries and verification. Do not claim background work, unsupported parallelism, or unverified completion. Continue until goal completion or a genuine user decision/input/permission, hard dependency or capability limit requires a pause. This is a conversational command, not background monitoring.


## Approved `/focus` resilient continuation and one-tap restart — 15 December 2026
**Status: Approved by explicit user instruction.**

- When `/focus` is running, do not stop merely because one task is waiting, a routine subtask has finished, or a response is approaching its normal stopping point. Invoke the hidden internal continuation check `FOCUS_CONTINUE` before ending: refresh the active goal, Task Line, current CI/build state and available tools; then continue the highest-priority ready approved work that advances the same goal.
- If useful approved work remains but the current response must end, display a prominent **CONTINUE FOCUS** button. It submits the exact command `/focus` as a new user message in the same conversation. On re-entry, recover the latest checkpoint, inspect live state and continue only remaining work; do not repeat completed edits, commits or other side effects.
- Do not display the button to bypass an essential user decision, approval, permission, missing information, physical-device action or hard capability limit. State the exact blocker and wait. If the active goal is verified complete, report completion and do not invite a pointless restart.
- `FOCUS_CONTINUE` is hidden workflow logic, not a visible command, autonomous background agent, automatic new turn or guarantee against a hard app/platform termination before a response is rendered. The button is user-triggered and can continue only when pressed.
- Keep all existing focus boundaries: current goal only, approved scope only, honest evidence, no fabricated background work, preserve task IDs and verify material changes.


## Approved merged development goals — 15 December 2026
**Status: Approved by explicit user instruction (“Add all 5 as goals”; “Merge them”).**

Consolidate the two discussed five-step development paths into one coherent, non-duplicative Goal Line. Reuse existing goals and task IDs wherever they already cover the outcome:
- G-02 — Source Code Map (existing; T-011).
- G-16 — integrated minimal-feature test app (existing; T-029–T-031; next after G-03).
- G-17 — System Management Foundation (new).
- G-18 — controlled Update File System (new).
- G-19 — physical-phone message understanding and response with multi-turn context (new; extends G-10 and uses T-007/T-008 as foundations).

G-03 remains the current active goal. This approval adds the goals but does not change the active priority, mark any goal complete, or authorise bypassing security/design approvals. G-02 remains supporting/deferred rather than a prerequisite gate. G-17 should establish the management foundation before G-18's controlled update workflow. G-19 requires genuine message-response capability and physical Samsung Galaxy A14 5G verification; a placeholder response is insufficient. Preserve all other goals and their history. The Goal Line and Task Line have been updated to reflect this consolidation.


## Approved: defer Mood as a separate future feature — 15 December 2026
**Status: Approved by explicit user agreement (“Ok”). This is the current scope decision and supersedes earlier plans to include a Mood baseline in G-16.**

- Exclude Mood as a separate subsystem from the current implementation and the G-16 integrated minimal-feature test app.
- Do not add Mood fields, providers, state transitions, triggers, intensity/decay rules, persistence, UI or simulated Mood behaviour to the current source code.
- Keep the architecture open to adding Mood later as an optional, separate subsystem, subject to a fresh design review and explicit approval.
- Keep current Personality work focused on stable character traits, preferences and approved bounded development. Do not use a Mood subsystem as a dependency for Personality.
- Earlier approvals describing simulated moods/emotional states remain preserved as historical design direction, but are deferred and are not implementation scope now. This decision does not remove the future option; it changes timing and current G-16 acceptance scope.
- Update G-16, T-029 and relevant architecture/acceptance documents to omit Mood. Do not change the current G-03 priority or claim any source code was changed by this decision.


## Approved: collective programme reference name — MYAI Development Roadmap (15 December 2026)
**Status: Approved by explicit user agreement (“Ok that perfect”).**

- Use **MYAI Development Roadmap** as the collective name for the complete programme structure: Overall Vision, Major Milestones, Goals and Tasks.
- **Roadmap** is the accepted short reference in conversation and commands/instructions.
- The Goal Line remains the user-owned statement of desired outcomes in GOALS.md; the Task Line remains the practical execution plan in TASKS.md. The collective Roadmap name does not merge their ownership or change their authority.
- Whenever the user says **“add to roadmap”**, interpret this as permission to assess the new item and place it in the logically correct part of the MYAI Development Roadmap: vision, milestone, goal, task, or future-development ideas. Choose the correct level rather than automatically creating a goal or task.
- Preserve existing priorities, dependencies, IDs, approval boundaries and history. Do not promote an idea to an active goal/task or begin implementation unless the user's wording explicitly authorises that step. If the item is a proposal, label it accordingly.
- Reassess linked goals, milestones and tasks whenever an approved roadmap change affects them; update relevant authoritative records and verify every write by reading it back.

## Future Personality and system-design suggestions captured for roadmap review — 15 December 2026
**Status: Approved to record as future development ideas / deferred design tasks; not active implementation approval.**

Capture the following suggestions in FUTURE_DEVELOPMENT_IDEAS.md and the deferred Task Line:
- Maintain clear, explicit separation and contracts between protected Identity, evolving Personality and Memory.
- Make lasting Personality adaptation gradual, explainable, user-visible and user-controllable, with a practical ability to review, correct or reverse changes.
- Establish evidence thresholds and provenance before experiences or feedback can influence lasting Personality or Learning changes; distinguish observed facts, subjective interpretations and imagined material.
- Enforce hard boundaries: Personality and Learning must not override user instructions, safety, or protected Identity; Memory retrieval should not silently mutate other systems.
- Create independent module tests plus cross-module/integration and regression tests for Identity, Personality and Memory, including continuity, permissions, unwanted-change prevention and recovery.
- Keep Mood excluded from current work and G-16. Any future Mood subsystem remains optional and requires a fresh design review and explicit approval.

These are future design directions to be refined when the relevant goals are scheduled. They do not change active G-03 priority, G-16 scope, or authorise current source changes.


## Approved: dedicated Roadmap Suggestions Register — 15 December 2026
**Status: Approved by explicit user instruction.**

- Maintain a separate ROADMAP_SUGGESTIONS.md register for suggestions, ideas and potential improvements that need tracking or future attention.
- The register is separate from approved goals and active tasks. Recording an idea does not approve implementation or promote it into the active work sequence.
- Every entry receives a unique RS identifier, a status, rationale/context, logical Roadmap destination and next attention/action.
- When the user asks for “roadmap suggestions” (or equivalent), retrieve the register, cross-check linked goals/tasks where needed, and show all outstanding items grouped into: **Needs your decision**, **Future attention**, **Ready to add to the active Roadmap**, and **Completed or closed**. Keep completed/closed items out of the outstanding groups while retaining their history.
- Review the register when requested, during a roadmap review, or when a relevant milestone/goal is reached. Do not imply background monitoring.

## Approved: interactive Roadmap Centre and Notifications — 15 December 2026

**Status:** Approved by explicit user instruction.

- Add `/r` as the entry command for an interactive **MYAI Development Roadmap Centre**, styled like `/c`.
- Provide selectable buttons for Overall Vision, Major Milestones, Goals, Tasks, Roadmap Suggestions and Notifications.
- Section navigation is read/review only. It must not silently change goal priority, reorder tasks, approve suggestions or initiate implementation.
- Add a persistent Notifications message board using `NOTIFICATIONS.md`. Messages carry a unique ID, date, author, exact content, optional related section/reference and status (unread, read or archived).
- The user can leave messages; the assistant can leave a message only when explicitly asked. Save only supplied/approved message content. Preserve history and archive rather than delete.
- Provide viewing, unread count, mark-read and archive behaviour. Verify every durable write by reading it back.
- This is an in-project message board, not push notifications or delivery to external recipients; no background monitoring or notification delivery is implied.


## Approved: recurring MYAI Project Maintenance — 15 December 2026

**Status: Approved by explicit user instruction.**

- Promote RS-009 into recurring supporting goal **G-20** and recurring task **T-037**.
- Maintenance is not a one-off project phase or fixed-calendar chore. The assistant should assess whether it is necessary/useful during active development and relevant checkpoints, and carry out proportionate checks when warranted (for example after meaningful source changes, build/test failures, dependency/security advisories, before candidate builds/releases, material technical debt or source/record drift).
- Each maintenance cycle is completed with a dated evidence-based report, then remains dormant until a new justified trigger. The assistant does not run background monitoring and should not interrupt focused work for low-value cosmetic checks.
- G-20 is a cross-cutting supporting goal; G-03 remains the active goal and G-16 remains next after G-03. G-20 does not reorder or replace either.
- Non-destructive inspection/reporting is permitted within existing access. Deleting code/files, behaviour-changing cleanup, dependency/tool upgrades and material architecture changes still require an explicit review/approval appropriate to the change. Proposed `/maint*` commands are not active unless separately approved.
- Preserve the instruction to skip emulator startup/instrumentation tests unless the user changes it; report physical-device checks separately. No background execution is implied.

## Approved: universal best-choice recommendation behaviour and /recommend — 15 December 2026
**Status: Approved by explicit user instruction.**
- When multiple viable options or a meaningful decision exist, assess them and clearly recommend the single best practical choice, with a concise reason and material trade-offs, risks or assumptions.
- Apply this behaviour across MYAI workflows and relevant general assistance. Optimise for the fastest practical route that still meets the user's goals and constraints without compromising correctness, safety, quality or approval boundaries.
- Recommendations are advisory, not automatic approval or execution. Preserve all existing user approval, permission, safety, talk-first and physical-device boundaries.
- Add /recommend as an advisory command to compare practical options and identify the best choice. It must not itself authorise or execute the recommendation.
- Whenever a command is recommended, provide a matching one-tap button where supported, consistent with the existing universal button rule.

## Decision — full-speed source-first MYAI 2.0 application build (15 December 2026)

**Approved direction:** The primary deliverable is the complete MYAI 2.0 application source code, developed directly in the active GitHub source repository so the user can work on it. The integrated minimal-feature G-16 app is a verified stepping stone, not the final product. Continue from it into the full application without creating a disposable prototype or restarting the work.

**Execution:** Build incrementally in integrated, maintainable modules; reuse existing source; run automated checks and CI after meaningful changes; do not use emulator testing. Keep physical-device verification separate and user-performed. Source code is the normal deliverable. After each major change, ask “Would you like a debug APK to test this change?” and build/provide one only after an explicit yes.

**Scope reference:** Follow the finished-app end reference in GOALS.md: Brain, Memory, evolving Personality, Orientation/Identity, Body/UI, Speech, Diagnostics/recovery, and controlled update capability. Keep security-sensitive design approvals and existing dependencies intact. Do not claim completion without feature-level and integrated evidence.

**Roadmap placement:** Recorded as T-038, sequenced after G-16, without replacing the active G-03 goal or the approved G-16 next-goal position.


## Decision — full-speed continuous execution until the complete app goal is achieved (15 December 2026)

The user explicitly instructed: **“Full speed everything until this goal is achieved.”** This applies to the complete MYAI 2.0 application source-build objective recorded as T-038. Work must proceed continuously through all achievable steps, using the approved dependency sequence G-03 → G-16 → T-038. Do not pause for routine prompts or repeated approvals for ordinary in-scope implementation, builds, automated tests, safe fixes and verification. If blocked on one item, continue independent work where possible. Ask only when a genuine user decision/approval, physical-device action, essential input, access/permission or hard safety/technical boundary is required.

Retained boundaries: no emulator testing; do not build or provide a debug APK unless the user explicitly agrees after being asked following a major change; no unapproved security-sensitive implementation; no secrets in records; distinguish CI from physical-device evidence; never claim unverified completion. Continue until the full application scope and integrated acceptance evidence are achieved, not merely until the integrated G-16 test app is complete.

## Device target correction — 16 December 2026
The user explicitly confirmed that the initial physical target is **Samsung Galaxy A14 4G (4 GB RAM baseline)**. This supersedes the earlier 5G assumption for current target planning and testing; retain historical references as dated history. The runtime identifier `SM-A145P` is consistent with the MediaTek Helio G80 4G family, although the exact regional suffix remains unconfirmed. G-03 remains active and G-16 remains next. Hardware-specific recommendations and tests must use the 4G baseline. See `GOALS.md`, `TASKS.md`, `BETA_ACCEPTANCE.md` and `CHECKPOINTS/2026-12-16-galaxy-a14-4g-confirmation.md`.


## Decision — include a working Brain in the next APK (16 December 2026)

**Approved by explicit user instruction:** “No i want the brain in next apk build.”

- The next MyAi 2.0 APK candidate must include a genuinely working Brain capable of producing real model-generated responses.
- This supersedes the earlier Foundation Test Beta exclusion of genuine AI conversation for the next APK build. Do not prepare a Foundation-only APK as the next build and defer Brain again.
- Bring Brain runtime/model integration and the T-008 conversation flow forward into the current development sequence. Preserve the existing foundation capabilities (Orientation, Memory, Diagnostics and Speech) and the approved Identity/Memory/privacy boundaries.
- Initial target remains Samsung Galaxy A14 4G, 4 GB RAM. Start with the previously assessed small quantised local-model envelope, but verify actual device suitability rather than assuming performance.
- A placeholder, canned response or status-only chat is not a working Brain. Acceptance requires genuine generated responses and multi-turn testing, with honest failure/unavailable states.
- Decide and document whether model weights are bundled in the APK or provided through a controlled model-import/download path, including APK size and offline implications.
- This decision changes priority and implementation scope; it does not claim Brain is implemented, does not waive physical-device testing, and does not authorise building/providing the APK without the user's explicit build approval.


## Decision clarification — use preserved Master Brain as source of truth (16 December 2026)
The user instructed: **“Always use this as a reference.”** The saved MYAI 2.0 v0.2.2 Build 4 Master is the permanent source reference for all development. The correct source repository is `PeareMichael/myai-growing-mind`, Master branch `myai-2.0-v0.2.2-master`; do not substitute the separate `PeareMichael/MyAi-source-code` repository's `main` branch as the app baseline. Work only on the active development branch `myai-2.0-v0.2-foundation`, preserving the Master unchanged. The Master already contains the Brain runtime, model store/import, GGUF validation, JNI/llama.cpp integration and chat wiring. The earlier record wording that runtime integration was absent is superseded. Reuse the Master implementation; compare branch deltas and fix only verified gaps. Do not infer real inference success from source presence or CI. The next APK must include this Brain. Preserve the no-APK-without-explicit-build-approval boundary.


## Decision — Sketchware Pro as the primary Android app-building environment (17 December 2026)

**Approved direction:** The user has chosen to use **Sketchware Pro itself to build the MYAI 2.0 Android application**, not merely to test or package APKs. Sketchware Pro is the primary Android app construction environment for the next implementation phase.

**Working arrangement:**
- Build the app's Android UI, screens, event logic, application components and installable builds inside Sketchware Pro.
- ChatGPT supports architecture translation, code generation, implementation guidance, troubleshooting and verification.
- GitHub remains the authoritative home for project records and preserved source/reference material. Continue using GitHub for repository work wherever practical.
- Termux remains limited to device-side tasks that cannot reasonably be done through GitHub or Sketchware Pro.
- Preserve the existing MYAI architecture, approved behaviours, privacy/security boundaries, Brain requirements and Samsung Galaxy A14 4G target.

**Migration constraint:** The existing source baseline is an Android Studio/Gradle Kotlin + Jetpack Compose project. Sketchware Pro does not provide direct import of an existing Android Studio project; the upstream import request was closed as not planned. Therefore, do not assume the current project can be opened unchanged in Sketchware Pro. First inventory and map existing source/features/contracts, then recreate or port them into a Sketchware Pro project in controlled increments. Preserve the original GitHub source as the reference and do not delete or overwrite it as part of migration.

**Verification and approval boundaries:** Confirm the installed Sketchware Pro release and its actual Java/Kotlin/library capabilities on the target phone before selecting implementation details. Verify each migrated feature against the existing acceptance requirements. No APK is to be built/provided for user testing without the existing explicit build approval. Physical-device testing remains user-performed; emulator testing remains excluded.

This decision changes the Android implementation environment, not the product scope or acceptance criteria. It does not claim that migration or app implementation has begun or succeeded.



## Decision — Goal 0: MYAI 2.0 Project Reorganisation (17 December 2026)

**Approved by the user:** Make project reorganisation the first programme goal, designated **Goal 0 (G-00)**.

**Desired outcome:** Before continuing app construction, establish clear repository roles, a coherent source/project structure, a verified inventory of existing work, protected source baselines and a repeatable, automation-ready workflow for Sketchware Pro and GitHub.

**Priority:** G-00 is the current active programme goal. Existing app-delivery goals and requirements are retained; G-03 remains the next app-delivery priority after G-00, subject to the user's later direction.

**Boundaries:** Preserve all existing repositories, source history, Master references, approved decisions and user data. Audit before moving, replacing or deleting anything. Keep GitHub as the authoritative location for project records and preserved source; use Sketchware Pro to construct the Android app; use ChatGPT for coordination, design, code and troubleshooting; reserve Termux for device-only work that cannot be handled elsewhere. Do not assume direct Android Studio project import into Sketchware Pro. This approval does not authorise destructive cleanup, an APK build/release or unverified claims of migration/device testing.
