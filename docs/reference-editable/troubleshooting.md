# Troubleshooting

## Purpose

This document captures common problems, symptoms, likely causes, investigation steps, and fixes for this project.

This file is part of `docs/reference-editable/`, which means it should be updated as contributors discover repeatable troubleshooting knowledge.

The goal is to reduce repeated debugging effort and make support easier for humans and agents.

## Troubleshooting Status

> Update this section for the project.

- Status: Draft
- Last reviewed:
- Reviewed by:
- Applies to environments:
- Known gaps:

## Required Reading

Before troubleshooting, read:

1. `README.md`
2. `AGENTS.md`
3. `docs/reference-editable/getting-started.md`
4. `docs/reference-editable/setup.md`
5. `docs/reference-editable/telemetry.md`
6. relevant task file under `tasks-editable/active/`, if troubleshooting for a task

For production or production-like issues, also read:

- `docs/policy/logging-policy.md`
- `docs/policy/testing-policy.md`
- `docs/policy/production-ready-criteria.md`
- `docs/operating-model/evidence-standard.md`

## Troubleshooting Principles

When troubleshooting, contributors should:

- identify the symptom clearly
- avoid guessing too early
- check recent changes first
- inspect logs and metrics
- verify configuration
- check permissions and environment bindings
- reproduce safely where possible
- document the actual cause once known
- document the fix and verification

A useful troubleshooting note should help the next person solve the problem faster.

## Safety Rules

Do not troubleshoot by making risky production changes without understanding impact.

Avoid:

- deleting resources without approval
- rotating secrets without coordination
- changing production configuration blindly
- disabling alarms without recording why
- testing destructive flows in production
- exposing sensitive data in troubleshooting notes

## Investigation Template

Use this structure when adding a new troubleshooting entry.

```md
## Issue: <short issue name>

### Symptom

### Affected Environment

### Affected Component

### Likely Cause

### Investigation Steps

### Fix / Resolution

### Verification

### Related Logs / Metrics / Alarms

### Follow-Up
```

## Quick Checks

Start with these common checks.

### 1. Confirm Environment

Check:

- environment name
- AWS account
- AWS region
- API base URL
- deployment stage
- configuration source
- current branch

### 2. Confirm Credentials and Permissions

Examples:

```bash
aws sts get-caller-identity
```

Check:

- account ID
- role
- profile
- region
- whether access matches the task

### 3. Check Recent Changes

Inspect:

- recent commits
- deployment history
- CloudFormation stack events
- pipeline runs
- changed environment variables
- changed parameters or secrets
- changed API routes
- changed permissions

### 4. Check Logs

Use the telemetry guide to locate logs:

- `docs/reference-editable/telemetry.md`

Look for:

- errors
- warnings
- correlation IDs
- request IDs
- failed dependency calls
- timeout messages
- permission failures

### 5. Check Metrics and Alarms

Inspect:

- error count
- 4xx rate
- 5xx rate
- latency
- retries
- throttles
- queue depth
- Lambda errors
- deployment failures

## Common Issue Categories

### Setup Issues

Examples:

- missing dependency
- wrong tool version
- missing environment variable
- missing local config
- AWS profile not configured
- private package access denied

Record fixes here as they are discovered.

### Build Issues

Examples:

- dependency restore fails
- package installation fails
- compilation error
- Docker build fails
- infrastructure template validation fails

Refer to:

- `docs/reference-editable/how-to-build.md`

### API Issues

Examples:

- endpoint returns 400
- endpoint returns 401 or 403
- endpoint returns 500
- unexpected response shape
- missing route
- incorrect stage/base URL
- API key missing or invalid

Investigation steps may include:

- check request payload
- check required headers
- check route/stage
- check logs
- check integration target
- check Lambda/function errors
- check auth configuration

### Lambda or Serverless Issues

Examples:

- handler fails
- timeout
- permission denied
- environment variable missing
- dependency missing
- event shape mismatch
- cold start issue
- downstream dependency failure

Investigation steps may include:

- check CloudWatch logs
- inspect event payload
- confirm environment variables
- confirm IAM permissions
- confirm timeout and memory
- confirm dependency packaging
- invoke with a known test event

### Infrastructure Issues

Examples:

- stack deployment failed
- rollback occurred
- resource already exists
- permission error
- missing parameter
- invalid template
- wrong region or account
- output not exported
- service limit reached

Investigation steps may include:

- inspect stack events
- validate template
- confirm parameters
- confirm account and region
- confirm IAM role
- check quotas
- check dependencies

