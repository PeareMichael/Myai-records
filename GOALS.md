# MYAI 2.0 — GOAL LINE

Last reviewed: 17 December 2026 — Goal 0 approved as the new active priority

## Purpose, ownership and structure

The Goal Line is the user's high-level programme direction: the bigger ideas and outcomes the user wants MyAi to achieve. The user owns this line and may add, change, reorder, pause or remove goals.

The Goal Line has three levels:
1. **Overall vision:** build MyAi into a complete, independent, evolving AI system, with the Android app as its first home.
2. **Major milestones:** the significant stages that demonstrate progress towards that vision.
3. **Goals:** the outcomes that must be achieved within each milestone.

The Task Line in [TASKS.md](TASKS.md) is the assistant-maintained execution roadmap. It explains how to reach each current goal through practical tasks, dependencies, priorities, milestones and evidence. The Task Line must always be derived from the latest Goal Line.

**Change rule:** whenever a goal is added, changed, reordered, paused or removed, reassess the affected Task Line. Add newly required tasks, revise or reprioritise affected tasks, and mark obsolete tasks as superseded rather than silently deleting history. Do not continue executing tasks that no longer serve the current goals. Ask the user only where a genuine decision or approval is required.

A goal is not a task. Keep broad desired outcomes here; keep actionable steps and acceptance evidence in [TASKS.md](TASKS.md). Progress must be evidence-based. A proposed goal is not approved until the user explicitly approves it.

## Overall vision

**Build MyAi into a complete, independent, evolving AI system, with the Android app as its first home.**

The Android app is the first delivery platform, not the limit of the overall ambition. MyAi's core capabilities and boundaries should remain capable of evolving beyond a single app or device.

## Major milestone roadmap

| M0 — Project reorganisation | Establish a clear, traceable and recoverable MYAI 2.0 project structure before continuing app construction. | G-00 | **Completed 17 December 2026 with user-approved GitHub Free-plan exception.** Archive refs are procedural recovery copies, not technical branch protection; residual risk ISS-001 remains open. |

| Milestone | Major outcome | Goals | Status / completion evidence |
|---|---|---|---|
| M1 — Records and development foundation | Establish reliable project records, decisions, source foundations and a repeatable development workspace. | G-01; G-02 supporting | Records Foundation completed. Source Code Map remains deferred/supporting work and is not a prerequisite to current beta work. |
| M2 — Working, testable Android app | Deliver a coherent, installable and genuinely testable MyAi 2.0 beta on the Samsung Galaxy A14 4G (4 GB RAM baseline), followed by an integrated minimal-feature test app. | G-03; G-16 | Pending behind G-00 project reorganisation. G-03 remains the next app-delivery priority; Foundation Test Beta scope and the later Brain requirement remain preserved. Requires build evidence, working feature checks and physical-device test evidence; CI alone is insufficient. |
| M3 — Core intelligence and conversation | Give MyAi a practical Brain capable of genuine assistant conversation, initially offline where feasible. | G-04; G-10 | Pending. Requires a selected feasible runtime/model, end-to-end input/response flow and verified operation on the target baseline. |
| M4 — Memory and learning | Develop controlled learning from relevant experiences and feedback, with traceable and safe use of Memory. | G-11 | Future. Requires defined learning boundaries, user controls, evaluation and protection against unsupported facts or unwanted changes. |
| M5 — Human-like evolving Personality | Develop the approved evolving Personality direction, including bounded drives, emotional memory and consistency. | G-05 | Future. Design direction approved; implementation and evaluation remain future work. |
| M6 — Integrated MyAi system | Integrate Brain, Memory, Identity, Personality, Learning and supporting modules into one coherent operating system. | G-12 | Future. Requires verified module cooperation, lifecycle, permissions, continuity and end-to-end behaviour. |
| M7 — Security, privacy and resilience | Protect private data and provide dependable backup, recovery and controlled updates. | G-06; G-07 | Future. Requires separately reviewed designs and explicit approval before implementation. |
| M8 — Secure connected operation | Enable secure, user-controlled direct report/update communication through a cloud or internet service. | G-08 | Future. Current workflow remains ChatGPT-mediated and user-controlled. |
| M9 — MyAi development ecosystem | Explore a purpose-built development environment that can support MyAi without making the app dependent on ChatGPT. | G-09 | Parked idea; not active. |
| M10 — ChatGPT capability, understanding and training | Establish a transparent, reliable and continually improved ChatGPT working partnership for MyAi. | G-13 | In progress — specialist workstreams operationalised and command directory structurally verified; capability guide, review and performance-improvement tasks remain pending. Improves the project workflow, not the underlying GPT model. |

