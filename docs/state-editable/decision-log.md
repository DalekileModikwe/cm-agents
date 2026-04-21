# Decision Log

## Purpose

This document records important decisions made during the life of the project.

This file is part of `docs/state-editable/`, which means it represents living project history. It must be updated when contributors make or discover meaningful architectural, technical, operational, policy, or product decisions.

The purpose of the decision log is to preserve reasoning, not just outcomes.

## Document Status

> Update this section for the project.

- Status: Draft
- Last reviewed:
- Reviewed by:
- Applies to:
- Known gaps:

## Why This Log Exists

Projects lose context when decisions remain only in chat, meetings, tickets, or memory.

This log helps contributors and agents understand:

- what was decided
- why it was decided
- what alternatives were considered
- what trade-offs were accepted
- whether the decision is temporary or permanent
- what follow-up is required

A good decision log prevents contributors from re-litigating the same decisions without context.

## What Should Be Logged

Record decisions that affect:

- architecture
- API contracts
- data model
- authentication or authorization
- infrastructure design
- deployment strategy
- testing strategy
- logging and telemetry
- cost posture
- production readiness
- policy changes
- migration strategy
- temporary compromises
- compatibility expectations

Not every small implementation detail needs a decision entry.

## What Does Not Need to Be Logged

Do not overuse this file for:

- tiny code-level choices
- obvious fixes
- formatting changes
- routine dependency updates
- temporary scratch notes
- task progress updates that belong in task files

If the reasoning will matter later, log it. If not, avoid clutter.

## Decision Status Values

Use one of these statuses:

- Proposed
- Accepted
- Superseded
- Rejected
- Deprecated
- Temporary
- Under Review

## Decision Entry Template

Use this template for new decisions.

```md
## Decision: <short decision title>

- Date:
- Status:
- Owner / Contributor:
- Related Task:
- Related Files:

### Context

### Decision

### Reasoning

### Alternatives Considered

### Trade-Offs

### Impact

### Risks

### Follow-Up

### Review Date
```

## Decision Index

| Date | Decision | Status | Related Area |
|---|---|---|---|
|  |  |  |  |

## Decision: Example - Use Temporary API Key Before Role-Based Authorization

- Date:
- Status: Temporary
- Owner / Contributor:
- Related Task:
- Related Files:
  - `docs/state-editable/api-surface.md`
  - `docs/state-editable/known-gaps.md`

### Context

The API needs an initial protection mechanism while full role-based authorization is not yet implemented.

### Decision

Use an API key temporarily as a minimal access control mechanism.

### Reasoning

This allows early testing while the more mature authorization model is being designed and implemented.

### Alternatives Considered

- no protection
- full role-based authorization immediately
- custom authorizer immediately

### Trade-Offs

The API key approach is simpler and faster but does not provide proper user or role-level authorization.

### Impact

Endpoints can be tested earlier, but production readiness remains incomplete until target authorization is implemented.

### Risks

- API key may be overtrusted
- role-specific behavior cannot be enforced
- security posture may be insufficient for production

### Follow-Up

- implement target authentication and authorization
- document role rules
- update API surface
- update known gaps once resolved

### Review Date

Add date.

## Decision: Example - Split Large Lambda Into Focused Functions

- Date:
- Status: Proposed
- Owner / Contributor:
- Related Task:
- Related Files:
  - `docs/state-editable/target-architecture.md`
  - `docs/policy/coding-policy.md`

### Context

The current implementation may place multiple responsibilities inside one Lambda function.

### Decision

Move toward focused Lambda functions or service boundaries for major capabilities.

### Reasoning

This improves maintainability, observability, testability, and ownership clarity.

### Alternatives Considered

- keep one broad Lambda
- split only by API Gateway route
- split by domain capability
- move to a larger service API

### Trade-Offs

Splitting functions may increase deployment complexity and duplicated setup unless shared code and configuration are handled properly.

### Impact

The repository will need better shared code structure, consistent configuration, and clearer endpoint ownership.

### Risks

- duplicated logic if shared helpers are not introduced
- inconsistent logging or error handling across functions
- more resources to monitor

### Follow-Up

- define shared code structure
- update target architecture
- update testing and telemetry approach
- update API surface as routes change

### Review Date

Add date.

## Decision: Example - Use Cost-Optimized Architecture Where Practical

- Date:
- Status: Proposed
- Owner / Contributor:
- Related Task:
- Related Files:
  - `docs/state-editable/architecture.md`
  - `docs/state-editable/target-architecture.md`

### Context

Best-practice architecture can be expensive. The project may need to balance production maturity with realistic cost constraints.

### Decision

Use a balanced or cost-optimized posture unless a task explicitly requires best-practice-first architecture.

### Reasoning

The system must be practical to operate within budget while still protecting critical reliability, security, and maintainability needs.

### Alternatives Considered

- always choose cheapest option
- always choose best-practice-first option
- define cost posture per task

### Trade-Offs

Cost optimization may require accepting certain operational limitations temporarily, but those limitations must be documented.

### Impact

Tasks should define cost posture where relevant.

### Risks

- cost optimization may be mistaken for production maturity
- underinvestment in monitoring or resilience may create operational risk

### Follow-Up

- include cost posture in task template
- create cost-review skill or workflow
- document known cost-related trade-offs

### Review Date

Add date.

## Policy Decision Entries

Use this section for material policy decisions.

Examples:

- testing expectations changed
- production-ready criteria tightened
- agents allowed to update certain files
- evidence standards changed
- new policy folder introduced

## Architecture Decision Entries

Use this section for architecture-level decisions.

Examples:

- service boundary choice
- deployment pattern
- database choice
- API versioning approach
- DNS/custom domain approach
- region/account strategy

## Operational Decision Entries

Use this section for operational decisions.

Examples:

- alarm thresholds
- log retention
- deployment rollback model
- monitoring ownership
- support process

## Cost Decision Entries

Use this section for cost-related decisions.

Examples:

- use serverless for lower idle cost
- avoid high-cost always-on infrastructure
- defer expensive resilience until production maturity
- choose balanced cost posture for early environments

## Temporary Decision Entries

Use this section for temporary decisions.

Temporary decisions must include:

- why temporary
- when to review
- what would replace it
- risk while it remains active

## Superseded Decisions

If a decision is replaced, do not delete it.

Update its status to `Superseded` and add:

- superseding decision
- date superseded
- reason

This preserves history and prevents confusion.

## Decision Review

Decision entries should be reviewed when:

- architecture changes
- incidents occur
- policies change
- target architecture changes
- temporary decisions age beyond their intended period
- repeated tasks challenge the same decision

## Agent Instructions

Agents working with this file must:

- add entries when meaningful decisions are made
- avoid logging trivial implementation details
- update statuses when decisions are superseded
- link decisions to tasks and affected files where possible
- record reasoning, not only outcomes
- mark temporary decisions clearly

## Human Contributor Instructions

Human contributors should update this file when:

- decisions are made in meetings or chats
- architecture direction changes
- trade-offs are accepted
- a policy decision is made
- a temporary workaround is approved
- an old decision is replaced

## Related Documents

- `README.md`
- `AGENTS.md`
- `docs/operating-model/policy-governance.md`
- `docs/state-editable/architecture.md`
- `docs/state-editable/current-implementation.md`
- `docs/state-editable/target-architecture.md`
- `docs/state-editable/known-gaps.md`
- `docs/state-editable/changelog.md`
- `docs/policy/production-ready-criteria.md`
