# Current Implementation

## Purpose

This document describes what currently exists in the project.

This file is part of `docs/state-editable/`, which means it represents living project truth. It must be updated when implementation details change.

The goal is to help contributors and agents understand the real current state of the system, including what is working, what is temporary, what is incomplete, and what must not be mistaken for target architecture.

## Document Status

> Update this section for the project.

- Status: Draft
- Last reviewed:
- Reviewed by:
- Applies to environments:
- Known gaps:

## Current Implementation Summary

> Fill this section in for the project.

Describe the current implementation in plain language.

Include:

- what has already been built
- what is functional
- what is temporary
- what is incomplete
- what should not be treated as permanent architecture

Example:

The current implementation provides the initial cashless payment operations through API Gateway and Lambda functions. A DynamoDB backend is used for storage. The initial implementation focuses on functional endpoint behavior and may not yet include complete validation, role-based authorization, mature observability, shared code structure, or production-ready controls.

## Current System Capabilities

List what the system can currently do.

Examples:

- create wallet
- create card
- assign card
- top up wallet
- top up card
- pay fare
- retrieve wallet or card data
- write data to DynamoDB
- expose endpoints through API Gateway

| Capability | Current Status | Notes |
|---|---|---|
| Create wallet |  |  |
| Create card |  |  |
| Assign card |  |  |
| Top up wallet |  |  |
| Top up card |  |  |
| Pay fare |  |  |

## Current Components

> Update this table for the project.

| Component | Current Implementation | Status | Notes |
|---|---|---|---|
| API Gateway |  |  |  |
| Lambda Functions |  |  |  |
| DynamoDB |  |  |  |
| Shared Code |  |  |  |
| Authentication |  |  |  |
| Authorization |  |  |  |
| Logging |  |  |  |
| Testing |  |  |  |
| Infrastructure |  |  |  |

## Current API Surface

Summarize the current API surface or link to:

- `docs/state-editable/api-surface.md`

Include:

- base URLs
- routes
- methods
- request shapes
- response shapes
- required headers
- authentication method
- known gaps

Do not include secrets or sensitive API keys.

## Current Data Stores

Document current data stores.

Examples:

- DynamoDB tables
- RDS databases
- S3 buckets
- queues
- parameter stores

| Data Store | Purpose | Key Details | Notes |
|---|---|---|---|
|  |  |  |  |

## Current Configuration

Describe how configuration currently works.

Include:

- environment variables
- parameters
- secrets
- hard-coded values if any
- config files
- deployment parameters

If hard-coded values exist, document them clearly as current-state gaps rather than accepted target-state design.

Refer to:

- `docs/policy/configuration-centralization-policy.md`

## Current Authentication and Authorization

Describe the current access control model.

Examples:

- no auth yet
- API key only
- JWT validation
- role-based access
- IAM-based access
- custom authorizer
- temporary development access

Document known gaps clearly.

## Current Validation Behavior

Describe what validation exists today.

Include:

- request validation
- schema validation
- business-rule validation
- data integrity checks
- duplicate handling
- idempotency behavior
- known missing validation

If the current API accepts and stores nearly any valid payload shape, state that clearly.

## Current Logging and Telemetry

Describe what observability exists today.

Include:

- logs
- metrics
- alarms
- dashboards
- tracing
- correlation IDs
- notification channels

If observability is incomplete, document it as a known gap.

Refer to:

- `docs/reference-editable/telemetry.md`

## Current Testing

Describe what tests exist today.

Include:

- unit tests
- integration tests
- infrastructure validation
- manual testing
- Postman collections
- smoke tests
- known untested areas

If tests are missing or incomplete, state that clearly.

## Current Infrastructure

Describe current infrastructure.

Include:

- infrastructure-as-code tool
- templates
- stacks
- deployment method
- accounts
- regions
- API Gateway setup
- Lambda setup
- data store setup
- networking
- Route 53 or DNS status
- monitoring resources

## Current Deployment Process

Describe how the system is currently deployed.

Include:

- manual steps
- automated pipeline
- environment promotion
- build/package process
- deployment commands
- rollback process if any
- known deployment limitations

## Current Known Temporary Decisions

List temporary decisions that exist in the current implementation.

Examples:

- all logic temporarily lives in one Lambda
- API key used before full role-based access exists
- validation incomplete
- Route 53 not yet configured
- shared code not yet extracted
- observability not yet production-ready
- examples and schemas incomplete

| Temporary Decision | Reason | Risk | Follow-Up |
|---|---|---|---|
|  |  |  |  |

## Current Known Gaps

Summarize known gaps or link to:

- `docs/state-editable/known-gaps.md`

Examples:

- missing role-based authorization
- insufficient input validation
- missing error mapping
- incomplete tests
- incomplete logs or alarms
- duplicated logic
- stale examples or schemas
- incomplete documentation

## Current Constraints

Document constraints that affect the current implementation.

Examples:

- time constraints
- cost constraints
- limited team experience
- legacy compatibility
- existing API compatibility
- infrastructure limits
- deployment account restrictions
- environment availability

## Current Risks

Document current implementation risks.

Examples:

- insufficient validation may allow invalid state
- weak authorization may expose endpoints
- duplicated logic may drift
- missing alarms may delay incident response
- hard-coded configuration may break environment promotion
- stale examples may mislead testers or agents

## What Contributors Must Not Assume

Contributors and agents must not assume that:

- current implementation equals target architecture
- temporary shortcuts are approved permanent standards
- missing validation is intentional
- missing logs or tests are acceptable
- examples are correct unless reviewed
- schemas are current unless verified
- API behavior is production-ready unless proven

## Evidence of Current Behavior

Add evidence that proves the current implementation state.

Examples:

- sample endpoint responses
- deployment outputs
- screenshots
- logs
- test outputs
- API Gateway route screenshots
- DynamoDB table screenshots
- Postman collection references

## Agent Instructions

Agents working with this file must:

- treat this file as the source of truth for what currently exists
- update it when current implementation changes
- distinguish current-state from target-state
- record temporary compromises clearly
- avoid silently turning temporary work into permanent design
- update known gaps when incomplete current behavior is discovered

## Human Contributor Instructions

Human contributors should update this file when:

- features are added or removed
- current endpoints change
- deployment behavior changes
- infrastructure changes
- validation/auth/logging/testing maturity changes
- temporary shortcuts are introduced or removed
- current examples or schemas change

## Related Documents

- `README.md`
- `AGENTS.md`
- `docs/state-editable/architecture.md`
- `docs/state-editable/target-architecture.md`
- `docs/state-editable/api-surface.md`
- `docs/state-editable/domain-rules.md`
- `docs/state-editable/known-gaps.md`
- `docs/state-editable/changelog.md`
- `docs/reference-editable/telemetry.md`
- `docs/policy/production-ready-criteria.md`