## Current goal register

| Goal ID | Goal / desired outcome | Milestone | Status | Notes |
|---|---|---|---|---|
| G-00 | Reorganise the MYAI 2.0 project and establish a traceable, verified foundation for continuing development in Sketchware Pro. | M0 | **Completed 17 December 2026 with accepted limitation** | Repository/source audit, records reconciliation, requirements-to-source/test traceability, Sketchware compatibility assessment, prioritised issue register and authoritative checkpoint are complete and read-back verified. User explicitly chose to retain GitHub Free and accept the lack of technical branch protection; ISS-001 remains open as a disclosed residual risk. User confirmed the historical Alpha V0.00 APK is saved in phone Downloads (ISS-003 user-save action satisfied; transferred-copy checksum unverified). No APK/device/runtime verification is implied. |
| G-01 | Complete the MyAi 2.0 Records Foundation. | M1 | Completed | Permanent records and recovery foundation established. |
| G-03 | Get the MyAi 2.0 app testable: build a working, installable and testable foundation beta on the Samsung Galaxy A14 4G (4 GB RAM baseline). | M2 | Next app-delivery priority after G-00 | Retain the foundation functional checks and complete them after project reorganisation; do not confuse them with the later all-features minimal prototype G-16. The user subsequently required the next APK to include a genuinely working Brain, so the original foundation-only exclusion of Brain is superseded for the next APK candidate; see BETA_ACCEPTANCE.md. |
| G-04 | Resume and advance MyAi 2.0 development beyond the testable foundation. | M3–M6 | Pending | Broad continuation goal covering the next major capability-development stages. Detailed outcomes are represented by G-10, G-11, G-05 and G-12. |
| G-16 | Build an integrated MyAi 2.0 test app with basic, minimal working versions of every major feature so the whole system can be exercised together. | M2 extension / next after G-03 | Next — after G-03 | Approved as the next programme goal to complete after the current foundation beta. Each feature must have a small, demonstrable baseline implementation; this is a prototype/testing stage, not the finished versions. |
| G-10 | Develop MyAi's Core Intelligence: a genuine working Brain and end-to-end assistant conversation capability. | M3 | Pending | Offline-first is preferred; feasibility on the 4 GB device must be evaluated rather than assumed. |
| G-11 | Develop MyAi's Learning System: controlled learning from experiences and feedback while preserving provenance, user control and protected Identity. | M4 | Future | New goal approved as part of the programme roadmap; detailed design and implementation remain future work. |
| G-05 | Develop the approved human-like evolving Personality system. | M5 | Future | Design direction approved; includes bounded internal drives, emotional memory and personality consistency, with safeguards. |
| G-12 | Complete MyAi's Integrated Operating System: bring Brain, Memory, Identity, Personality, Learning and supporting modules together as one coherent system. | M6 | Future | New goal approved as part of the programme roadmap; integration scope and acceptance evidence to be defined when approached. |
| G-06 | Establish MyAi data protection, encryption, backup and recovery. | M7 | Future | Requires a separately reviewed and approved design. No encryption or migration work is currently authorised. |
| G-07 | Establish a secure controlled patch/update system. | M7 | Future | Future goal; existing document is a plan, not an implemented capability. |
| G-08 | Enable secure direct report/update communication through a cloud or internet service. | M8 | Future | Future goal; current workflow remains ChatGPT-mediated and user-controlled. |
| G-02 | Develop the MyAi 2.0 Source Code Map. | M1 supporting activity | Deferred | Supporting reference work, not a gate before beta implementation. Revisit when the working beta exists or a concrete blocker requires it. |
| G-09 | Explore a purpose-built MyAi Development Environment. | M9 | Parked idea | Retain as a future idea only; not an active development task. |
| G-14 | Deliver a testable MyAi 2.0 app using the appearance taken from the old MYAI version, applied over the existing Beta 2.0 app without functional regression. | M2 supporting/additional outcome | Approved; not yet selected as active priority | Additional goal. Preserve every existing goal and current G-03 priority unless the user changes priority separately. |
| G-17 | Establish MyAi's System Management Foundation: a coherent in-app management layer for configuration, module status, diagnostics, lifecycle, permissions and controlled operations. | M6 supporting foundation | Approved; pending | Build on existing Diagnostics and app infrastructure; define boundaries and acceptance checks before implementation. |
| G-18 | Build a controlled Update File System so MyAi can export, receive, validate, preview and apply approved update packages safely, with versioning, integrity checks, clear results and recovery boundaries. | M7 | Approved; pending | Keep the current ChatGPT-mediated user-controlled workflow; direct cloud communication remains a separate future goal (G-08). Do not treat a report or update package as trusted merely because it is present. |
| G-19 | Deliver and verify genuine message understanding and relevant responses through MyAi on the Samsung Galaxy A14 4G, including multi-turn conversation context. | M3 | Approved; pending | Extends G-10 Brain and conversation work. Must be exercised on the physical target phone; distinguish a constrained prototype from a capable AI Brain and document offline/connectivity requirements honestly. |
| G-13 | Learn, teach and train the ChatGPT-based MyAi development partner: understand its capabilities, tools, limitations, approval boundaries and verification; review and improve how it carries out user requests. | M10 | In progress — T-035 command-directory work is structurally verified; T-020 to T-024 guide/review/performance tasks remain pending | Training improves project-specific instructions, workflows and evaluations; it does not retrain OpenAI's underlying model. |

