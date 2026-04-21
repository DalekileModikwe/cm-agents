# Policy Change Template

## Purpose

Use this template when proposing or documenting a change to repository policy.

Policy changes may affect:

- `docs/policy/`
- `docs/operating-model/`
- `AGENTS.md`
- agent behavior
- human contributor behavior
- review standards
- testing standards
- production-readiness standards

This template should be used when a policy change is material, meaning it changes contributor expectations or repository standards.

For small wording clarifications or stale path fixes, a full proposal may not be required.

---

# Policy Change Proposal: <Short Title>

## Metadata

- Date:
- Status: Proposed / Accepted / Rejected / Superseded / Implemented
- Proposed By:
- Reviewer / Approver:
- Affected Policy:
- Related Task:
- Related Decision:
- Related Gap:
- Related Files:

## Problem

Describe the issue with the current policy.

Include:

- what is unclear
- what is missing
- what is outdated
- what is causing friction
- what risk exists if the policy is not changed
- whether the issue was discovered during a task, review, incident, or repeated contributor confusion

## Current Policy Behavior

Describe what the current policy says or implies.

Quote or summarize the relevant section where useful.

Do not paste excessive content. Reference the file and section.

## Proposed Change

Describe the proposed policy change.

Include:

- new rule
- changed rule
- removed rule
- clarified wording
- new section
- new example
- new required behavior

## Proposed Wording

Draft the exact wording that should be added or changed.

```md
<Proposed policy text goes here>
```

## Reasoning

Explain why this change is needed.

Include:

- how it improves safety
- how it improves clarity
- how it improves maintainability
- how it helps humans or agents work better
- how it prevents repeated mistakes
- how it aligns with repository goals

## Impact

Describe who or what this affects.

Possible affected areas:

- human contributors
- agents
- task templates
- testing expectations
- documentation expectations
- production-readiness review
- infrastructure work
- API work
- CI/CD or deployment behavior

## Risks

List risks introduced by the policy change.

| Risk | Impact | Mitigation |
|---|---|---|
|  |  |  |

## Alternatives Considered

List alternatives and why they were not chosen.

| Alternative | Reason Not Chosen |
|---|---|
|  |  |

## Backward Compatibility

Explain whether existing work, docs, tasks, or workflows need to change.

Questions to answer:

- does this invalidate existing tasks?
- do existing docs need updates?
- do templates need updates?
- does `AGENTS.md` need updates?
- do skills need updates?
- does the change require cleanup?

## Required Follow-Up

List follow-up actions.

- [ ] update affected policy file
- [ ] update `AGENTS.md` if needed
- [ ] update operating model docs if needed
- [ ] update templates if needed
- [ ] update known gaps or decision log if needed
- [ ] communicate change to contributors
- [ ] create follow-up task if needed

## Decision

Record the final decision.

- Decision: Accepted / Rejected / Deferred / Needs More Context
- Decided by:
- Date:
- Notes:

## Implementation Notes

If accepted, describe how it was implemented.

Include:

- files changed
- sections changed
- related docs updated
- follow-up tasks created
- evidence of update

## Final Checklist

Before considering the policy change complete, confirm:

- [ ] problem is clearly described
- [ ] proposed wording is clear
- [ ] impact is understood
- [ ] risks are documented
- [ ] related docs are updated if needed
- [ ] decision is recorded
- [ ] material change is reflected in `docs/state-editable/decision-log.md` if needed
