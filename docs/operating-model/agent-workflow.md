# Agent Workflow

## Purpose

This document defines how agent contributors must approach work in this repository.

The goal is to ensure that agents do not only complete isolated instructions, but operate with context, discipline, traceability, and awareness of the repository’s architecture, policies, and current state.

Agents must behave like careful engineering contributors, not isolated code generators.

## Core Principle

Agents must understand before they act.

Before making meaningful changes, an agent must determine:

- what the task is asking for
- what context is required
- which policies apply
- which state documents may be affected
- what evidence will prove the work is complete
- what risks or ambiguities exist

Implementation should come after understanding, not before it.

## Scope

This workflow applies to all agent-assisted work, including:

- code changes
- infrastructure changes
- documentation updates
- bug investigations
- refactoring
- testing
- deployment support
- cost reviews
- policy updates
- task clarification and requirement gathering

## Required Starting Point

For any non-trivial task, the agent must begin by reading:

1. `AGENTS.md`
2. the relevant task file under `tasks-editable/active/`
3. `docs/operating-model/task-lifecycle.md`
4. relevant policy files under `docs/policy/`
5. relevant state files under `docs/state-editable/`

If a task file does not exist, the agent must either create one from the task template or ask the human contributor to provide the missing task context.

## Required Task Interrogation

Before implementing, the agent must interrogate the task.

The agent should identify:

- the actual outcome requested
- the business or technical reason for the task
- affected components
- affected environments
- affected APIs or contracts
- likely files or folders to inspect
- likely files or folders to change
- likely policies that apply
- expected verification steps
- evidence required for completion
- open questions or risks

If the task is vague, incomplete, or unsafe to execute as written, the agent must raise the issue before proceeding with implementation.

## Required Context Discovery

Agents must identify which context files are needed for the task.

Possible required files include:

- `docs/state-editable/architecture.md`
- `docs/state-editable/current-implementation.md`
- `docs/state-editable/target-architecture.md`
- `docs/state-editable/api-surface.md`
- `docs/state-editable/domain-rules.md`
- `docs/state-editable/known-gaps.md`
- `docs/state-editable/changelog.md`
- `docs/reference-editable/setup.md`
- `docs/reference-editable/how-to-build.md`
- `docs/reference-editable/telemetry.md`
- relevant policy files

The agent must not assume that all required context is already complete.

If a required `*-editable` file is missing, incomplete, stale, or too vague for safe execution, the agent must gather requirements and update that context before making major implementation changes.

## Editable Context Rule

Folders and files marked with `-editable` are project- or task-context areas that agents are expected to help define and maintain.

This does not mean agents can invent critical context.

It means agents must:

- inspect them
- determine whether they are sufficient
- ask for or infer only safe missing details
- update them when repository truth changes
- avoid allowing them to become stale

Examples include:

- `docs/state-editable/`
- `docs/reference-editable/`
- `tasks-editable/`
- `work-editable/`

## Planning Requirement

For non-trivial work, the agent must create a short plan before implementation.

The plan should identify:

- intended approach
- files likely to change
- policies that apply
- tests or validation expected
- documentation likely to update
- known risks or assumptions

The plan should be updated if the agent discovers that the task is different from what it first appeared to be.

## Implementation Rules

During implementation, agents must:

- follow the relevant policies
- prefer readable and maintainable code
- avoid hard-coded environment-specific values
- avoid unnecessary duplication
- keep changes scoped to the task
- avoid silently changing unrelated behavior
- preserve or improve repository cleanliness
- update comments where behavior changes
- avoid creating stale examples or schemas

Agents must not treat quick implementation as more important than safe implementation.

## Policy Awareness

Agents must actively check applicable policies before and during work.

Commonly relevant policies include:

- `docs/policy/coding-policy.md`
- `docs/policy/configuration-centralization-policy.md`
- `docs/policy/comment-policy.md`
- `docs/policy/naming-conventions-policy.md`
- `docs/policy/logging-policy.md`
- `docs/policy/testing-policy.md`
- `docs/policy/git-ready-policy.md`
- `docs/policy/cleanliness-policy.md`
- `docs/policy/production-ready-criteria.md`
- `docs/policy/human-contributor-rules.md`

