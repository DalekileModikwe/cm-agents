# Architecture

## Purpose

This document describes the architecture of the project.

This file is part of `docs/state-editable/`, which means it represents living project truth. It must be updated whenever the architecture changes or when missing architecture context is discovered.

The purpose of this document is to help contributors and agents understand how the system is structured, why it is structured that way, and how future changes should fit into the wider design.

## Document Status

> Update this section for the project.

- Status: Draft
- Last reviewed:
- Reviewed by:
- Applies to environments:
- Known gaps:

## Architecture Summary

> Fill this section in for the project.

Describe the architecture in plain language.

Include:

- what the system does
- the main components
- how users or systems interact with it
- where data is stored
- what external systems are involved
- what infrastructure supports it
- what is temporary versus target-state

Example:

This project provides a cashless payments API that supports wallet creation, card creation, card assignment, wallet and card top-ups, and fare payment flows. The current implementation may include API Gateway, Lambda functions, DynamoDB, and supporting infrastructure. The target architecture may evolve toward clearer service boundaries, shared reusable logic, stronger validation, role-based authentication, better observability, and production-ready operational controls.

## Architecture Goals

Document the major architecture goals.

Examples:

- keep implementation modular
- separate responsibilities clearly
- support multiple environments
- avoid hard-coded environment values
- centralize configuration
- support strong observability
- support safe deployment and rollback
- support future migration or refactoring
- keep the system understandable for junior contributors
- balance best practice with cost constraints

## Non-Goals

Document what the architecture is not currently trying to solve.

Examples:

- not solving all production maturity gaps in one task
- not replacing all existing APIs immediately
- not forcing expensive architecture where cost-optimized design is required
- not refactoring every temporary implementation without a migration plan

## Current Architecture

Summarize the current architecture.

Include:

- current services
- current infrastructure
- current APIs or endpoints
- current data stores
- current authentication or authorization approach
- current deployment approach
- current observability approach
- current limitations

For detailed current implementation notes, refer to:

- `docs/state-editable/current-implementation.md`

## Target Architecture

Summarize the intended or preferred architecture direction.

Include:

- desired service boundaries
- desired Lambda or API structure
- desired shared code structure
- desired configuration structure
- desired validation and authentication model
- desired observability and alarm model
- desired production-readiness state

For detailed target-state notes, refer to:

- `docs/state-editable/target-architecture.md`

## Component Overview

> Update this table for the project.

| Component | Purpose | Current State | Target State | Notes |
|---|---|---|---|---|
| API Gateway | Expose API endpoints |  |  |  |
| Lambda Functions | Execute business logic |  |  |  |
| DynamoDB | Store payment-related data |  |  |  |
| Shared Code | Reusable logic and utilities |  |  |  |
| Authentication / Authorization | Protect API access |  |  |  |
| Monitoring / Telemetry | Logs, metrics, alarms |  |  |  |
| Infrastructure Templates | Provision resources |  |  |  |

## System Boundaries

Document what is inside and outside this system.

### In Scope

Examples:

- API endpoints owned by this repository
- Lambda functions owned by this repository
- infrastructure templates owned by this repository
- data stores owned by this repository
- project-specific documentation and policies

### Out of Scope

Examples:

- external transport operator applications
- external business applications
- third-party payment providers
- external identity providers
- unrelated shared infrastructure

## Data Flow Overview

Describe how data flows through the system.

Include:

- entry point
- request validation
- authentication/authorization
- business logic
- data store interaction
- external system calls
- response generation
- logging and telemetry

Example structure:

1. Client sends request to API endpoint.
2. API Gateway receives request.
3. Request is routed to compute layer.
4. Compute layer validates input.
5. Compute layer applies business rules.
6. Data is read or written.
7. Logs and metrics are emitted.
8. Response is returned.

## Deployment Architecture

Describe how the system is deployed.

Include:

- environments
- accounts
- regions
- deployment tools
- infrastructure templates
- CI/CD process
- manual deployment steps if any
- rollback approach if known

## Environment Architecture

> Update this table for the project.

| Environment | Purpose | Account | Region | Notes |
|---|---|---|---|---|
| Dev | Development/testing |  |  |  |
| QA | QA validation |  |  |  |
| Prod | Production |  |  |  |

## Configuration Architecture

Describe how configuration is managed.

Include:

- environment variables
- parameter store paths
- secrets manager usage
- config files
- defaults
- overrides
- naming conventions

Refer to:

- `docs/policy/configuration-centralization-policy.md`

## Authentication and Authorization Architecture

Describe how access is controlled.

Include:

- current auth model
- target auth model
- API keys
- tokens
- roles
- permissions
- known gaps

If role-based access is not yet implemented, state that clearly and link to known gaps.

## Data Architecture

Describe the data layer.

Include:

- data stores
- table/entity names
- key structure
- indexes
- relationships
- consistency expectations
- retention expectations
- known schema gaps

Detailed entity or domain rules should also be documented in:

- `docs/state-editable/domain-rules.md`

## Observability Architecture

Describe logging, metrics, alarms, tracing, and dashboards.

Include:

- log locations
- metric sources
- alarms
- notification channels
- tracing approach
- correlation IDs
- known observability gaps

Refer to:

- `docs/reference-editable/telemetry.md`
- `docs/policy/logging-policy.md`

## Security Architecture

Describe security-relevant design decisions.

Include:

- secrets handling
- least privilege approach
- API protection
- data protection
- logging restrictions
- environment isolation
- known security gaps

## Cost Architecture

Describe cost-related architecture decisions.

Include:

- cost posture
- expensive resources
- cost-optimized design choices
- accepted trade-offs
- areas needing cost review
- scale assumptions

This is especially important when best practice and cost constraints may conflict.

## Resilience and Failure Handling

Describe how the system handles failure.

Include:

- retry behavior
- idempotency expectations
- timeout behavior
- fallback behavior
- dead-letter queues if applicable
- alarms
- manual recovery
- known failure risks

## Architecture Decisions

Summarize major architecture decisions here or link to:

- `docs/state-editable/decision-log.md`

Examples:

| Date | Decision | Reason | Status |
|---|---|---|---|
|  |  |  |  |

## Known Architecture Gaps

List known gaps or link to:

- `docs/state-editable/known-gaps.md`

Examples:

- role-based authentication not yet implemented
- shared logic not yet centralized
- observability incomplete
- examples or schemas need updates
- temporary Lambda structure still in use
- Route 53 not yet integrated
- production alarms not complete

## Diagrams

Add diagrams or diagram placeholders here.

Examples:

```text
[Diagram 1 - High-level architecture]
[Diagram 2 - Request flow]
[Diagram 3 - Deployment architecture]
[Diagram 4 - Data flow]
```

If diagrams become stale, they must be updated or marked as stale.

## Agent Instructions

Agents working with this file must:

- treat this file as living project truth
- update it when architecture changes
- avoid inventing missing architecture details without clarification
- record uncertainty clearly
- update known gaps when architecture is incomplete
- ensure implementation changes do not leave this file stale

## Human Contributor Instructions

Human contributors should update this file when:

- architecture changes
- new components are added
- deployment structure changes
- target architecture changes
- major trade-offs are accepted
- diagrams are added or updated
- architecture gaps are discovered

## Related Documents

- `README.md`
- `AGENTS.md`
- `docs/state-editable/current-implementation.md`
- `docs/state-editable/target-architecture.md`
- `docs/state-editable/domain-rules.md`
- `docs/state-editable/api-surface.md`
- `docs/state-editable/decision-log.md`
- `docs/state-editable/known-gaps.md`
- `docs/reference-editable/telemetry.md`
- `docs/policy/production-ready-criteria.md`