## G-00 — MYAI 2.0 Project Reorganisation (approved 17 December 2026)

**Desired outcome:** Reorganise the MYAI 2.0 project before continuing application construction, so the project has a clear structure, reliable records, protected source baselines and a repeatable, highly automated development workflow.

The goal includes:
- Audit all existing MYAI 2.0 repositories, branches, records, source snapshots and current project artefacts.
- Confirm and document the responsibility of each repository and the relationship between the authoritative records, active app source, preserved legacy/Master source and verified beta releases.
- Design and implement a coherent source/project folder structure suitable for the selected Sketchware Pro app-building workflow without assuming unsupported import or build capabilities.
- Inventory existing app features, modules, screens, data formats, dependencies, Brain/native components, tests and unfinished work; distinguish reusable, portable, rebuild-required, deferred and unverified items.
- Preserve known-good source, Master references, history, user data and approved decisions. No destructive cleanup or replacement during the audit.
- Define the working boundary between ChatGPT, GitHub, Sketchware Pro and Termux, favouring GitHub for repository work and reserving Termux for device-only tasks.
- Establish repeatable project backup/export, versioning, change tracking, test evidence and recovery procedures.
- Identify practical automation opportunities and validate them in small steps before relying on them.

**Completion evidence:** the repository roles and structure are documented and reflected in GitHub; the source/feature inventory and Sketchware compatibility map are complete enough to guide implementation; protected baselines are identified; the development/backup/verification workflow is documented and repeatable; records are reconciled and read back. Goal 0 does not itself claim that the app has been migrated, built or device-tested.

**Priority effect:** G-00 is now the active programme goal. G-03 remains retained and is the next app-delivery priority after G-00, subject to reassessment against the user's latest instructions. Existing goal IDs, product scope, Brain requirements, device target and approval boundaries remain intact.

## Merged five-goal development sequence — approved 15 December 2026

The user's instruction to add all five development areas is consolidated into this single non-duplicative sequence. Existing goal IDs and work are reused rather than creating duplicate goals:

1. **Source Code Map (G-02; task T-011):** map the live source, modules, dependencies, interfaces, reusable code and gaps. This remains deferred/supporting work and is not a gate before the current beta.
2. **Integrated minimal-feature test app (G-16; tasks T-029–T-031):** bring exercisable minimum versions of the major features together in one installable app. G-16 remains the next programme goal after G-03.
3. **System Management Foundation (G-17):** establish the in-app management foundation for module/configuration status, diagnostics, lifecycle and controlled operations.
4. **Update File System (G-18):** build the controlled package/report update workflow on that foundation, with validation, integrity, preview, approval and safe application/recovery.
5. **Phone-based understanding and response (G-19; related to G-10):** deliver genuine user-message understanding, relevant replies and multi-turn context, then verify on the physical Samsung Galaxy A14 4G.

**Sequence and boundaries:** G-00 is the current active programme goal; G-03 remains the next app-delivery priority after G-00. G-16 remains next after G-03. G-02 is supporting/deferred and may be advanced when it materially helps or when the user selects it; it must not displace the active G-00 reorganisation priority. After G-00, G-03 remains the next app-delivery priority. G-17 depends on the integrated app foundation where practical; G-18 depends on the relevant management and security foundations; G-19 builds on the Brain/conversation work in G-10 and must include physical-device evidence. Existing G-05, G-06, G-07, G-08 and other approved goals remain intact. This consolidation adds goals; it does not mark them complete, authorise a priority change, or bypass existing approval boundaries.

## Goal Line operating rules

