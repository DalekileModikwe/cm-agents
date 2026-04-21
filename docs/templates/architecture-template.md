# Architecture Template

## Purpose

Use this template to create or refresh `docs/state-editable/architecture.md` for a project.

This template helps contributors and agents capture the architecture in a consistent, reviewable, and project-specific way.

Do not leave template guidance in the final architecture document unless it is still useful.

## How to Use This Template

1. Copy this template into `docs/state-editable/architecture.md`.
2. Replace placeholder text with project-specific details.
3. Remove sections that do not apply.
4. Add diagrams or diagram placeholders where useful.
5. Update related files when architecture facts affect them.

Related files to review:

- `docs/state-editable/current-implementation.md`
- `docs/state-editable/target-architecture.md`
- `docs/state-editable/api-surface.md`
- `docs/state-editable/domain-rules.md`
- `docs/state-editable/known-gaps.md`
- `docs/state-editable/decision-log.md`

---

# Architecture

## Document Status

- Status:
- Last reviewed:
- Reviewed by:
- Applies to environments:
- Known gaps:

## Architecture Summary

Describe the architecture in plain language.

Include:

- what the system does
- main components
- users or consuming systems
- data stores
- external systems
- infrastructure
- current-state versus target-state notes

## Architecture Goals

List the architecture goals.

Examples:

- maintainable service boundaries
- centralized configuration
- strong observability
- safe deployment
- cost-conscious infrastructure
- clear validation and authorization
- junior-friendly maintainability

## Non-Goals

List what this architecture is not trying to solve.

Examples:

- not replacing all legacy systems immediately
- not implementing every future feature now
- not using expensive production-grade options before the project is ready
- not breaking existing clients without a migration path

## Current Architecture

Summarize what exists today.

Include:

- current compute layer
- current API layer
- current data layer
- current auth model
- current deployment approach
- current observability state
- current temporary compromises

## Target Architecture

Summarize where the architecture is intended to go.

Include:

- target compute boundaries
- target API structure
- target data model
- target authorization
- target telemetry
- target testing and production-readiness posture

## Component Overview

| Component | Purpose | Current State | Target State | Notes |
|---|---|---|---|---|
|  |  |  |  |  |

## System Boundaries

### In Scope

- 

### Out of Scope

- 

## Data Flow Overview

Describe the main request or event flow.

Example:

1. Client sends request.
2. API receives request.
3. Auth/validation occurs.
4. Business logic executes.
5. Data is read or written.
6. Logs/metrics are emitted.
7. Response is returned.

## Deployment Architecture

Describe:

- environments
- accounts
- regions
- deployment tools
- pipelines
- manual steps
- rollback approach

## Environment Architecture

| Environment | Purpose | Account | Region | Notes |
|---|---|---|---|---|
| Dev |  |  |  |  |
| QA |  |  |  |  |
| Prod |  |  |  |  |

## Configuration Architecture

Describe:

- environment variables
- parameter store
- secrets manager
- config files
- defaults
- overrides

## Authentication and Authorization Architecture

Describe:

- current auth
- target auth
- roles
- permissions
- API keys
- token validation
- known gaps

## Data Architecture

Describe:

- entities
- tables/databases
- keys and indexes
- consistency expectations
- retention expectations
- audit/history expectations

## Observability Architecture

Describe:

- logs
- metrics
- alarms
- dashboards
- tracing
- correlation IDs
- notification channels

## Security Architecture

Describe:

- secrets handling
- least privilege approach
- API protection
- data protection
- environment isolation
- sensitive logging restrictions

## Cost Architecture

Describe:

- cost posture
- cost-sensitive design decisions
- expensive resources
- accepted cost trade-offs
- areas requiring cost review

## Resilience and Failure Handling

Describe:

- retries
- timeouts
- idempotency
- fallback behavior
- dead-letter queues
- manual recovery
- failure alarms

## Architecture Decisions

| Date | Decision | Reason | Status |
|---|---|---|---|
|  |  |  |  |

Link larger decisions to:

- `docs/state-editable/decision-log.md`

## Known Architecture Gaps

List or link known gaps.

Examples:

- missing role-based authorization
- incomplete telemetry
- incomplete validation
- temporary compute structure
- missing production alarms
- stale diagrams

## Diagrams

Add diagrams or placeholders.

```text
[Diagram 1 - High-level architecture]
[Diagram 2 - Request flow]
[Diagram 3 - Deployment architecture]
[Diagram 4 - Data flow]
```

## Review Checklist

Before finalizing this document, confirm:

- current-state and target-state are clearly separated
- temporary compromises are documented
- known gaps are linked or listed
- diagrams are current or clearly marked as placeholders
- related state docs are aligned
- no secrets or sensitive values are included
