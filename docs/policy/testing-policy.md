# Testing Policy

## Purpose

This document defines how testing must be approached across both application and infrastructure layers.

The goal is to ensure that repository changes are:

- correct
- reliable
- safe to release
- easier to troubleshoot
- supported by evidence rather than assumption

Testing is not only about proving success. It is also about proving safe failure behavior, operational confidence, and deployment trustworthiness.

## Core Principle

Testing must demonstrate that the system behaves correctly under expected conditions, fails safely under unexpected conditions, and remains supportable after change.

## Scope

This policy applies to:

- application logic
- Lambda and serverless handlers
- APIs
- instance-based services
- background jobs
- integrations
- infrastructure changes
- deployment workflows
- observability behavior where relevant

This policy covers both application testing and infrastructure testing.

## Testing Objectives

Testing should help contributors answer:

- Does it work for the intended use case?
- Does it fail safely when given bad or unexpected input?
- Does it behave correctly when dependencies fail?
- Does infrastructure deploy and bind correctly?
- Can operators observe and support it after release?
- Is there enough evidence to trust the change?

## Testing Types

Contributors should use the level and type of testing appropriate to the task.

### Unit Testing

Unit tests are useful for:

- isolated business logic
- validation logic
- mappings
- transformation rules
- utility behavior
- edge-case handling

### Integration Testing

Integration tests are useful for:

- API routes and handlers
- database interactions
- dependency integration behavior
- event flows
- configuration binding
- infrastructure-connected behavior

### End-to-End or Flow Testing

Where appropriate, contributors should verify meaningful end-to-end flows, especially for user-facing or business-critical operations.

Examples may include (the domain-specific items below are illustrative — replace with project-appropriate flows):

- create wallet
- create card
- assign card
- top up wallet
- top up card
- pay fare
- deployment followed by runtime validation

### Manual Validation

Manual verification is acceptable where automation is not yet available, especially for:

- early-stage infrastructure
- visual operational checks
- alarm or notification testing
- environment validation
- phased rollout checks

Manual testing should still be recorded as evidence where it is part of the completion standard.

## Application Testing Expectations

Application testing must cover both normal behavior and failure behavior.

Examples of useful application tests include:

- valid request returns expected success result
- invalid input returns expected 4xx response
- unauthorized or forbidden request returns the correct response where applicable
- downstream dependency failure returns safe and understandable 5xx behavior
- retry logic behaves as intended
- invalid state transitions are blocked
- idempotent operations behave consistently where required

Testing should not focus only on happy paths.

## Serverless and API Considerations

Because applications in this repository may be serverless, API-based, or instance-based, contributors should focus on testing approach rather than fixed tool choices.

Examples of things to verify include:

- handler parsing and validation
- routing behavior
- error mapping
- serialization and response structure
- dependency calls
- environment-driven configuration
- timeout and retry behavior
- logging and metric emission where relevant

The exact mechanics may differ between Lambda, containers, and instance-hosted services, but the quality bar should remain consistent.

## Infrastructure Testing Expectations

Infrastructure testing is required for infrastructure change.

Examples include:

- template validation
- deployment success validation
- resource existence checks
- permission and access validation
- environment-specific configuration validation
- correct binding of variables, parameters, and outputs
- rollback or failure-path verification where relevant
- post-deployment smoke checks

Infrastructure testing should confirm not only that resources exist, but that they are configured correctly and support the intended application behavior.

## Observability and Operational Testing

Testing should also verify that production support mechanisms work where relevant.

Examples include:

- logs are emitted for key flows
- metrics are produced
- alarms trigger when expected
- alert notifications reach the intended destination
- deployment failures are visible
- critical operational dashboards or queries remain useful

A good example may include intentionally triggering a known failure path and confirming that:

- a 4xx or 5xx result is surfaced correctly
- the event is logged
- a CloudWatch metric or alarm is generated where appropriate
- the notification is sent to the configured email or alerting channel

## Coverage Expectations

Coverage targets can be useful, but they must not replace good judgment.

As a guideline, contributors may aim for around 80 percent code coverage where code coverage is relevant and practical.

However:

- meaningful coverage is more important than inflated numbers
- critical paths matter more than trivial lines
- high coverage with poor assertions is not a good outcome
- infrastructure and operational validation may matter as much as code coverage

Coverage should support confidence, not vanity metrics.

## Definition of Done for Testing

A task is not complete unless testing has been addressed at the right level for the task.

Depending on the task, this may include:

- unit tests
- integration tests
- infrastructure validation
- manual evidence
- failure-path checks
- observability checks
- deployment verification

The contributor must be able to explain what was tested, what was not tested, and why.

## Evidence Expectations

Testing must produce usable evidence where required.

Examples include:

- test run output
- screenshots
- deployment validation output
- logs showing expected behavior
- alarm screenshots or references
- notes about manual verification
- links to dashboards, alarms, or metrics where relevant

Testing that cannot be demonstrated is harder to trust.

## Good Outcomes

A repository following this policy should produce changes that are:

- safer to release
- easier to review
- easier to support
- less likely to fail silently
- more trustworthy during handoff
- better prepared for both application and infrastructure incidents

## Anti-Patterns

The following are discouraged:

- testing only happy paths
- skipping failure-path testing without explanation
- relying only on manual confidence
- treating infrastructure deployment as sufficient proof of correctness
- treating code coverage as the only success measure
- leaving observability behavior untested for critical flows
- marking work complete without evidence of verification
- writing brittle tests that only mirror implementation details without proving behavior

## Validation Before Completion

Before marking work complete, contributors should ask:

- Were the important success cases verified?
- Were the important failure cases verified?
- Were 4xx and 5xx behaviors considered where relevant?
- Was infrastructure validated if infrastructure changed?
- Were logs, metrics, or alarms checked where relevant?
- Is the level of evidence appropriate for the risk and scope of the task?
- Are known gaps or untested areas clearly documented?

## When to Update This Policy

This policy should be updated when:

- repeated defects reveal missing testing expectations
- infrastructure maturity changes the testing baseline
- new workload types require clearer guidance
- contributors repeatedly under-test or over-trust narrow evidence
- operational incidents reveal that observability or infrastructure validation was insufficient

## Related Documents

- `docs/policy/coding-policy.md`
- `docs/policy/logging-policy.md`
- `docs/policy/production-ready-criteria.md`
- `docs/operating-model/evidence-standard.md`
- `docs/state-editable/known-gaps.md`