- `/goal` displays this register and the major milestone roadmap, including status and evidence-based progress. It does not turn the goal list into a task list.
- When `/goal` is invoked, present the goal register as an interactive Goal Selection Centre using selectable buttons in the style of `/c`. Show each goal's ID, concise title and evidence-based status. **Include a recommended next command and a brief reason inside every goal's selection box**, so the user can see the practical next step associated with each goal before choosing it. Determine each recommendation individually from the latest authoritative Task Line, goal status, dependencies, blockers and available evidence; do not use one generic recommendation for every goal or invent readiness. A recommendation is guidance only and must not execute work. Allow the user to select a goal as the priority going forward. A selection is an explicit priority change: reassess and update the Task Line, dependencies and priorities while preserving history; do not silently change the user's Goal Line or mark work complete. After the selection and reassessment, automatically recommend the most useful next command for the newly selected state. Recommendations never imply that a command is active or authorised to run.
- The user may add or change goals in ordinary conversation. Reflect an explicitly approved change here and then reassess the Task Line.
- Major milestones are part of the Goal Line. Update their status only when their stated outcome has supporting evidence.
- Preserve completed goals and historical order; mark changed or superseded goals clearly rather than erasing their history.
- Do not promote a future or parked idea to active without the user's direction.
- Do not use the separately archived old Goal Model.
- See [TASKS.md](TASKS.md) for the practical route to each goal.


## Full application source delivery direction — approved 15 December 2026

The user has approved a full-speed, source-first build of the complete MYAI 2.0 application so they can work directly with the source code. This direction is attached to the next achievable development sequence rather than creating a duplicate programme goal or falsely marking a prototype as the finished app.

- Keep the current G-03 foundation acceptance work and the approved G-16 next-goal sequence intact.
- G-16 is the integrated, minimum-feature checkpoint: it must provide an exercisable baseline and a stable integrated foundation, not be presented as the finished application.
- Build G-16 with the complete application architecture and future integration in mind, reusing existing source and avoiding throwaway prototype structure.
- Once G-16 is verified, continue directly into the full application build using the approved end reference below: Brain, Memory, evolving Personality, Orientation/Identity, usable Body/UI, Speech, Diagnostics/recovery, and controlled update capability.
- Implement in small integrated, buildable increments with automated verification. Physical-device checks remain user-performed; emulator testing remains skipped.
- Do not claim the full application is complete until each capability and the integrated system meet evidence-based acceptance checks.
- The user wants source code as the primary deliverable. After each major change, ask: “Would you like a debug APK to test this change?” Do not build or provide a debug APK unless the user says yes.

This changes the delivery direction and quality target; it does not silently reorder G-03/G-16, waive dependencies, approve security-sensitive implementation details, or mark any feature complete.


### Goal-specific execution rule — full speed until achieved

**This rule applies specifically and exclusively to achieving the complete MYAI 2.0 application described in this section and its “Finished MyAi app — end reference”.**

The user has explicitly instructed: **“Full speed everything until this goal is achieved.”**

- Continue all achievable work toward this goal without unnecessary pauses, routine confirmation requests or avoidable planning.
- Take the fastest practical route through implementation, integration, automated testing, diagnosis, safe fixes and verification. Continue independent work when an individual task is blocked.
- Do not stop at G-16: G-16 is a checkpoint on the route. Continue into the complete application end reference until the whole goal is achieved.
- Ask the user only when a genuine decision or approval is required, essential information/access is missing, a physical-device test is needed, or a hard technical or safety boundary is reached.
- Preserve all goal dependencies and existing safeguards. No emulator testing. After each major change ask, “Would you like a debug APK to test this change?” Build or provide one only if the user explicitly agrees.
- Do not bypass security-sensitive approvals, claim background execution, or mark work complete without evidence.
- Measure completion against the complete end reference and integrated acceptance evidence, not merely a successful build, prototype or intermediate milestone.

This is a standing execution rule for this goal; it does not automatically apply to unrelated MYAI goals or projects.

## Finished MyAi app — end reference

The finished Android app is the product end reference for the current MyAi 2.0 programme. It should bring the following capabilities together as one coherent experience on the initial target device, Samsung Galaxy A14 4G (4 GB RAM baseline):

- **Brain:** genuine AI conversation and useful responses.
- **Memory:** remember, retrieve and manage information and experiences with clear provenance and user control.
- **Personality:** a recognisable character that can develop over time within approved boundaries.
- **Orientation:** understand and follow its identity, purpose and operating boundaries.
- **Body and interaction:** a usable app interface and interaction through supported input methods.
- **Speech:** voice input and spoken output as supported, integrated interaction capabilities.
- **Diagnostics and recovery:** report operational state accurately and support safe handling of failures.