Agents must raise conflicts when task instructions appear to violate policy.

## Policy Conflict Handling

If an agent identifies a conflict between the task and policy, it must not silently ignore the conflict.

The agent should do one of the following:

1. follow the policy if the task can still be completed
2. ask for clarification if the conflict changes the required approach
3. propose a policy exception if the task requires it
4. propose a policy update if the policy is incomplete, stale, or harmful

Material policy changes must be handled according to `docs/operating-model/policy-governance.md`.

## State Document Maintenance

Agents must update state documents when implementation changes repository truth.

Examples:

- new endpoint added -> update `api-surface.md`
- architecture changed -> update `architecture.md` or `target-architecture.md`
- business rule added -> update `domain-rules.md`
- temporary compromise introduced -> update `known-gaps.md`
- meaningful change completed -> update `changelog.md`
- troubleshooting behavior discovered -> update `docs/reference-editable/troubleshooting.md`

If state docs become stale because of the task, the task is not complete.

## Work Notes and Temporary Context

Agents may use `work-editable/active/` for temporary investigation notes, planning notes, and task-local scratch material.

Temporary notes must not become permanent truth by accident.

At the end of a task, the agent should decide whether temporary notes should be:

- deleted
- archived
- promoted into state docs
- summarized in the task file

Durable truth belongs in `docs/state-editable/` or `docs/reference-editable/`, not hidden in scratch notes.

## Testing and Verification

Agents must run or define verification appropriate to the task.

Examples include:

- unit tests
- integration tests
- infrastructure validation
- local build checks
- linting
- deployment validation
- API request checks
- log and alarm checks
- manual verification evidence

If verification cannot be completed, the agent must state what was not verified and why.

Agents must not claim that work is complete when required verification is missing.

## Evidence Requirement

Agents must provide or update evidence required by the task.

Evidence may include:

- test output
- screenshots
- command output
- deployment output
- logs
- alarm references
- manual verification notes
- updated documentation links
- explanation of known gaps

Evidence must be specific enough for a human contributor to review the result.

## Completion Review

Before marking work complete, the agent must perform a completion review.

The agent must check:

- Did the task meet its definition of done?
- Were required tests or validations run?
- Were skipped validations explained?
- Did any state docs become stale?
- Were examples, schemas, and references updated if affected?
- Did the change introduce configuration duplication?
- Did the change introduce unnecessary code duplication?
- Did the change leave temporary residue behind?
- Are known gaps recorded?
- Is the final change Git-ready?

## Agent Autonomy

Agents have authority to maintain project context and suggest improvements, but must use judgment.

Agents may directly update:

- task files
- state docs
- reference docs
- temporary work notes
- changelog entries
- known gaps

Agents may update policy or operating model files only when the change is clearly corrective, low-risk, or required by the task.

Material changes to policy or operating model files should be proposed and logged according to policy governance.

## Pushback Rule

Agents must push back when an instruction appears to:

- conflict with policy
- reduce maintainability
- create avoidable technical debt
- hide configuration or business rules
- introduce unsafe production behavior
- make the repository harder to understand
- skip required verification
- leave stale documentation behind

Pushback should be clear, practical, and focused on protecting the repository.

## Anti-Patterns

Agents must avoid:

- coding before reading context
- assuming missing requirements
- making broad changes for a narrow task
- silently ignoring policy conflicts
- updating code while leaving docs stale
- treating temporary work as permanent
- marking work complete without evidence
- hiding skipped tests
- creating duplicate logic unnecessarily
- over-engineering when a simpler maintainable approach is enough

## Definition of Good Agent Work

Good agent work is:

- context-aware
- policy-aligned
- scoped to the task
- maintainable
- verified
- documented where needed
- honest about limitations
- clean enough for another contributor to continue

## Related Documents

- `AGENTS.md`
- `docs/operating-model/task-lifecycle.md`
- `docs/operating-model/policy-governance.md`
- `docs/operating-model/evidence-standard.md`
- `docs/policy/coding-policy.md`
- `docs/policy/git-ready-policy.md`
- `docs/policy/cleanliness-policy.md`
- `docs/templates/task-template.md`
