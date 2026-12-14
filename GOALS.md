# MYAI 2.0 — GOAL LINE

Last reviewed: 14 December 2026

## Purpose and ownership

The Goal Line is the user's high-level programme direction: the bigger ideas and outcomes the user wants MyAi to achieve. The user owns this line and may add, change, reorder, pause or remove goals.

The Task Line is the assistant-maintained execution roadmap. It explains how to reach each current goal through practical tasks, dependencies, milestones, priorities and evidence. The Task Line must always be derived from the latest Goal Line.

**Change rule:** whenever a goal is added, changed, reordered, paused or removed, reassess the entire affected Task Line. Add newly required tasks, revise or reprioritise affected tasks, and mark obsolete tasks as superseded rather than silently deleting history. Do not continue executing tasks that no longer serve the current goals. Ask the user only where a genuine decision or approval is required.

A goal is not a task. Keep broad desired outcomes here; keep actionable steps and acceptance evidence in [TASKS.md](TASKS.md). Progress must be evidence-based. A proposed goal is not approved until the user explicitly approves it.

## Current goal line

| Goal ID | Bigger goal / outcome | Status | Notes |
|---|---|---|---|
| G-01 | Complete the MyAi 2.0 Records Foundation. | Completed | Permanent records and recovery foundation established. |
| G-02 | Develop the MyAi 2.0 Source Code Map. | Deferred | Retained from the earlier goal sequence; not a prerequisite to the current test-beta work. Revisit when the working beta exists or a concrete blocker requires it. |
| G-03 | Get the MyAi 2.0 app testable: build a working, installable and testable beta on the Samsung Galaxy A14 5G (4 GB RAM baseline). | Active | This is the current practical programme goal. The exact acceptance boundary between a Foundation test beta and fully functioning MyAi Beta 1 remains awaiting the user's decision. |
| G-04 | Resume MyAi 2.0 development beyond the testable foundation. | Pending | Retained as the next broad development goal after the app is testable; detailed scope will be shaped when reached. |
| G-05 | Develop the approved human-like evolving Personality system. | Future | Design direction approved; implementation remains future work. Includes bounded internal drives, emotional memory and personality consistency, with safeguards. |
| G-06 | Establish MyAi data protection, encryption, backup and recovery. | Future | Requires a separately reviewed and approved design. No encryption or migration work is currently authorised. |
| G-07 | Establish a secure controlled patch/update system. | Future | Future goal; existing document is a plan, not an implemented capability. |
| G-08 | Enable secure direct report/update communication through a cloud or internet service. | Future | Future goal; current workflow remains ChatGPT-mediated and user-controlled. |
| G-09 | Explore a purpose-built MyAi Development Environment. | Parked idea | Retain as a future idea only; not an active development task. |

## Goal Line operating rules

- `/goal` displays this register: the user's bigger goals, their order, status and evidence-based progress. It does not turn the goal list into a task list.
- The user may add or change goals in ordinary conversation. Reflect an explicitly approved change here and then rebuild/reconcile the Task Line.
- Preserve completed goals and historical order; mark changed or superseded goals clearly rather than erasing their history.
- Do not promote a future or parked idea to active without the user's direction.
- Do not use the separately archived old Goal Model.
- See [TASKS.md](TASKS.md) for the practical route to each goal.