This is the end reference, not a requirement to implement every capability in the current beta. Preserve the existing goals and their IDs; use the milestone roadmap to deliver the capabilities in manageable stages. Any new goal or change to the end reference remains subject to the user's approval.


## G-16 — Integrated minimal-feature test app (approved 15 December 2026)

**Desired outcome:** After the current G-03 foundation beta is completed, build an installable MyAi 2.0 test app containing a basic, minimal working version of every major feature so the features can be tested together as one system.

The minimum feature inventory must cover:
- **Brain:** a basic demonstrable conversation/input-response path. It must be labelled honestly if it uses a temporary or constrained implementation rather than a capable offline AI model.
- **Memory:** basic save, retrieve and user-controlled clear/manage behaviour.
- **Personality:** a basic, consistent personality configuration that visibly influences responses or interaction.
- **Orientation / Identity:** basic identity, purpose and operating-boundary behaviour.
- **Body and interaction:** a coherent usable app interface and basic navigation/input.
- **Speech:** basic voice input and/or spoken output, with unsupported device conditions reported clearly.
- **Diagnostics and recovery:** basic status reporting, safe error handling and a combined diagnostic/test report.

**Explicit exclusion:** Mood is not part of G-16. It is deferred as a separate optional future subsystem and requires a fresh design review and explicit approval before implementation.

**Delivery rule:** use the smallest practical implementation for each feature, reuse existing code and preserve existing behaviour. The prototype must build, install and demonstrate the feature baselines together on the Samsung Galaxy A14 4G (4 GB RAM baseline), with automated and physical-device evidence clearly distinguished. A placeholder that cannot be exercised does not count as a working minimal feature. Define the exact per-feature acceptance checks before implementation.

**Sequence:** G-00 is the current active programme goal. G-03 is the next app-delivery priority after G-00, and G-16 remains next after G-03; it does not cancel or silently replace G-03 or any other goal. Full-quality implementations and later capability goals remain subsequent work. No source implementation is authorised merely by recording this goal.

## G-13 — ChatGPT capability, understanding and training (M10)

**Desired outcome:** Make ChatGPT a transparent, reliable and continually improving development partner for MyAi, and ensure the user understands what happens when they ask ChatGPT to do something.

The work includes:
- Explain meaningful work: intended action, actual functions/tools used, files or systems affected, what was analysed versus changed, and verification performed.
- Maintain an accurate capability and limitations guide for this ChatGPT workspace.
- Distinguish read-only work, drafting, external changes, builds, tests, device verification and releases.
- Explain approval boundaries and never imply an action was approved when it was not.
- Review errors, omissions, unnecessary work and continuity failures; improve project-specific instructions, commands, checklists and evaluations using explicit feedback and approved decisions.
- Teach the user what commands and workflows do, what they change, and what they cannot do.

**Boundaries:** This improves the MyAi-specific ChatGPT workflow. It cannot retrain OpenAI's underlying GPT model, change model weights, expose hidden chain-of-thought or private system instructions, guarantee perfect future behaviour, or run background work.

**Separate training components:** `CHATGPT_SETTINGS_MENU.md` defines `/chatgpt` as the settings/menu command for this G-13 component. `CHATGPT_USER_ACTION_BUTTON_SYSTEM.md` defines the action-button workflow and silent-resume/continuation rules. These are ChatGPT collaboration conventions, not part of the Android app or main command register.

**Acceptance evidence:** a capability/limitations guide, action-transparency checklist, repeatable performance review, documented improvements based on actual results, and representative verification of the User Action Button System (T-036).


## Independent supporting goal — Xperia L3 development control centre

**Goal ID: L3-G01 — Establish Xperia L3 as a reliable GitHub-only MyAi development control centre.**

**Desired outcome:** Enable the user to supervise and complete MyAi development work that can practically be carried out through authorised GitHub access from the Xperia L3, without routine file transfers. This is a small, independent supporting goal. It does not replace, reorder or slow the active MyAi programme goal G-03 / M2, and it must not create a competing programme priority or second main Task Line.

**Five equally weighted acceptance checks (20% each):**
1. **Repository access:** demonstrate reliable read/inspection of the authorised MyAi repositories.
2. **Approved GitHub changes:** demonstrate safe execution of explicitly approved changes within the correct repository and branch.
3. **Commit and read-back verification:** demonstrate durable commits and fetch/read-back verification of changed records or source.
4. **Build/test output access:** demonstrate access to required build/test outputs through GitHub (repository or release), without relying solely on expiring CI artifacts.
5. **Physical-device handoff handling:** consistently identify tasks that require physical access to the Xperia L3 or another device, clearly mark them as awaiting user action, and never claim remote physical-device testing.

