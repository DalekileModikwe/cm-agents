# Known Gaps

## Purpose

This document records known gaps, limitations, temporary compromises, technical debt, missing controls, and incomplete areas in the project.

This file is part of `docs/state-editable/`, which means it represents living project truth. It must be updated whenever a gap is discovered, introduced, resolved, or reclassified.

The purpose of this document is to make incomplete work visible and prevent temporary decisions from being mistaken for permanent architecture.

## Document Status

> Update this section for the project.

- Status: Draft
- Last reviewed:
- Reviewed by:
- Applies to environments:
- Known gaps in this document:

## Core Principle

Known gaps must be visible, specific, and actionable.

A gap that is hidden, vague, or forgotten creates risk for future contributors, agents, testers, and operators.

## What Counts as a Known Gap

A known gap may include:

- missing validation
- missing authentication or authorization
- missing logging
- missing metrics or alarms
- missing tests
- missing infrastructure validation
- duplicated code
- hard-coded values
- stale examples or schemas
- incomplete documentation
- temporary architecture
- manual deployment steps
- unclear business rules
- unresolved cost concerns
- production-readiness gaps
- security concerns
- operational support gaps

## Gap Status Values

Use one of these statuses:

- Open
- In Progress
- Deferred
- Accepted Temporarily
- Blocked
- Resolved
- Superseded

## Gap Severity Values

Use one of these severity values:

- Low
- Medium
- High
- Critical

Severity should reflect practical risk, not emotional urgency.

## Gap Category Values

Suggested categories:

- Architecture
- Application
- API
- Security
- Authorization
- Validation
- Configuration
- Infrastructure
- Testing
- Logging
- Telemetry
- Documentation
- Examples / Schemas
- Cost
- Operations
- Data
- Deployment
- Cleanliness

## Gap Entry Template

Use this template for new gaps.

```md
## Gap: <short title>

- Status:
- Severity:
- Category:
- First Identified:
- Identified By:
- Related Task:
- Related Files:
- Environment(s):

### Description

### Why It Matters

### Current Impact

### Risk

### Temporary Workaround

### Recommended Resolution

### Evidence / Notes

### Follow-Up

### Resolution Notes
```

## Gap Index

| Gap | Status | Severity | Category | Related Area |
|---|---|---|---|---|
|  |  |  |  |  |

## Gap: Example - Role-Based Authorization Not Yet Implemented

- Status: Open
- Severity: High
- Category: Authorization
- First Identified:
- Identified By:
- Related Task:
- Related Files:
  - `docs/state-editable/api-surface.md`
  - `docs/state-editable/target-architecture.md`
- Environment(s):

### Description

The API may currently rely on a temporary access mechanism, such as an API key, while full role-based authorization is not yet implemented.

### Why It Matters

Sensitive payment operations should be protected by proper authentication and authorization. API key access alone may not enforce user-level or role-level permissions.

### Current Impact

The system may allow access without sufficient role-based control.

### Risk

- unauthorized access
- weak production security posture
- inability to enforce business rules by role
- limited auditability

### Temporary Workaround

Restrict API key distribution and avoid treating this state as production-ready.

### Recommended Resolution

Implement the target authentication and authorization model, document roles, and update API behavior accordingly.

### Evidence / Notes

Add links or references.

### Follow-Up

Create or link the task for authorization implementation.

### Resolution Notes

Update when resolved.

## Gap: Example - Input Validation Incomplete

- Status: Open
- Severity: High
- Category: Validation
- First Identified:
- Identified By:
- Related Task:
- Related Files:
  - `docs/state-editable/api-surface.md`
  - `docs/state-editable/domain-rules.md`
- Environment(s):

### Description

Some endpoints may accept and store incoming data without sufficient validation.

### Why It Matters

Weak validation may allow invalid data, inconsistent state, incorrect balances, duplicate records, or unsafe business behavior.

### Current Impact

The system may function for ideal test cases but behave unpredictably for invalid or incomplete payloads.

### Risk

- data integrity issues
- invalid business states
- difficult troubleshooting
- inconsistent API behavior

### Temporary Workaround

Use controlled test payloads and document expected request shapes clearly.

### Recommended Resolution

Add validation aligned with domain rules and API surface expectations.

### Evidence / Notes

Add examples.

### Follow-Up

Create validation tasks per endpoint or flow.

### Resolution Notes

Update when resolved.

## Gap: Example - Examples and Schemas May Be Stale

- Status: Open
- Severity: Medium
- Category: Examples / Schemas
- First Identified:
- Identified By:
- Related Task:
- Related Files:
  - `docs/state-editable/api-surface.md`
  - `docs/policy/production-ready-criteria.md`
