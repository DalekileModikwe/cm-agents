# Task Lifecycle

## Purpose

This document defines the standard lifecycle for tasks in this repository.

The goal is to ensure that every task moves from idea to completion in a controlled, traceable, and evidence-based way.

A task must not be treated as complete simply because code was written. Completion requires context, implementation, verification, documentation, and evidence.

## Core Principle

Every task must have enough context to be executed safely and enough evidence to be reviewed confidently.

## Scope

This lifecycle applies to:

- feature work
- bug fixes
- refactoring
- infrastructure work
- documentation work
- testing work
- operational improvements
- agent-assisted work
- human-only work

## Task Locations

Tasks should live under `tasks-editable/`.

Recommended structure:

- `tasks-editable/backlog/` for planned or future work
- `tasks-editable/active/` for work currently being executed
- `tasks-editable/done/` for completed work
- `tasks-editable/templates/` for reusable task templates

Each meaningful task should have its own task file.

## Task Lifecycle Overview

A task should move through the following stages:

1. capture
2. clarify
3. plan
4. implement
5. verify
6. document
7. review
8. complete
9. archive

Skipping stages creates risk and weakens repository trust.

## Stage 1: Capture

The task is first recorded.

At minimum, the task should include:

- task title
- background or context
- task description
- reason the task exists
- expected outcome
- known constraints
- initial owner or responsible contributor if known

If the task is vague, it should not proceed directly to implementation.

## Stage 2: Clarify

The contributor or agent must ensure the task has enough detail for safe execution.

Clarification should resolve:

- what exactly must be changed
- what must not be changed
- which components are affected
- which environments matter
- whether production behavior is affected
- what business rules apply
- what policies apply
- what evidence will prove completion

If the task depends on missing project context, the relevant `*-editable` documents should be updated before implementation proceeds.

## Stage 3: Plan

The contributor must define a practical approach.

The plan should identify:

- implementation approach
- likely files or folders to inspect
- likely files or folders to change
- tests or validation required
- docs that may need updates
- risk level
- assumptions
- out-of-scope items

For small tasks, this can be brief. For meaningful tasks, this should be explicit.

## Stage 4: Implement

Implementation must follow the relevant policies.

During implementation, contributors must:

- keep changes scoped
- follow naming and coding standards
- centralize configuration
- update comments when needed
- avoid unnecessary duplication
- preserve repository cleanliness
- avoid introducing hidden behavior
- record temporary compromises

Implementation should be guided by the task definition and plan.

## Stage 5: Verify

Verification must prove that the task works as intended and does not obviously break expected behavior.

Verification may include:

- unit tests
- integration tests
- infrastructure validation
- endpoint checks
- build checks
- deployment checks
- log checks
- metric or alarm checks
- manual validation

The level of verification should match the risk and scope of the task.

## Stage 6: Document

Documentation must be updated when the task changes repository truth.

Possible documentation updates include:

- current implementation
- target architecture
- API surface
- domain rules
- known gaps
- changelog
- troubleshooting
- setup instructions
- build instructions
- telemetry docs
- examples and schemas

If docs are not updated after behavior changes, the task is incomplete.

## Stage 7: Review

Before completion, the contributor must review the work against:

- the task description
- definition of done
- evidence required
- applicable policies
- Git-ready expectations
- cleanliness expectations
- production-ready expectations if applicable

The review should confirm that the change is coherent, understandable, and ready for handoff.

## Stage 8: Complete

A task can be marked complete only when:

- the requested outcome is achieved
- required verification is complete or skipped with explanation
- evidence is recorded
- affected docs are updated
- known gaps are recorded
- the change is Git-ready
- the task file includes completion notes

Completion must be based on evidence, not confidence alone.

## Stage 9: Archive

Once complete, the task file should be moved from:

`tasks-editable/active/`

to:

`tasks-editable/done/`

The completed task file should preserve:

- summary of work completed
- evidence
- known gaps
- follow-up items
- links or references to changed docs where useful

Completed task files become historical context.

## Task File Requirements

Each task file should include:

- title
- status
- background/context
- task description
- constraints
- required reading
- delivery posture
- definition of done
- evidence required
- expected verification
- expected documentation updates
- out of scope
- completion notes
- known gaps or follow-up items

The task file is the primary contract between the requester, contributor, and reviewer.

## Delivery Posture

Each task should define a delivery posture where relevant.

Examples:

- cost posture: cost-optimized, balanced, best-practice-first
- complexity posture: minimal change, moderate refactor, strategic refactor
- risk posture: conservative, standard, aggressive
- delivery urgency: low, normal, urgent, critical

This helps agents and humans understand how to make trade-offs.

## Definition of Done

The definition of done must describe what must be true before the task is considered complete.

Good definition of done items are:

- specific
- testable
- evidence-based
- relevant to the task
- clear enough for another contributor to review

Avoid vague completion criteria such as:

- "make it better"
- "clean up"
- "fix the issue"
- "update the code"

## Evidence Required

Every task should define what evidence is required.

Examples:

- test output
- successful deployment output
- screenshots
- API responses
- logs
- alarm or dashboard references
- updated documentation
- manual verification notes
- explanation of skipped verification

Evidence prevents task completion from depending on trust alone.

## Handling Blocked Tasks

If a task becomes blocked, the task file must be updated.

Blocked task notes should include:

- what is blocking progress
- who or what is needed
- what work was already done
- what risks exist
- recommended next action

Blocked tasks should not remain in active status without clear explanation.

## Handling Scope Changes

If the task scope changes, the task file must be updated.

Scope changes should record:

- what changed
- why it changed
- who requested or approved it
- how definition of done changed
- whether additional evidence is required

Silent scope drift is not allowed.

## Handling Follow-Up Work

Follow-up work should be captured clearly.

Possible locations:

- new task in `tasks-editable/backlog/`
- known gap in `docs/state-editable/known-gaps.md`
- decision entry in `docs/state-editable/decision-log.md`
- completion notes in the completed task file

Follow-up work must not be hidden in vague TODO comments only.

## Agent-Specific Rules

Agents working on tasks must:

- read the task before implementation
- identify missing context
- inspect relevant policy and state docs
- propose clarification when necessary
- update the task file as work progresses where appropriate
- record evidence and known gaps
- avoid marking tasks complete without verification

Agents must not treat task instructions as isolated from repository policy.

## Human-Specific Rules

Humans defining tasks must include enough context for safe execution.

At minimum, human contributors should provide:

- background/context
- task description
- definition of done
- evidence required

If these are missing, agents or other contributors should request clarification or draft the missing task structure before implementation begins.

## Anti-Patterns

The following are discouraged:

- starting work from a vague task
- coding without definition of done
- completing work without evidence
- leaving task files stale
- allowing active tasks to remain active after completion
- hiding blocked status
- allowing scope to drift silently
- using TODOs as the only follow-up tracking mechanism
- treating documentation updates as optional

## Good Task Outcome

A well-executed task leaves behind:

- implemented work
- verification evidence
- updated context
- clear completion notes
- known gaps if any
- follow-up tasks if needed
- a repository that is easier to understand than before

## Related Documents

- `AGENTS.md`
- `docs/operating-model/agent-workflow.md`
- `docs/operating-model/evidence-standard.md`
- `docs/operating-model/policy-governance.md`
- `docs/policy/git-ready-policy.md`
- `docs/policy/production-ready-criteria.md`
- `docs/policy/cleanliness-policy.md`
- `tasks-editable/templates/task-template.md`