### Configuration Issues

Examples:

- wrong table name
- wrong API URL
- wrong environment variable
- missing secret
- missing parameter
- inconsistent config between environments

Investigation steps may include:

- inspect config source
- compare environment values
- check parameter store
- check secrets manager
- check deployment outputs
- check centralized config code

### Data Issues

Examples:

- missing record
- duplicate record
- invalid state transition
- unexpected data shape
- stale test data
- wrong partition key or index

Investigation steps may include:

- confirm expected entity ID
- inspect data store safely
- verify request payload
- verify business rules
- check recent migrations or schema changes

### Authentication and Authorization Issues

Examples:

- rejected token
- missing API key
- incorrect role
- forbidden operation
- expired credentials
- wrong identity provider

Investigation steps may include:

- check auth configuration
- inspect token issuer/audience where safe
- confirm API Gateway authorizer behavior
- confirm IAM permissions
- confirm environment-specific auth settings

### Observability Issues

Examples:

- logs missing
- metrics missing
- alarm did not trigger
- alert notification not received
- correlation ID missing
- dashboard stale

Investigation steps may include:

- confirm logging configuration
- confirm metric filter
- confirm alarm threshold
- confirm notification target
- confirm permissions
- confirm telemetry deployment

## Troubleshooting Entries

Add project-specific troubleshooting entries below.

## Issue: Example - API Returns 500

### Symptom

API request returns HTTP 500.

### Affected Environment

Example: dev / QA / prod.

### Affected Component

Example: API Gateway, Lambda, backend dependency.

### Likely Cause

Possible causes include:

- unhandled exception
- missing environment variable
- downstream dependency failure
- permission issue
- invalid event shape

### Investigation Steps

1. Capture request ID or correlation ID.
2. Check application logs.
3. Check Lambda or service error logs.
4. Check recent deployments.
5. Confirm required configuration exists.
6. Confirm dependency access.

### Fix / Resolution

Update once the real cause is known.

### Verification

- repeat request
- confirm expected status code
- confirm logs show successful flow
- confirm no related alarm remains active

### Related Logs / Metrics / Alarms

Add references here.

### Follow-Up

Add follow-up if needed.

## Issue: Example - Infrastructure Deployment Fails

### Symptom

Deployment or stack update fails.

### Affected Environment

Example: dev / QA / prod.

### Affected Component

Example: CloudFormation stack, pipeline, deployment script.

### Likely Cause

Possible causes include:

- invalid template
- missing parameter
- permission issue
- resource conflict
- service quota
- dependency not available

### Investigation Steps

1. Inspect deployment logs.
2. Inspect stack events.
3. Validate template.
4. Confirm parameters.
5. Confirm deployment role permissions.
6. Confirm target account and region.

### Fix / Resolution

Update once the real cause is known.

### Verification

- deployment succeeds
- stack reaches expected state
- resources exist and are configured correctly
- smoke test passes if applicable

### Related Logs / Metrics / Alarms

Add references here.

### Follow-Up

Add follow-up if needed.

## Recording Known Gaps

If troubleshooting reveals a known gap, update:

- `docs/state-editable/known-gaps.md`

Examples:

- missing alarm
- missing log field
- missing test coverage
- missing setup instruction
- fragile configuration
- repeated manual workaround

## Evidence

Troubleshooting evidence may include:

- log excerpts
- screenshots
- command output
- API responses
- deployment output
- alarm state
- metric graph
- manual test notes

Follow:

- `docs/operating-model/evidence-standard.md`

## Agent Instructions

Agents troubleshooting issues must:

- inspect relevant logs and docs before guessing
- record assumptions clearly
- avoid unsafe production changes
- update this file when repeatable troubleshooting knowledge is discovered
- update known gaps where troubleshooting reveals missing controls
- record evidence in the relevant task file

## Human Contributor Instructions

Human contributors should update this file when:

- an issue repeats
- a fix is discovered
- a confusing symptom is explained
- a known operational workaround is identified
- logs, metrics, or alarms change
- support procedures change

## Related Documents

- `README.md`
- `AGENTS.md`
- `docs/reference-editable/setup.md`
- `docs/reference-editable/how-to-build.md`
- `docs/reference-editable/telemetry.md`
- `docs/reference-editable/faq.md`
- `docs/policy/logging-policy.md`
- `docs/policy/testing-policy.md`
- `docs/operating-model/evidence-standard.md`
- `docs/state-editable/known-gaps.md`