**Progress calculation:** overall L3-G01 progress is the number of acceptance checks verified complete divided by five, multiplied by 100. Each check is binary for the headline percentage: completed only with recorded evidence; otherwise pending, blocked or unverified and contributes zero. Show partial evidence in notes, but do not award fractional credit. Initial baseline is **0/5 (0%)** until checks are demonstrated and verified. Reassess only when new evidence is available.

**Isolation and boundaries:** L3-G01 is a supporting operational goal, not a new active MyAi programme goal. It must not change G-03, the programme Goal Line, the single authoritative Task Line, task IDs or priorities. It must not delay source development or other G-03 work. Existing `/l3` rules remain in force. The user may invoke `/l3-progress` for reporting only; that command does not execute tasks or reprioritise work.


## Temporary goal — one-tap automated quick test (15 December 2026)

**G-15 — Temporarily make the current MyAi 2.0 app quicker to test by adding an in-app Quick Test button.** The user requested a temporary testable-app objective with a target of approximately 15 minutes. This is a rapid-delivery target, not a guaranteed completion time or a promise that the whole app can be fully validated in 15 minutes. Add a temporary, clearly labelled button in the Android app that runs a safe automated self-test suite and presents a concise pass/fail/skip report, so the app can check more routine conditions faster and more consistently than manual tapping. Reuse and extend the existing diagnostics capability where practical. Keep checks non-destructive and avoid exposing private conversation content. The in-app suite can test runtime-visible behaviour; it cannot execute Gradle/JUnit build-time tests from inside the installed app. Continue using GitHub Actions for unit tests and APK builds. G-15 is temporary and supports G-03; it does not replace G-03, G-14 or any other goal. Archive its outcome when the quick-test button is verified; do not silently delete the goal history.

## Additional goal — testable app with approved skin (15 December 2026)
**G-14 — Deliver a testable MyAi 2.0 app using the appearance taken from the old MYAI version.** This is an additional goal; it does not replace, rewrite, reorder or cancel any existing goal. Transfer/recreate the old version's existing appearance as a visual layer over Beta 2.0; this is not a new design or an app rebuild. Preserve existing Beta 2.0 code, modules, functionality, chat input and full-screen improvements. The skin work was completed as a rapid design exercise in approximately 10 minutes; that timing describes the prior design work, not a requirement to redesign it. Use the old version as the visual reference rather than substituting a newly invented palette or layout. The target test device remains Samsung Galaxy A14 4G (4 GB RAM baseline). G-00 is the current active programme goal; G-03 remains the next app-delivery priority after G-00 unless the user changes the sequence.


## MYAI Development Roadmap — collective reference name (15 December 2026)

**MYAI Development Roadmap** is the collective name for this complete programme structure:
- **Overall Vision** — the long-term outcome MyAi is intended to become.
- **Major Milestones** — the significant stages towards the vision.
- **Goals** — the outcomes to achieve within each milestone.
- **Tasks** — the practical, ordered work used to deliver the goals (maintained in TASKS.md).
- **Future Development Ideas** — worthwhile possibilities retained for later assessment; these are not automatically approved goals or active tasks.

Use **Roadmap** as the short reference. When the user says “add to roadmap”, assess the item and place it at the appropriate level (vision, milestone, goal, task or future idea). Preserve the current priority, dependencies, evidence standards and approval boundaries. Do not promote an idea or begin implementation without the required explicit approval. Reassess and update linked tasks when a goal or milestone changes.


### Dedicated suggestions register

ROADMAP_SUGGESTIONS.md is the separate register for suggestions that need consideration or future attention. It is not an approved goal list and does not change goal priority. The request “roadmap suggestions” means retrieve it, cross-check linked work, and group items by decision needed, future attention, ready for approval, and completed/closed.

### Interactive Roadmap Centre

The `/r` command opens a selectable Roadmap Centre with sections for Overall Vision, Major Milestones, Goals, Tasks, Roadmap Suggestions and Notifications. It is a navigation/review surface and does not change goal priority, task order, approval status or execution state. The Notifications section uses the persistent `NOTIFICATIONS.md` message board, with unique message IDs, authors, dates, optional links to Roadmap sections, unread/read/archived states, and explicit save/read-back verification. See `COMMANDS.md` and `DECISIONS.md` for the approved behaviour.


