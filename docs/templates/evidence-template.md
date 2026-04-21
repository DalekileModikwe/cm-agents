# Evidence Template

## Purpose

Use this template when recording evidence for task completion, verification, deployment, testing, infrastructure validation, or production-readiness review.

Evidence should prove the result, not merely describe the effort.

This template can be used inside a task file, copied into `work-editable/active/`, or attached to a completion note.

---

# Evidence: <Short Evidence Title>

## Metadata

- Date:
- Recorded By:
- Related Task:
- Related Component:
- Environment:
- Evidence Type:
- Status: Passed / Failed / Partial / Not Run / Blocked

## Summary

Briefly describe what this evidence proves.

Example:

This evidence confirms that the create wallet endpoint returns a successful response for a valid request in the dev environment.

## What Was Verified

List what was checked.

- 
- 
- 

## What Was Not Verified

List anything that was intentionally not checked.

- 

If something was not verified, explain why.

## Verification Method

Describe how verification was performed.

Examples:

- automated unit test
- integration test
- API request
- manual QA test
- infrastructure validation
- deployment check
- log review
- metric or alarm check
- screenshot review

## Commands / Steps Run

Record the commands or manual steps used.

```bash
# Command or step goes here
```

## Expected Result

Describe the expected outcome.

- 

## Actual Result

Describe the actual outcome.

- 

## Output / Screenshot / Reference

Paste safe output or link to evidence.

```text
Output goes here
```

Do not include secrets, tokens, credentials, or sensitive production data.

## Logs / Metrics / Alarms

If relevant, include references to:

- log group
- log stream
- correlation ID
- request ID
- metric
- alarm
- dashboard
- notification

| Item | Reference / Value | Notes |
|---|---|---|
| Log Group |  |  |
| Correlation ID |  |  |
| Metric |  |  |
| Alarm |  |  |

## API Evidence

If this evidence relates to an API, include:

### Request

```http
METHOD /path
Headers:
Body:
```

### Response

```json
{
}
```

### Status Code

- Expected:
- Actual:

## Infrastructure Evidence

If this evidence relates to infrastructure, include:

- stack name
- deployment ID
- resource name
- template validation result
- stack event result
- output value
- smoke test result

| Item | Value | Notes |
|---|---|---|
| Stack |  |  |
| Resource |  |  |
| Output |  |  |

## Test Evidence

If this evidence relates to tests, include:

- test command
- test suite
- number of tests passed
- number of tests failed
- coverage result if applicable
- failure details if any

```text
Test output goes here
```

## Failure Evidence

If the evidence proves a failure path, include:

- failure condition tested
- expected failure response
- actual failure response
- logs generated
- whether alerting was triggered where relevant

## Evidence Assessment

Choose one:

- Evidence fully supports completion
- Evidence partially supports completion
- Evidence does not support completion
- Evidence shows failure
- Evidence is blocked

## Risks / Gaps Found

List any risks, gaps, or follow-up discovered during verification.

- 

If durable, update:

- `docs/state-editable/known-gaps.md`

## Follow-Up Required

List follow-up work.

- [ ] 
- [ ] 

## Final Notes

Add any additional notes needed by a reviewer.

## Evidence Checklist

Before accepting this evidence, confirm:

- [ ] evidence maps to the task definition of done
- [ ] evidence is specific
- [ ] commands or steps are recorded
- [ ] expected and actual results are clear
- [ ] skipped verification is explained
- [ ] sensitive data is not exposed
- [ ] follow-up gaps are recorded