- Environment(s):

### Description

Example payloads, schemas, or reference API examples may not fully match the implementation.

### Why It Matters

Stale examples mislead QA testers, human contributors, and agents. They can also cause incorrect integration assumptions.

### Current Impact

Contributors may use outdated payloads or misunderstand expected API behavior.

### Risk

- failed QA testing
- incorrect integrations
- repeated support questions
- agents implementing against old examples

### Temporary Workaround

Verify examples against the actual API before relying on them.

### Recommended Resolution

Update examples and schemas as part of each endpoint or behavior change.

### Evidence / Notes

Add affected examples.

### Follow-Up

Create an examples/schema review task if needed.

### Resolution Notes

Update when resolved.

## Gap: Example - Observability Not Production-Ready

- Status: Open
- Severity: Medium
- Category: Telemetry
- First Identified:
- Identified By:
- Related Task:
- Related Files:
  - `docs/reference-editable/telemetry.md`
  - `docs/policy/logging-policy.md`
- Environment(s):

### Description

Logging, metrics, alarms, dashboards, or tracing may be incomplete.

### Why It Matters

Production systems require sufficient observability to support incident response, troubleshooting, and operational confidence.

### Current Impact

Failures may be harder to detect, diagnose, or escalate.

### Risk

- delayed incident detection
- weak operational visibility
- harder debugging
- unclear production readiness

### Temporary Workaround

Use available logs and manual checks during testing.

### Recommended Resolution

Define required telemetry per critical flow and add logs, metrics, alarms, and dashboards where needed.

### Evidence / Notes

Add references.

### Follow-Up

Create telemetry hardening task.

### Resolution Notes

Update when resolved.

## Gap: Example - Temporary Lambda Structure

- Status: Open
- Severity: Medium
- Category: Architecture
- First Identified:
- Identified By:
- Related Task:
- Related Files:
  - `docs/state-editable/current-implementation.md`
  - `docs/state-editable/target-architecture.md`
- Environment(s):

### Description

Multiple responsibilities may currently be implemented in one broad Lambda or in a structure that does not match the target architecture.

### Why It Matters

Large mixed-responsibility functions can reduce maintainability, testability, observability, and ownership clarity.

### Current Impact

Adding new features may require editing broad areas of logic and may increase duplication or regression risk.

### Risk

- harder debugging
- inconsistent validation
- duplicate logic when splitting later
- harder testing

### Temporary Workaround

Keep changes scoped and document temporary structure clearly.

### Recommended Resolution

Split responsibilities into focused functions or services with shared reusable code.

### Evidence / Notes

Add references.

### Follow-Up

Create refactoring or split-Lambda tasks.

### Resolution Notes

Update when resolved.

## Recording Resolved Gaps

Do not delete resolved gaps immediately.

When a gap is resolved:

1. change status to `Resolved`
2. record how it was resolved
3. link evidence where possible
4. link related task
5. note whether follow-up remains

Resolved gaps provide useful project history.

## Accepted Temporary Gaps

Some gaps may be accepted temporarily.

Accepted temporary gaps must include:

- why the gap is acceptable for now
- risk while the gap remains
- review date
- what would cause the gap to become unacceptable
- planned resolution path

Temporary acceptance must not become permanent neglect.

## Blocked Gaps

If a gap is blocked, record:

- what is blocking resolution
- who or what is needed
- what can still be done
- risk while blocked
- recommended next action

## Agent Instructions

Agents working with this file must:

- add gaps when incomplete work is discovered
- update gaps when work resolves or changes them
- avoid hiding temporary compromises
- distinguish current-state gaps from target-state decisions
- link gaps to tasks and affected files where possible
- avoid marking gaps resolved without evidence

## Human Contributor Instructions

Human contributors should update this file when:

- a shortcut is accepted
- a production-readiness issue is found
- QA finds an issue that reflects missing system maturity
- implementation does not match policy or target architecture
- a gap is resolved
- a gap becomes more severe or less severe

## Related Documents

- `README.md`
- `AGENTS.md`
- `docs/state-editable/architecture.md`
- `docs/state-editable/current-implementation.md`
- `docs/state-editable/target-architecture.md`
- `docs/state-editable/api-surface.md`
- `docs/state-editable/domain-rules.md`
- `docs/state-editable/decision-log.md`
- `docs/state-editable/changelog.md`
- `docs/policy/cleanliness-policy.md`
- `docs/policy/production-ready-criteria.md`