## G-20 — Recurring MYAI Project Maintenance

**Desired outcome:** Keep the MYAI codebase and Android build clean, secure, understandable and reproducible throughout development.

**Recurring operating rule:** This is a standing supporting goal, not a one-time milestone. Assess whether maintenance is warranted when source changes accumulate, a build or test fails, dependencies/tooling need review, a candidate build/release is being prepared, warnings or technical debt become material, or project records drift from implementation. Carry out proportionate checks when useful; do not wait for the user to remember to request routine maintenance. Close each maintenance cycle when its scoped checks, approved fixes and report are complete, then reopen it when a new trigger arises.

**Priority boundary:** G-20 supports all development goals and must not displace G-03 or G-16, interrupt focused work unnecessarily, or create a competing main development track. The assistant decides when a check is justified and explains why. This is not autonomous background monitoring; assessments occur during active work and relevant checkpoints.

**Scope:** source health, safe removal proposals for genuinely unwanted code, Gradle/Android build health, dependencies and security advisories, tests and build reproducibility, repository housekeeping, record/source consistency and concise evidence-based reporting. Follow the detailed scope in FUTURE_DEVELOPMENT_IDEAS.md.

**Safety:** scans and reports may be performed without destructive approval. Any code/file deletion, behaviour-changing cleanup, dependency/tool upgrade or material architecture change requires a reviewable proposal and the appropriate explicit approval. Preserve legacy repositories, Git history, records and user data. Continue to skip emulator startup/instrumentation tests unless the user changes that instruction; keep physical-device checks separate.



## G-21 — Prepare a GitHub-to-Termux build workflow

**Desired outcome:** Establish a reliable, repeatable route that lets the user run one short command in Termux to review build readiness and, after confirmation, produce and verify the completed release APK.

**Operating model:** GitHub remains the primary development and source-management environment. Prefer a direct, local Termux ARM64 build where technically feasible, so the workflow does not depend on GitHub-hosted runner allowance or billing. GitHub Actions may be used only when genuinely available at no cost; a self-hosted runner is a fallback, not an assumption. Termux performs the necessary device-local native compilation, Android packaging, release build and output verification.



**Pre-build project-position review (user-approved 17 December 2026):** Before the readiness checklist on every `/build` invocation, inspect the current project position and establish a verified, safe starting point. Report the authoritative repository and active branch, current commit/source snapshot, relevant master/reference baseline, retained changes, build scripts/configuration, existing native/llama.cpp implementation, previous build/test evidence, uncommitted or unverified work where accessible, and source/record drift. Separate verified facts from assumptions, identify risks and recommend the safest baseline to continue from. Never reset, revert, overwrite or discard existing work without explicit user approval. This position review precedes the PASS/FAIL/WARN/SKIP readiness review; neither review packages an APK, and explicit user confirmation after the review remains mandatory.

**Build-command interaction rule (user-approved 17 December 2026):** Whenever the user invokes the build command, first run a concise readiness review and report PASS/FAIL/WARN/SKIP for the source/branch state, native library and llama.cpp inputs, dependencies/toolchain compatibility, Gradle/AGP/JDK, Android SDK/build-tools, signing configuration, required tests and release safeguards. Recommend exactly what remains to be completed, fixed or verified before a dependable build. Do not package an APK during this review. After presenting the review, ask for explicit confirmation; only then may the command proceed to build the release APK. Aim for one Termux command that performs preparation, native compilation, release packaging and APK integrity/output verification, and reports the exact output path or blocker. If a single command is technically impossible, explain the specific limitation and minimise the required steps.

**Constraints:** The user confirms the current hosted Actions failures are caused by billing/usage restrictions. Do not retry blocked hosted runners, enable paid usage, or make the repository public to bypass billing. Preserve already committed source changes while adapting the workflow. Verify actual Termux ARM64 compiler, Android packaging-tool and Gradle compatibility before claiming feasibility. Invoking the review/build command alone is not approval to package an APK; the user's explicit confirmation after seeing the readiness review is required. Never claim a working build path until the local toolchain and repeatable command have been tested. Preserve signing, privacy, no-debug-APK, no-emulator and physical-device safeguards. This goal supports G-03 and must not replace its app-delivery priority or the approved Sketchware Pro direction.

## Next APK Brain requirement — approved 16 December 2026

