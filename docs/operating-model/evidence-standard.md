# Evidence Standard

## Purpose

This document defines what counts as acceptable evidence when completing work in this repository.

The goal is to make completion reviewable, trustworthy, and repeatable.

A task is not complete simply because a contributor says it is complete. Completion must be supported by evidence appropriate to the task.

## Core Principle

Evidence must prove the outcome, not merely describe the effort.

Good evidence allows another contributor to understand:

- what was changed
- how it was verified
- what worked
- what was not verified
- what risks or gaps remain
- whether the definition of done was satisfied

## Scope

This standard applies to:

- application work
- infrastructure work
- documentation work
- testing work
- deployment work
- bug fixes
- refactoring
- operational improvements
- agent-assisted work
- human-only work

## Evidence Objectives

Evidence should answer:

- Did the requested change happen?
- Was the result verified?
- Was the verification appropriate for the task?
- Are failures, limitations, or skipped checks visible?
- Can another contributor review the result without relying only on trust?
- Is the repository state now consistent with the work completed?

## Evidence Must Be Specific

Evidence must be specific enough to review.

Weak evidence:

- "tested"
- "works"
- "done"
- "deployed successfully"
- "checked logs"
- "looks good"

Stronger evidence:

- command output showing tests passed
- API request and response examples
- deployment event output
- CloudWatch log excerpts
- screenshots of alarms or dashboards
- manual verification notes with steps followed
- links or references to updated docs
- explanation of skipped validation and why it was acceptable

## Evidence Types

Different work requires different evidence.

### Test Evidence

Examples:

- unit test output
- integration test output
- coverage report
- failure-path test results
- endpoint test results
- manual test notes

Test evidence should indicate what was tested and whether it passed.

### Application Evidence

Examples:

- sample request and response
- logs showing expected behavior
- error response examples
- validation failure examples
- screenshots of successful flows
- transaction or operation identifiers where safe

Application evidence should prove that behavior matches the task outcome.

### Infrastructure Evidence

Examples:

- template validation output
- deployment output
- stack events
- created resource references
- permission validation
- environment variable or parameter validation
- smoke test results
- rollback or failure-path evidence where relevant

Infrastructure evidence should prove that resources are not only created, but configured correctly for the intended behavior.

### Logging and Observability Evidence

Examples:

- CloudWatch log excerpts
- metric filter confirmation
- alarm configuration screenshots or references
- alarm test results
- dashboard screenshots
- notification delivery evidence
- trace or correlation examples

Observability evidence should prove that important behavior can be seen and investigated.

### Documentation Evidence

Examples:

- links or references to updated docs
- summary of changed docs
- updated schemas
- updated examples
- updated diagrams
- updated troubleshooting steps

Documentation evidence should prove that repository truth was kept current.

### Review Evidence

Examples:

- summary of diff reviewed
- explanation of files changed
- known gaps
- skipped checks
- follow-up tasks
- policy exceptions
- decision log references

Review evidence helps contributors understand what remains and why.

## Evidence by Task Type

### Feature Work

Feature work should usually include:

- success-path verification
- relevant failure-path verification
- updated docs or examples
- logs or observability notes where relevant
- task completion notes

### Bug Fixes

Bug fixes should usually include:

- description of the bug
- reproduction path where available
- evidence that the issue no longer occurs
- regression test where practical
- notes about related risks or affected areas

### Refactoring

Refactoring should usually include:

- explanation of what changed structurally
- evidence that behavior is preserved
- test results
- notes about removed duplication or improved structure
- updated docs if architecture or structure changed

### Infrastructure Changes

Infrastructure changes should usually include:

- validation output
- deployment output or dry-run/change-set evidence
- resource configuration evidence
- permission or access validation where relevant
- smoke test or post-deployment verification
- monitoring or alarm evidence where relevant

### Documentation-Only Changes

Documentation-only changes should include:

- summary of what was updated
- reason for the update
- affected files
- whether implementation behavior was checked or not

Documentation-only tasks still require evidence that the correct documentation was changed.

## Definition of Done Evidence

Each task file should define the evidence required for that specific task.

If a task file does not define evidence, the contributor or agent must define reasonable evidence before completing the task.

A task should not be closed without answering:

- What evidence proves the task is done?
- Where is that evidence recorded?
- What was not verified?
- Are there known gaps?

## Skipped Verification

Sometimes verification cannot be completed.

This is acceptable only when it is explicit.

Skipped verification notes must include:

- what was skipped
- why it was skipped
- risk of skipping it
- recommended follow-up
- whether the task can still be considered complete

Do not hide skipped tests or skipped validation.

## Evidence Storage

Evidence may be stored in:

- task completion notes
- screenshots or artifacts linked from task files
- documentation updates
- changelog entries
- decision log entries
- CI/CD results
- deployment records
- monitoring or dashboard references

Temporary evidence can live in `work-editable/active/` during execution, but durable evidence should be summarized or linked from the relevant task file.

## Evidence and Sensitive Data

Evidence must not expose sensitive data.

Do not include:

- secrets
- tokens
- credentials
- raw payment-sensitive data
- unnecessary personal data
- production data that should not be shared

Sensitive values must be redacted, masked, or summarized safely.

## Evidence Quality Checklist

Before closing a task, contributors should confirm:

- evidence is specific
- evidence maps to the definition of done
- evidence covers important success paths
- evidence covers important failure paths where relevant
- skipped checks are explained
- sensitive data is not exposed
- docs and examples were updated if needed
- known gaps are recorded

## Agent Evidence Rules

Agents must not mark work complete without evidence.

Agents must:

- identify evidence required before starting meaningful work
- collect evidence during execution
- record skipped verification honestly
- update task files with completion notes
- avoid vague claims such as "tested successfully" without proof
- make evidence understandable to human reviewers

If the environment prevents running a check, the agent must state the limitation and suggest the next reasonable verification step.

## Human Evidence Rules

Human contributors must provide enough evidence for others to trust and review the work.

Humans should not accept agent output as complete unless evidence is present and appropriate.

Humans defining tasks should include evidence expectations up front.

## Evidence Anti-Patterns

The following are discouraged:

- claiming work is done without proof
- using vague evidence statements
- hiding failed or skipped tests
- relying only on visual confidence
- omitting infrastructure validation for infrastructure changes
- leaving docs stale after behavior changes
- storing important evidence only in temporary scratch notes
- including sensitive data in screenshots or logs
- treating code coverage as proof without meaningful assertions

## Good Evidence Outcome

Good evidence allows a reviewer to say:

- I understand what changed.
- I can see how it was verified.
- I know what was not verified.
- I know what risks remain.
- I can trust that the task completion is not just a claim.

## When to Update This Standard

This standard should be updated when:

- reviewers repeatedly ask for missing proof
- tasks are closed with weak evidence
- production incidents reveal insufficient verification
- infrastructure work needs clearer evidence expectations
- agent workflows need more precise completion rules
- documentation or example drift becomes a recurring issue

## Related Documents

- `AGENTS.md`
- `docs/operating-model/agent-workflow.md`
- `docs/operating-model/task-lifecycle.md`
- `docs/operating-model/policy-governance.md`
- `docs/policy/testing-policy.md`
- `docs/policy/logging-policy.md`
- `docs/policy/git-ready-policy.md`
- `docs/policy/production-ready-criteria.md`
- `tasks-editable/templates/task-template.md`
