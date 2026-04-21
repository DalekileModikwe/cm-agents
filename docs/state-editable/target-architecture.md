# Target Architecture

## Purpose

This document describes the intended future architecture of the project.

This file is part of `docs/state-editable/`, which means it represents living project direction. It must be updated whenever the target architecture changes, becomes clearer, or when implementation work causes the target state to mature.

The purpose of this document is to help contributors and agents understand where the project is going, not only what exists today.

## Document Status

> Update this section for the project.

- Status: Draft
- Last reviewed:
- Reviewed by:
- Applies to environments:
- Known gaps:

## Target Architecture Summary

> Fill this section in for the project.

Describe the desired future architecture in plain language.

Include:

- what the system should become
- what the major target components are
- what problems the target architecture solves
- how the target architecture improves the current implementation
- what trade-offs are accepted
- what remains out of scope

Example:

The target architecture should mature the current cashless payments implementation from a functional prototype into a maintainable, observable, secure, and production-ready API platform. The target state may include clearer Lambda or service boundaries, reusable shared logic, centralized configuration, stronger validation, role-based authorization, structured logging, automated testing, infrastructure validation, and production monitoring.

## Target Architecture Goals

Document the main target goals.

Examples:

- split broad responsibilities into clear service or function boundaries
- centralize shared logic
- avoid duplicated validation and mapping
- centralize configuration
- support multiple environments cleanly
- strengthen authentication and authorization
- improve logging, metrics, alarms, and traceability
- improve testing and production readiness
- preserve compatibility where required
- keep cost practical and deliberate
- support future extension without major rewrites

## Target Non-Goals

Document what the target architecture is not trying to solve right now.

Examples:

- not replacing all legacy systems immediately
- not implementing every future payment feature now
- not over-engineering low-risk flows
- not adopting expensive infrastructure without a clear reason
- not breaking existing clients without a migration plan

## Current-to-Target Transition

Describe how the project should move from current implementation to target architecture.

Include:

- what should be preserved
- what should be refactored
- what should be split
- what should be centralized
- what should be retired
- what can remain temporarily
- what must be migrated carefully

| Current State | Target State | Transition Approach | Notes |
|---|---|---|---|
|  |  |  |  |

## Target Component Model

> Update this table for the project.

| Component | Target Responsibility | Notes |
|---|---|---|
| API Gateway | Expose stable API contracts and route requests to the correct compute layer |  |
| Lambda Functions / Services | Encapsulate focused business capabilities |  |
| Shared Code | Hold reusable validation, mapping, configuration, and utility logic |  |
| Data Store | Store payment, wallet, card, and transaction data consistently |  |
| Auth Layer | Enforce authentication and role-based authorization |  |
| Telemetry | Provide logs, metrics, alarms, and tracing |  |
| Infrastructure | Provision resources repeatably through IaC |  |

## Target Service or Function Boundaries

Describe desired compute boundaries.

Examples:

- wallet operations
- card operations
- assignment operations
- top-up operations
- fare payment operations
- shared validation
- shared data access
- shared response mapping
- shared error handling

Target boundaries should reduce large mixed-responsibility functions and make ownership easier to understand.

## Target API Design

Describe the intended API shape.

Include:

- endpoint grouping
- versioning strategy
- base URL approach
- request/response consistency
- error response standard
- authorization expectations
- compatibility expectations
- migration approach from existing endpoints

Detailed endpoint contracts should live in:

- `docs/state-editable/api-surface.md`

## Target Data Model

Describe the intended data design.

Include:

- core entities
- relationships
- keys and indexes
- consistency expectations
- transaction or idempotency requirements
- audit or history expectations
- migration considerations

Detailed business rules should live in:

- `docs/state-editable/domain-rules.md`

## Target Configuration Model

Describe how configuration should work.

Include:

- environment-specific values
- parameter paths
- secrets
- default values
- feature flags
- runtime config
- deployment config

Target configuration must align with:

- `docs/policy/configuration-centralization-policy.md`

## Target Authentication and Authorization

Describe the intended access model.

Include:

- authentication source
- role-based authorization
- API key usage, if any
- token validation
- service-to-service access
- environment differences
- migration plan from current auth behavior

## Target Logging and Telemetry

Describe the intended observability model.

Include:

- structured logs
- correlation IDs
- metrics
- alarms
- dashboards
- tracing
- alert notifications
- production incident support

Refer to:

- `docs/reference-editable/telemetry.md`
- `docs/policy/logging-policy.md`

## Target Testing Model

Describe the intended testing approach.

Include:

- unit testing
- integration testing
- API testing
- infrastructure validation
- deployment smoke tests
- observability testing
- failure-path testing

Refer to:

- `docs/policy/testing-policy.md`

## Target Infrastructure Model

Describe the intended infrastructure pattern.

Include:

- IaC tool
- deployment accounts
- workload accounts
- regions
- networking
- API Gateway
- Lambda or service deployment
- DynamoDB or database setup
- DNS / Route 53
- certificates
- alarms
- deployment pipeline

## Target Production Readiness

Describe what must be true before the system is production-ready.

Examples:

- authentication and authorization implemented
- validation complete for critical flows
- error mapping consistent
- logs and metrics in place
- alarms configured
- tests implemented
- examples and schemas current
- deployment and rollback path understood
- known gaps documented

Refer to:

- `docs/policy/production-ready-criteria.md`

## Target Cost Posture

Document cost expectations and trade-offs.

Examples:

- cost-optimized
- balanced
- best-practice-first
- temporary low-cost implementation
- production-grade implementation with controlled cost
- cost risks requiring review

Target architecture must be realistic for the project’s budget and operating context.

## Target Migration Strategy

Document how changes should be introduced safely.

Examples:

- introduce versioned endpoints
- keep old endpoints active during migration
- gradually move clients to new routes
- use parallel stacks temporarily
- deploy new Lambdas before removing old logic
- maintain compatibility until QA is complete
- remove stale infrastructure after migration

## Target Architecture Decisions

Summarize major decisions or link to:

- `docs/state-editable/decision-log.md`

| Date | Decision | Reason | Status |
|---|---|---|---|
|  |  |  |  |

## Target Known Gaps

Document target-state gaps or link to:

- `docs/state-editable/known-gaps.md`

Examples:

- target auth model not finalized
- target endpoint versioning not finalized
- production alarm thresholds not finalized
- cost posture requires review
- data retention not finalized
- dashboard design not finalized

## Diagrams

Add target architecture diagrams or placeholders here.

Examples:

```text
[Diagram 1 - Target high-level architecture]
[Diagram 2 - Target request flow]
[Diagram 3 - Target deployment architecture]
[Diagram 4 - Target observability flow]
```

Diagrams must be kept current when the target architecture changes.

## Agent Instructions

Agents working with this file must:

- distinguish target-state from current-state
- update this file when target architecture changes
- avoid treating aspirational design as already implemented
- raise conflicts between implementation and target architecture
- update known gaps when target decisions are incomplete
- avoid inventing target-state decisions without clarification

## Human Contributor Instructions

Human contributors should update this file when:

- architecture direction changes
- new target patterns are agreed
- migration strategy changes
- target service boundaries change
- production readiness expectations change
- cost posture changes
- target diagrams are added or updated

## Related Documents

- `README.md`
- `AGENTS.md`
- `docs/state-editable/architecture.md`
- `docs/state-editable/current-implementation.md`
- `docs/state-editable/api-surface.md`
- `docs/state-editable/domain-rules.md`
- `docs/state-editable/decision-log.md`
- `docs/state-editable/known-gaps.md`
- `docs/policy/production-ready-criteria.md`
- `docs/policy/configuration-centralization-policy.md`
- `docs/policy/testing-policy.md`
- `docs/policy/logging-policy.md`
