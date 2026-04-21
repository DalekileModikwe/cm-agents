# Git-Ready Policy

## Purpose

This document defines the minimum repository readiness standard for code before it is committed, submitted for review, or handed off.

The purpose of this policy is to ensure that every change is:

- understandable
- reviewable
- verifiable
- appropriately scoped
- safe to merge
- aligned with repository standards

A change is not considered complete just because it works locally. It must also be ready for collaboration, review, testing, and long-term maintenance.

---

## Core Principle

Every contribution must be left in a state that another contributor can understand, verify, and safely continue from.

Git-ready work must not create confusion for reviewers or future contributors.

---

## Scope

This policy applies to:

- application code
- Lambda code
- infrastructure code
- configuration changes
- test changes
- documentation changes
- generated changes that are intended to remain in the repository
- agent-generated or agent-assisted contributions

---

## What Git-Ready Means

A change is Git-ready when it is:

- intentionally scoped
- internally consistent
- free of accidental edits
- aligned with applicable policies
- tested or verified at the appropriate level
- documented where necessary
- understandable without hidden assumptions

---

## Required Pre-Commit Review

Before a contributor considers work ready for commit or review, they must inspect the change set and confirm:

- the change only includes intended files
- no accidental edits are included
- no unrelated formatting-only changes are mixed into the task without reason
- no secrets or sensitive values are present
- no temporary debug code remains
- no stale TODO comments were introduced without explanation
- no incomplete placeholders remain unless intentionally documented

Contributors must actively review the diff, not assume the change set is correct.

---

## Scope Control

Each change should have a clear and understandable purpose.

Contributors should prefer:

- one coherent objective per change set
- logically grouped edits
- separation between refactor work and feature work where practical
- separation between behavior changes and documentation cleanup where practical

Avoid bundling unrelated changes together unless there is a strong reason.

A reviewer should be able to understand what the change is trying to accomplish without untangling unrelated edits.

---

## Required Quality Checks

Before work is considered Git-ready, contributors must complete the checks appropriate to the task.

Examples include:

- build or compilation checks
- linting or static validation
- automated tests
- infrastructure validation
- configuration review
- log or telemetry review
- manual verification for critical paths
- documentation updates where repository truth changed

The exact checks may vary by task, but the absence of verification must never be hidden.

If a check could not be run, that must be explicitly stated.

---

## Task Alignment

Before finalizing a change, contributors must return to the task definition and verify that the work matches:

- task context
- task description
- definition of done
- evidence required
- stated constraints
- delivery posture such as cost sensitivity or risk sensitivity

A change must not drift away from the original task intent without that drift being explicitly documented.

---

## Documentation Readiness

If the work changes repository truth, the contributor must update affected documentation before declaring the work ready.

This may include updates to:

- `docs/state-editable/current-implementation.md`
- `docs/state-editable/target-architecture.md`
- `docs/state-editable/api-surface.md`
- `docs/state-editable/domain-rules.md`
- `docs/state-editable/known-gaps.md`
- `docs/state-editable/changelog.md`
- relevant task files

If the code changed and the documentation is now stale, the work is not Git-ready.

---

## Comment and Naming Readiness

Contributors must ensure that new or changed code is aligned with:

- `docs/policy/comment-policy.md`
- `docs/policy/naming-conventions-policy.md`
- `docs/policy/coding-policy.md`

This includes:

- clear naming
- comments that explain intent where needed
- removal of misleading or stale comments
- readable code structure

---

## Configuration Readiness

Before finalizing a change, contributors must confirm that they did not introduce:

- new hard-coded environment values
- duplicated configuration values
- hidden product-specific or environment-specific behavior
- insecure handling of secrets

Configuration-related changes must align with `docs/policy/configuration-centralization-policy.md`.

---

## Testing and Logging Readiness

Contributors must confirm that the change respects:

- `docs/policy/testing-policy.md`
- `docs/policy/logging-policy.md`

This means:

- critical flows are verified
- key failures are considered
- important behavior is observable
- new code does not silently reduce debuggability

---

## Clean Diff Expectation

A Git-ready diff should be easy to review.

Contributors should avoid:

- excessive unrelated renaming
- unnecessary file movement
- mixed whitespace-only noise
- temporary commented-out code
- unexplained generated artifacts
- dead experimental code left behind

A clean diff reduces review overhead and lowers the chance of hidden mistakes.

---

## Evidence Readiness

Before marking work complete, contributors must ensure that the evidence required by the task exists and is understandable.

Examples of acceptable evidence may include:

- test results
- screenshots
- deployment validation output
- logs
- links to alarms or dashboards
- notes about manual verification
- justification for known exceptions

A contribution is not Git-ready if completion cannot be reasonably verified.

---

## Agent and Human Contributor Expectations

### Human contributors must:

- review their diff before handoff
- confirm task alignment
- ensure the repository is not left in a confusing state
- avoid committing partial work as if it were complete

### Agent contributors must:

- interrogate the task before concluding work
- check whether relevant docs became stale
- verify applicable tests or validation steps
- avoid hidden assumptions
- avoid marking work complete when required evidence is missing

Agents must not treat “code written” as equivalent to “task complete.”

---

## Temporary Work and Partial Readiness

Not all work will be fully complete at the same time. Partial work may still be committed when necessary, but it must be clearly identified as partial.

If work is intentionally incomplete, contributors must make that explicit through:

- task notes
- known gaps
- TODOs with reasoning
- changelog or decision log entries where needed

Partial work must never be presented as production-ready or review-complete when it is not.

---

## Anti-Patterns

The following are not Git-ready behaviors:

- committing unrelated changes together
- leaving debug code in place
- leaving stale comments or stale docs
- committing code without reviewing the diff
- claiming completion without verification
- hiding skipped tests or skipped validation
- leaving generated clutter in the repository
- introducing secrets into tracked files
- treating temporary scaffolding as finished implementation

---

## Definition of Git-Ready Work

A Git-ready contribution is one that:

- clearly serves the task
- contains only intended changes
- is reviewable and understandable
- has appropriate verification
- leaves documentation consistent with the code
- does not hide risks or incomplete work
- is safe for another contributor to pick up from

---

## When to Update This Policy

This policy should be updated when:

- repeated review issues expose missing guidance
- contributors regularly submit confusing or incomplete diffs
- repository workflow changes
- agent contribution patterns reveal preventable failures
- new verification expectations become standard

---

## Related Documents

- `docs/policy/coding-policy.md`
- `docs/policy/comment-policy.md`
- `docs/policy/naming-conventions-policy.md`
- `docs/policy/configuration-centralization-policy.md`
- `docs/policy/testing-policy.md`
- `docs/policy/logging-policy.md`
- `docs/policy/cleanliness-policy.md`
- `docs/operating-model/agent-workflow.md`
- `docs/operating-model/evidence-standard.md`
