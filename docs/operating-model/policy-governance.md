# Policy Governance

## Purpose

This document defines how repository policies are created, updated, challenged, and maintained.

The goal is to keep policies useful, current, trustworthy, and aligned with the way the repository actually works.

Policies must guide contributors without becoming stale, obstructive, or disconnected from reality.

## Core Principle

Policies are living governance documents, but they must not be changed casually.

A policy should change when the repository has learned something important, when repeated problems reveal missing guidance, or when the current policy no longer supports safe and maintainable work.

## Scope

This document applies to:

- all files under `docs/policy/`
- operating model files under `docs/operating-model/`
- policy-related instructions in `AGENTS.md`
- agent and human contributor workflow rules
- policy exceptions
- policy improvement proposals
- policy conflicts discovered during work

## What Counts as a Policy

A policy is any document that defines required or expected behavior.

Examples include:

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

Operating model documents also contain governance rules and should be treated carefully.

## Policy Change Categories

Policy changes should be classified by impact.

### Low-Risk Clarification

A low-risk clarification improves wording without changing expected behavior.

Examples:

- fixing grammar
- clarifying ambiguous wording
- updating stale file paths
- adding examples that match existing expectations
- improving formatting
- removing duplicated wording

Agents may make low-risk clarifications directly when the change is obviously helpful and does not alter meaning.

### Corrective Update

A corrective update fixes guidance that is wrong, outdated, incomplete, or misleading.

Examples:

- correcting an outdated folder name
- updating a required reading list
- aligning policy text with repository structure
- adding missing guidance for a repeated issue
- correcting instructions that conflict with another policy

Corrective updates may be made directly if they are clearly justified, but the reason should be captured where appropriate.

### Material Policy Change

A material policy change alters expected behavior, engineering standards, review requirements, or contributor obligations.

Examples:

- changing testing expectations
- changing production-readiness criteria
- changing when agents may edit policy files
- adding new required verification steps
- relaxing or tightening configuration rules
- changing how tasks are approved or closed

Material policy changes should be proposed, reviewed, and recorded.

## When Policies Should Be Updated

Policies should be updated when:

- repeated mistakes reveal missing guidance
- a task exposes a gap in policy
- a policy conflicts with safe implementation
- current guidance is too vague to be useful
- repository structure changes
- architecture matures
- testing, logging, or deployment expectations change
- an incident reveals a missing standard
- agents repeatedly misinterpret a rule
- humans repeatedly skip an important practice

Policies should not be updated simply to justify a shortcut after the fact.

## When Policies Should Not Be Updated

Do not update policy when:

- one task needs a narrow exception
- a temporary workaround does not represent a new standard
- the contributor wants to avoid required verification
- the change would lower quality without clear reason
- the policy is inconvenient but correct
- the change is not understood well enough yet

In these cases, record an exception or known gap instead.

## Policy Exceptions

A policy exception is allowed when a task must temporarily or deliberately deviate from policy.

Policy exceptions must be explicit.

A policy exception should record:

- affected policy
- rule being bypassed or modified
- reason for the exception
- scope of the exception
- whether it is temporary or permanent
- risk introduced
- follow-up action if needed

Policy exceptions should not become hidden permanent behavior.

## Policy Conflict Handling

When a task conflicts with policy, contributors must not ignore the conflict.

The contributor or agent must choose one of the following paths:

1. adjust the task approach to comply with policy
2. request clarification from the human contributor
3. document a policy exception
4. propose a policy update
5. record a known gap if the issue cannot be resolved immediately

The selected path must be visible in the task notes, decision log, or policy update record.

## Agent Policy Update Rules

Agents may directly update policy files only when the change is clearly safe.

Agents may directly make:

- wording clarifications
- file path corrections
- formatting improvements
- examples that reinforce existing rules
- updates to stale references
- minor corrections that do not change behavior

Agents should not directly make material policy changes unless the task explicitly requires it and the change is recorded properly.

When in doubt, agents should propose the policy change rather than silently applying it.

## Human Policy Update Rules

Human contributors may update policy, but must still preserve governance discipline.

Human policy updates should be:

- intentional
- clear
- consistent with existing policy structure
- recorded when material
- aligned with repository goals

Humans should avoid making policy changes as an emotional reaction to a single frustrating task unless the pattern is likely to repeat.

## Required Record for Material Policy Changes

Material policy changes should be recorded in one or more of the following:

- `docs/state-editable/decision-log.md`
- relevant task file
- `docs/state-editable/changelog.md`
- a policy change proposal file if one exists

The record should explain:

- what changed
- why it changed
- what problem it solves
- what alternatives were considered
- whether it affects existing work
- whether follow-up migration or cleanup is needed

## Policy Change Proposal Format

A policy change proposal should include:

```md
# Policy Change Proposal

## Affected Policy

## Problem

## Current Policy Behavior

## Proposed Change

## Reasoning

## Risk

## Impacted Tasks or Contributors

## Required Follow-Up

## Decision
```

The proposal does not need to be long, but it must make the reason for change clear.

## Policy Ownership

Policies are owned by the repository team, not by a single agent or single contributor.

Any contributor may identify a policy issue.

No contributor should treat policy as untouchable, but no contributor should treat policy as disposable.

## Relationship Between Policy and State Docs

Policies define how work should be done.

State docs define what is currently true about the project.

Do not use policy files to store project-specific current state.

Use:

- `docs/policy/` for standards and rules
- `docs/state-editable/` for current project truth
- `tasks-editable/` for task-specific context
- `work-editable/` for temporary notes

Mixing these concerns makes policies harder to trust.

## Handling Stale Policies

If a policy becomes stale, contributors must not ignore it.

They should either:

- update it
- propose an update
- record the stale area as a known gap
- ask for clarification if the correct update is not obvious

A stale policy is dangerous because contributors may follow instructions that no longer fit the repository.

## Policy Review Triggers

A policy review should happen when:

- a production incident reveals a missing standard
- multiple tasks bypass the same policy
- contributors repeatedly ask the same question
- agents repeatedly make the same mistake
- repository structure changes
- architecture changes meaningfully
- a new workload pattern is introduced
- a policy causes avoidable friction without clear benefit

## Anti-Patterns

The following are discouraged:

- silently ignoring policy conflicts
- changing policy to justify poor implementation
- treating policy as frozen forever
- mixing current implementation details into policy files
- allowing policies to contradict each other
- letting stale file paths remain in policy
- using vague wording that cannot guide contributors
- making material policy changes without recording why

## Definition of Healthy Policy Governance

Healthy policy governance means:

- policies remain useful
- policies remain current
- policy changes are intentional
- exceptions are visible
- contributors know how to challenge weak guidance
- agents know when to update versus propose
- repository standards improve as the project matures

## Related Documents

- `AGENTS.md`
- `docs/operating-model/agent-workflow.md`
- `docs/operating-model/task-lifecycle.md`
- `docs/operating-model/evidence-standard.md`
- `docs/policy/human-contributor-rules.md`
- `docs/policy/git-ready-policy.md`
- `docs/state-editable/decision-log.md`
- `docs/state-editable/known-gaps.md`
