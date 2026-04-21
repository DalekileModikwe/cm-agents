# Decision Log Entry Template

## Purpose

Use this template when adding a new decision entry to:

- `docs/state-editable/decision-log.md`

This template helps contributors and agents preserve the reasoning behind important technical, architectural, operational, policy, cost, or product decisions.

Decision entries should explain why a decision was made, not only what was decided.

---

# Decision: <Short Decision Title>

## Metadata

- Date:
- Status: Proposed / Accepted / Rejected / Superseded / Deprecated / Temporary / Under Review
- Owner / Contributor:
- Reviewer / Approver:
- Related Task:
- Related Files:
- Related Gap:
- Related Policy:
- Related Environment(s):

## Context

Describe the situation that led to this decision.

Include:

- what problem needed to be solved
- what triggered the decision
- what current-state limitation exists
- what target-state direction matters
- what constraints affected the decision
- what risks or trade-offs were present

## Decision

State the decision clearly.

Example:

The project will use focused Lambda functions per major domain capability instead of keeping all endpoint logic in one broad Lambda function.

## Reasoning

Explain why this decision was chosen.

Include:

- technical reasoning
- business reasoning
- operational reasoning
- cost reasoning
- maintainability reasoning
- security or risk reasoning where relevant

## Alternatives Considered

List alternatives and why they were not chosen.

| Alternative | Reason Not Chosen |
|---|---|
|  |  |

## Trade-Offs

Describe what is gained and what is sacrificed.

Examples:

- improved maintainability but more deployment units
- lower cost but less built-in resilience
- faster delivery but more follow-up hardening
- stronger security but more integration complexity

## Impact

Describe what this decision affects.

Possible areas:

- architecture
- API contracts
- infrastructure
- configuration
- deployment
- testing
- logging and telemetry
- documentation
- cost
- security
- contributor workflow

## Risks

List risks created or accepted by this decision.

| Risk | Impact | Mitigation |
|---|---|---|
|  |  |  |

## Implementation Notes

Describe how this decision should be implemented.

Include:

- expected files or folders
- migration approach
- rollout notes
- compatibility notes
- testing expectations
- documentation updates needed

## Follow-Up

List follow-up work required.

- [ ] 
- [ ] 
- [ ] 

If follow-up work is significant, create tasks under `tasks-editable/backlog/`.

## Review Date

Set a review date if the decision is temporary, uncertain, or high-risk.

- Review date:
- Review trigger:

Examples of review triggers:

- before production release
- after QA sign-off
- after cost review
- after security review
- after migration completes

## Evidence / References

Add evidence or references.

Examples:

- task link
- pull request
- test output
- deployment evidence
- cost estimate
- architecture diagram
- stakeholder decision note

## Supersession Notes

If this decision replaces or supersedes another decision, record it here.

- Supersedes:
- Superseded by:
- Date superseded:
- Reason:

## Final Checklist

Before adding this decision to the decision log, confirm:

- [ ] decision is meaningful enough to preserve
- [ ] reasoning is clear
- [ ] alternatives were considered
- [ ] trade-offs are explicit
- [ ] risks are documented
- [ ] follow-up work is captured
- [ ] related state docs are updated if needed
