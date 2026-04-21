# Telemetry

## Purpose

This document describes the telemetry, observability, monitoring, and operational visibility for this project.

This file is part of `docs/reference-editable/`, which means it must be customized per project. Contributors and agents should update this file whenever logging, metrics, traces, alarms, dashboards, or operational monitoring behavior changes.

## Telemetry Status

> Update this section for the project.

- Status: Draft
- Last reviewed:
- Reviewed by:
- Applies to environments:
- Known gaps:

## Required Reading

Before modifying telemetry, read:

1. `AGENTS.md`
2. `docs/policy/logging-policy.md`
3. `docs/policy/testing-policy.md`
4. `docs/policy/production-ready-criteria.md`
5. `docs/operating-model/evidence-standard.md`
6. `docs/state-editable/architecture.md`
7. `docs/state-editable/current-implementation.md`
8. relevant task file under `tasks-editable/active/`

## Telemetry Philosophy

Telemetry must help contributors and operators understand what the system is doing and what has gone wrong.

Good telemetry should support:

- troubleshooting
- incident response
- performance monitoring
- deployment validation
- audit and traceability
- production readiness
- business-critical flow monitoring

Telemetry should be useful, structured, and actionable.

## Telemetry Scope

Telemetry may include:

- application logs
- infrastructure logs
- metrics
- alarms
- dashboards
- traces
- audit events
- deployment events
- health checks
- error tracking
- notification channels

## System Components Covered

> Update this table for the project.

| Component | Telemetry Type | Tool / Location | Notes |
|---|---|---|---|
| API | Logs / metrics |  |  |
| Lambda functions | Logs / metrics / traces |  |  |
| Infrastructure deployments | Stack events / pipeline logs |  |  |
| Database / data store | Metrics / alarms |  |  |
| External integrations | Logs / metrics |  |  |

## Application Logs

Document where application logs are written.

Examples:

- CloudWatch Log Groups
- container logs
- instance service logs
- application log files
- centralized logging platform

| Component | Log Location | Format | Retention | Notes |
|---|---|---|---|---|
|  |  |  |  |  |

## Infrastructure Logs

Document where infrastructure and deployment logs can be found.

Examples:

- CloudFormation stack events
- CloudTrail
- CodeBuild logs
- CodePipeline logs
- deployment scripts
- Terraform plan/apply output
- Service Catalog provisioning history

| Source | Location | Purpose | Notes |
|---|---|---|---|
|  |  |  |  |

## Metrics

Document important metrics.

Examples:

- request count
- 4xx error count
- 5xx error count
- latency
- Lambda duration
- Lambda errors
- Lambda throttles
- DynamoDB read/write throttles
- queue depth
- payment failure count
- top-up failure count
- deployment failure count

| Metric | Source | Why It Matters | Expected Range / Threshold |
|---|---|---|---|
|  |  |  |  |

## Alarms

Document alarms that exist or should exist.

| Alarm Name | Condition | Notification Target | Environment | Notes |
|---|---|---|---|---|
|  |  |  |  |  |

Example alarm patterns:

- high 5xx error count
- repeated Lambda failures
- latency above agreed threshold
- deployment failure
- queue depth too high
- data store throttling
- payment failures above acceptable threshold
- no successful events for a period where activity is expected

## Notification Channels

Document where alerts are sent.

Examples:

- email distribution list
- Slack channel
- Teams channel
- incident management platform
- SMS or escalation path

| Channel | Purpose | Owner | Notes |
|---|---|---|---|
|  |  |  |  |

## Dashboards

Document dashboards or useful views.

| Dashboard | Location | Purpose | Notes |
|---|---|---|---|
|  |  |  |  |

Dashboards should help answer:

- is the system healthy?
- are users affected?
- are errors increasing?
- are dependencies failing?
- did a deployment change behavior?
- are business-critical flows working?

## Tracing

Document tracing if available.

Examples:

- AWS X-Ray
- distributed trace IDs
- correlation IDs
- request IDs
- transaction IDs

