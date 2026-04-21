# Human Contributor Rules

## Purpose

This document defines the expected behavior of human contributors working in this repository.

The goal is to ensure that human contributors work consistently, preserve repository quality, collaborate effectively with agents and other humans, and leave behind clear, trustworthy, maintainable changes.

This document focuses on contributor behavior, decision-making, communication, and responsibility.

---

## Core Principle

Human contributors are responsible not only for making changes, but for protecting the clarity, maintainability, and long-term health of the repository.

A human contributor must improve or preserve repository trust.

---

## Scope

This policy applies to any human who:

- writes code
- reviews code
- defines tasks
- updates documentation
- works with agents
- approves or hands off implementation work
- changes infrastructure or operational behavior

---

## Expected Contributor Behavior

Human contributors must:

- read the relevant context before acting
- understand the task before editing code
- question weak approaches
- avoid unnecessary shortcuts
- keep repository truth current
- leave a clean and reviewable change set
- record known limitations honestly
- avoid guessing when critical context is missing

Human contributors are expected to think beyond the immediate patch and consider the effect of their work on future contributors.

---

## Required Reading Before Meaningful Work

Before starting non-trivial work, human contributors should review, where applicable:

1. `AGENTS.md`
2. the active task file
3. `docs/operating-model/agent-workflow.md`
4. relevant policy files
5. relevant state files such as architecture, current implementation, target architecture, and domain rules

If critical context is missing or stale, the contributor should correct or clarify it before continuing with meaningful implementation work.

---

## Responsibility to Understand the Task

Human contributors must not begin implementation with only a shallow reading of the task.

Before acting, contributors should understand:

- the purpose of the task
- the business or technical outcome expected
- constraints
- risks
- required evidence
- definition of done
- cost or delivery posture if stated
- affected docs and systems

A contributor who does not understand the task well enough to explain it should not treat themselves as ready to implement it.

---

## Responsibility to Gather Requirements

When repository context is incomplete, human contributors must gather the missing requirements rather than silently inventing them.

This is especially important for:

- project-specific editable docs
- domain rules
- architecture decisions
- compatibility expectations
- rollout constraints
- testing expectations
- security-sensitive changes

Human contributors should treat insufficient context as a real issue to resolve, not as permission to guess.

---

## Working With Editable Project Context

Files or folders marked as editable are expected to be shaped by project or task context.

Human contributors must understand that editable files may begin incomplete.

If a required editable file is too vague, stale, or empty for safe work, the contributor should:

1. gather the missing information
2. draft or update the relevant file
3. confirm that the repository context is now sufficient
4. only then continue with the main implementation task

This applies particularly to state, task, and reference files that are meant to reflect project reality.

---

## Working With Agents

Human contributors are expected to use agents responsibly.

This includes:

- giving agents enough task context to succeed
- ensuring required docs exist or are created first
- reviewing agent output critically
- not assuming agent-generated work is correct by default
- ensuring agents do not silently bypass policy
- making sure agent-produced changes are verified before acceptance

Agents are collaborators, not substitutes for judgment.

---

## Responsibility to Challenge and Push Back

Human contributors must challenge approaches that appear weak, unsafe, unclear, or unnecessarily costly.

Pushback is expected when:

- instructions conflict with architecture
- instructions conflict with repository policy
- a shortcut will likely create technical debt
- a request is under-specified in a dangerous way
- a design decision increases fragility without a good reason
- a better maintainable approach is available

Polite disagreement is part of protecting repository quality.

---

## Responsibility to Keep Docs Current

When implementation changes repository truth, human contributors must ensure that the relevant docs are updated.

This may include:

- architecture
- current implementation
- target architecture
- domain rules
- examples
- schemas
- API references
- troubleshooting notes
- changelog entries
- known gaps
- setup or build steps

Human contributors must not leave behind a repository where code and documentation disagree.

---

## Responsibility to Keep Examples and Schemas Current

Contributors must remember that examples, schemas, sample payloads, diagrams, and supporting references are part of the product context of the repository.

If behavior changes, contributors must review and update, where applicable:

- example requests
- example responses
- JSON or event schemas
- infrastructure examples
- configuration examples
- diagrams
- troubleshooting examples

This is a common area of neglect and must be treated as real work, not optional polish.

---

## Responsibility to Leave Reviewable Work

Human contributors must leave work in a form that another person can review and continue safely.

This means:

- the diff is understandable
- the scope is coherent
- verification is clear
- known issues are visible
- docs are not left stale
- no avoidable clutter remains

A confusing or half-explained change is not responsible contribution.

---

## Responsibility to Verify

Human contributors must verify their work at the level appropriate to the task.

This may include:

- local builds
- tests
- infrastructure validation
- manual checks
- reviewing logs
- checking metrics or alarms
- reviewing deployment outputs
- comparing the result to the task requirements

If verification could not be completed, that limitation must be made explicit.

---

## Responsibility to Record Reality Honestly

Contributors must be honest about:

- what is complete
- what is incomplete
- what was not tested
- what is still temporary
- what known risks remain
- what still depends on future cleanup or migration

Repository trust depends on honest state reporting.

---

## Cleanliness Responsibility

Human contributors must not leave behind unnecessary residue.

This includes:

- dead code
- stale examples
- stale comments
- abandoned task notes in permanent folders
- vague TODOs
- debug residue
- duplicate logic with no explanation

If cleanup is deferred, it must be recorded clearly.

---

## Collaboration Responsibility

Human contributors must work in a way that helps others.

This includes:

- choosing understandable names
- writing useful comments where needed
- leaving decision context behind
- documenting why important trade-offs were made
- making handoff easier, not harder

A contributor should assume someone else will need to continue this work later.

---

## Anti-Patterns

The following behaviors are discouraged:

- coding before understanding the task
- guessing critical requirements
- blindly accepting agent output
- bypassing policy because a change is urgent
- leaving stale examples or schemas
- failing to update state docs after meaningful changes
- hiding incomplete work behind vague wording
- preserving clutter because cleanup is inconvenient
- pushing forward without challenging weak design decisions

---

## Definition of Responsible Human Contribution

A responsible human contribution is one that:

- understands the task
- respects repository policy
- updates context when needed
- verifies the result honestly
- keeps docs and examples aligned
- collaborates well with both humans and agents
- leaves the repository safer and easier to trust

---

## When to Update This Policy

This policy should be updated when:

- repeated human contributor mistakes reveal missing guidance
- collaboration patterns change
- agent-assisted workflows mature
- documentation neglect becomes a recurring problem
- task-definition or handoff practices evolve

---

## Related Documents

- `AGENTS.md`
- `docs/operating-model/agent-workflow.md`
- `docs/operating-model/task-lifecycle.md`
- `docs/operating-model/policy-governance.md`
- `docs/policy/coding-policy.md`
- `docs/policy/git-ready-policy.md`
- `docs/policy/cleanliness-policy.md`
- `docs/state-editable/current-implementation.md`
- `docs/state-editable/target-architecture.md`
- `docs/state-editable/domain-rules.md`