The user explicitly changed the next-build priority: **the next MyAi 2.0 APK must include a genuinely working Brain**. The earlier Foundation Test Beta exclusion of genuine AI conversation is superseded for the next APK candidate. Bring the G-10/G-19 Brain and conversation implementation forward into the current build sequence rather than postponing it until after a separate Foundation-only APK. Retain the foundation requirements for Orientation, Memory, Diagnostics and Speech; integrate the Brain through the approved conversation-flow boundaries and ensure the app produces actual model-generated responses. A placeholder, canned reply or status-only chat does not satisfy this requirement. The initial hardware feasibility target remains Samsung Galaxy A14 4G with 4 GB RAM, with a deliberately small local model as the starting point. Runtime/model selection, APK size/model delivery, physical-device performance and stability must be verified. This is a priority change for the next APK, not evidence that Brain integration is already complete and not permission to build/provide the APK before the user explicitly approves that build.


## Master Brain source reconciliation — 16 December 2026
The previous next-APK note described Brain runtime integration as absent. That statement was based on the wrong source repository and is superseded. The preserved Master source already contains a substantial local Brain implementation: Brain contract/coordinator, private GGUF model import/store and validation, Kotlin llama.cpp adapter, C++ JNI inference interface, ARM64 build configuration, chat UI connection, streaming and cancellation. The next APK must reuse and verify this existing implementation rather than build a replacement. The current work is Master-to-development-branch reconciliation and evidence-based closure of any genuine gaps. Source compilation/CI does not prove successful model loading or genuine inference on the physical Galaxy A14 4G. See T-039 and the 16 December Master Brain checkpoint.

### G-00 completion standard — reliable development foundation
G-00 is not complete until all of the following are evidenced and recorded:
- **Protected baseline:** exact repositories, branches and commits for the active source, known-good references and historical Master are identified; recoverable backup/versioning and rollback procedures are documented and checked. No original baseline is overwritten or discarded.
- **Requirements-to-code traceability:** every approved major feature/requirement is mapped to relevant source locations, modules/contracts, tests and evidence, with implemented/partial/missing/unverified status.
- **Outstanding-work register:** bugs, incomplete integrations, risks and unresolved decisions are recorded with priority, dependency and acceptance evidence in [G00_ISSUES_REGISTER.md](G00_ISSUES_REGISTER.md).
- **Testing truthfulness:** source inspection, automated tests, CI builds, APK installation and physical-device behaviour are distinguished. Compilation is never treated as proof of runtime functionality; no-emulator and user-performed physical-device rules remain in force.
- **Verified starting checkpoint:** one authoritative report captures project state, exact source/build baseline, approved decisions, reusable components, gaps/risks, Sketchware Pro compatibility, outstanding tasks and the next ordered development steps.
- **Repeatable workflow:** backup/export, change tracking, versioning, test evidence, recovery and record read-back are practical and repeatable.

These are acceptance requirements for the organisation/foundation goal, not permission to build an APK, make destructive changes, alter approved product scope or implement deferred ideas.

| G-21 | Prepare a reliable GitHub-to-Termux Android build workflow with a readiness-first, one-command Termux release build. | M2 supporting | In progress — direct Termux-native route identified; script rewrite not yet committed; device verification remains | Supports G-03 and the approved Sketchware Pro direction; does not replace either. `/build` must inspect current project position first, then provide a concise readiness review and recommendations. No APK packaging during review; explicit user confirmation is required afterward. Target one Termux command to compile the pinned llama.cpp JNI library locally, build a signed release APK and verify the APK. User-confirmed GitHub Actions billing restriction means no paid/blocked hosted runners and no public-repository workaround. Verified baseline: foundation branch HEAD `a86681ee20d396c48145bbe14e346bf50db711fb`; Master baseline `8e1cd51f6c849fe95c8ebb3daed7ce9373eef878`; branches diverged 117 ahead/3 behind; pinned llama.cpp commit `08c00f2becc85024ef5cb4d705e402bf9a65b0a0`; existing CMake project already defines `myai_llama` with CPU-only settings. Candidate direct route: Termux Clang `--target=aarch64-linux-android24` + CMake/Ninja + `ndk-sysroot`; package `libc++_shared.so` when required. Termux `aapt` supplies `zipalign`, `aapt2` is available as a Termux package, and SDK `apksigner.jar` can be run through Java. Toolchain evidence exists, but the exact MYAI JNI CMake build is not yet tested on the user's device. Replace current hosted Actions artifact dependency, require signed output and verify APK contents/ABI/alignment/signature. Existing script is not runnable as-is because it requires a hosted Actions artifact and permits unsigned output. Never reset/revert existing work; preserve privacy, no-debug-APK, no-emulator and user-performed physical-device safeguards. No local build or APK is verified.