| Trace Source | Tool / Location | Notes |
|---|---|---|
|  |  |  |

Tracing should help connect:

- API request
- Lambda or service execution
- database calls
- downstream integrations
- errors and retries

## Correlation IDs

Document correlation ID strategy.

Include:

- where correlation IDs are created
- where they are passed
- log field name
- response header name if applicable
- how to search by correlation ID

Example fields:

- `correlationId`
- `requestId`
- `transactionId`
- `traceId`

## Health Checks

Document health checks and smoke tests.

| Health Check | Endpoint / Command | Expected Result | Notes |
|---|---|---|---|
|  |  |  |  |

Health checks may include:

- API health endpoint
- Lambda invocation
- database connection check
- dependency readiness check
- deployment smoke check

## Business Flow Monitoring

For business-critical systems, document telemetry for important flows.

Examples:

- wallet creation
- card creation
- card assignment
- wallet top-up
- card top-up
- fare payment
- refund or reversal if applicable
- failed payment monitoring
- duplicate transaction detection

| Flow | Success Signal | Failure Signal | Alert Needed |
|---|---|---|---|
|  |  |  |  |

## Deployment Monitoring

Document how deployments are monitored.

Examples:

- deployment pipeline status
- CloudFormation stack status
- rollback detection
- post-deployment smoke test
- alarm watch period after release
- error comparison before/after deployment

## Log Query Examples

Add useful log queries here.

Examples may include:

```text
Find all errors for a correlation ID:
<query goes here>
```

```text
Find failed payments:
<query goes here>
```

```text
Find 5xx responses:
<query goes here>
```

Update these examples for the actual logging tool used by the project.

## Alarm Testing

Document how alarms are tested.

Examples:

- simulate known failure
- trigger test metric
- use controlled test event
- confirm notification delivery
- verify alarm returns to normal state

Do not test alarms in a way that creates production risk.

## Retention and Access

Document retention and access expectations.

| Telemetry Source | Retention | Access Required | Notes |
|---|---|---|---|
|  |  |  |  |

Consider:

- log retention periods
- sensitive data handling
- who can access production logs
- audit requirements
- cost implications of high-volume logging

## Cost Considerations

Telemetry has cost impact.

Contributors should consider:

- excessive log volume
- high-cardinality metrics
- unnecessary DEBUG logs
- long retention periods
- expensive dashboards or queries
- tracing sampling rates

Telemetry should be sufficient and useful, but not wasteful.

## Known Gaps

Document telemetry gaps here.

Examples:

- no dashboard exists yet
- alarms not configured for a flow yet
- tracing not enabled yet
- correlation ID not propagated through all services
- log format inconsistent across functions
- manual alerting still required

Known gaps should also be reflected in `docs/state-editable/known-gaps.md` where appropriate.

## Telemetry Evidence

When telemetry is part of a task, acceptable evidence may include:

- log excerpts
- metric screenshots or references
- alarm configuration screenshot or reference
- notification delivery evidence
- dashboard screenshot
- trace example
- CloudFormation or IaC output showing alarm creation
- manual test notes

## Agent Instructions

Agents working with telemetry must:

- follow `docs/policy/logging-policy.md`
- avoid logging sensitive data
- update this file when telemetry behavior changes
- record known telemetry gaps
- verify alarms or logs where required by the task
- avoid claiming telemetry exists without evidence

## Human Contributor Instructions

Human contributors should update this file when:

- new logs are added
- metrics are added or changed
- alarms are added or changed
- dashboards are created
- tracing is introduced
- notification channels change
- operational support expectations change

## Related Documents

- `docs/policy/logging-policy.md`
- `docs/policy/testing-policy.md`
- `docs/policy/production-ready-criteria.md`
- `docs/operating-model/evidence-standard.md`
- `docs/state-editable/architecture.md`
- `docs/state-editable/current-implementation.md`
- `docs/state-editable/known-gaps.md`
- `docs/reference-editable/troubleshooting.md`
