# Logging Policy

## Purpose

This document defines how logging must be implemented across both application and infrastructure layers.

The goal is to ensure that logging supports observability, traceability, debuggability, and operational awareness across the repository.

Logging must enable contributors and operators to understand what happened, why it happened, where it happened, and what should be inspected next.

## Core Principle

Logs must tell a useful story of system behavior.

They should help another contributor or operator understand:

- what operation was attempted
- whether it succeeded or failed
- what context matters
- what follow-up action is likely needed

## Scope

This policy applies to:

- Lambda functions
- APIs, whether serverless or instance-based
- background jobs and workers
- shared libraries where operational visibility matters
- infrastructure changes and deployments
- CI/CD workflows
- integrations with external systems
- operational monitoring and alerting paths

This policy covers both application logging and infrastructure logging.

## Logging Objectives

Good logging should make it possible to:

- trace the path of a request or operation
- identify where failures occurred
- understand important business and technical events
- support incident response
- support production monitoring
- support post-incident analysis
- reduce dependency on tribal knowledge

## Logging Levels

Contributors should use logging levels deliberately and consistently.

### INFO

Use INFO for meaningful expected behavior, such as:

- request or handler start
- important workflow milestones
- successful completion of important actions
- deployment milestones
- important integration outcomes at a high level

### WARN

Use WARN for unexpected but recoverable situations, such as:

- retryable failures
- degraded behavior
- unusual but handled input
- optional dependency issues
- suspicious states that do not yet break the operation

### ERROR

Use ERROR for failures that impact expected behavior, such as:

- unhandled exceptions
- downstream dependency failures that break the flow
- deployment failures
- critical configuration failures
- business-critical processing failures

### DEBUG

Use DEBUG for deeper diagnostic detail where appropriate.

DEBUG logging should be used carefully, should not leak sensitive data, and should not create uncontrolled noise in environments where it is not needed.

## Application Logging Expectations

Application components must log enough information to explain the path and outcome of meaningful operations.

Examples include:

- handler or endpoint entry
- validation outcomes
- major decision points where the flow meaningfully changes
- external dependency calls and their results
- retries and fallback behavior
- final success or failure outcome
- important entity identifiers needed for traceability

### Structured Logging

Structured logging is strongly preferred.

Where practical, logs should include fields such as:

- timestamp
- service name
- function or component name
- environment
- correlation ID or request ID
- operation name
- relevant entity identifiers such as user ID, request ID, transaction ID, or other project-specific identifiers (the cashless-payments examples of wallet ID, card ID, and operator ID are illustrative — replace with project-appropriate entity names)
- result or status
- error type and error message where relevant

Structured logs improve filtering, querying, aggregation, alerting, and troubleshooting.

### Logging Around External Integrations

When calling downstream systems, logging should help answer:

- what was attempted
- which dependency was involved
- whether the call succeeded or failed
- whether the failure was retried
- what the downstream status or failure category was

Do not log sensitive payload data unless explicitly safe, necessary, and approved.

## Infrastructure Logging Expectations

Infrastructure logging must make it possible to understand what changed, when it changed, whether it succeeded, and how failures can be investigated.

Examples of useful infrastructure logging and audit sources include:

- CloudWatch Logs
- CloudTrail
- pipeline and deployment logs
- infrastructure validation output
- stack events
- alarm history
- resource lifecycle events

Infrastructure-related logging should support visibility into:

- deployment start and completion
- deployment failure and rollback
- resource creation, update, and deletion
- configuration changes
- permission failures
- health and scaling events
- environment-specific deployment behavior

## Correlation and Traceability

Distributed systems must support traceability across components.

Contributors should use identifiers such as:

- correlation IDs
- request IDs
- trace IDs
- transaction IDs
- deployment IDs where relevant

A production issue should be traceable across:

- entry point
- application processing
- infrastructure events
- downstream integrations
- alarms and notifications

## Error Logging Expectations

When logging errors, contributors should include enough context to make the issue diagnosable.

Helpful context may include:

- operation name
- component name
- relevant entity identifiers
- failure category
- whether the issue is retryable
- downstream dependency name
- relevant non-sensitive input context
- environment or deployment context

Avoid vague messages such as:

- "something went wrong"
- "error occurred"
- "failed"

Error logs should help a maintainer understand what failed and where to inspect next.

## Sensitive Data Rules

Logs must not expose secrets or sensitive data.

Do not log:

- secrets
- tokens
- credentials
- API keys
- raw personal data where avoidable
- raw sensitive payloads
- payment-sensitive information beyond what is strictly safe and necessary

If supportability requires sensitive context, that context must be masked, minimized, or handled through approved secure mechanisms.

## Metrics and Alerting

Logging should support meaningful monitoring and alerting.

Where appropriate, contributors should ensure that important log signals can drive:

- CloudWatch metrics
- alarms
- email notifications
- messaging or incident notifications
- dashboards
- trend analysis

Examples of useful alerting patterns include (the `repeated payment failures` example is illustrative — replace with project-appropriate business-flow failures):

- elevated 5xx error rate
- repeated Lambda invocation failures
- repeated payment failures
- deployment failures
- unusual retry spikes
- unhealthy dependency behavior
- dead-letter queue activity
- prolonged latency increases

A common pattern may include creating a CloudWatch metric filter and an alarm that notifies a configured email or operational channel.

## Infrastructure and Application Alignment

Application and infrastructure logging should complement each other.

A production issue should be diagnosable by moving across:

- infrastructure event history
- deployment logs
- runtime application logs
- metrics and alarms
- downstream dependency indicators

Logging must not be designed in isolated silos.

## Good Outcomes

A repository following this policy should make it possible to:

- investigate incidents faster
- identify failure location without guesswork
- understand what changed during deployments
- monitor important business and technical flows
- support both junior and senior troubleshooters
- improve confidence in production operations

## Validation Before Completion

Before marking a task complete, contributors should confirm that:

- important operations are logged
- failures are logged with useful context
- logs avoid sensitive data
- logs are reasonably structured
- key production issues would be discoverable
- required metrics, alarms, or notifications exist where appropriate
- infrastructure-related changes remain observable

## Anti-Patterns

The following are discouraged:

- missing logs for critical flows
- vague error messages
- logging secrets or sensitive payloads
- inconsistent log shapes across similar components
- excessive noise without operational value
- logging that cannot be tied back to a request or operation
- relying on memory or tribal knowledge instead of logs
- treating infrastructure logging as separate from operational observability

## When to Update This Policy

This policy should be updated when:

- repeated incidents reveal logging gaps
- operational tooling changes materially
- observability standards mature
- new workload patterns require clearer logging expectations
- contributors repeatedly make the same logging mistakes

## Related Documents

- `docs/policy/coding-policy.md`
- `docs/policy/testing-policy.md`
- `docs/policy/production-ready-criteria.md`
- `docs/operating-model/evidence-standard.md`
- `docs/reference-editable/troubleshooting.md`
