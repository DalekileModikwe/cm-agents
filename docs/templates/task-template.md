# Task Template

## Purpose

Use this template to create a task file under `tasks-editable/`.

Each meaningful piece of work should have a task file so humans and agents have enough context to execute, verify, and close the task safely.

A task file is the contract between requester, contributor, reviewer, and agent.

---

# Task: <Task Title>

## Status

- Status: Backlog / Active / Blocked / Done
- Created:
- Updated:
- Owner / Contributor:
- Reviewer:
- Related Epic / Project:
- Priority: Low / Medium / High / Critical

## Background / Context

Describe why this task exists.

Include:

- business reason
- technical reason
- current problem
- current behavior
- target behavior
- related history or decisions

This section MUST be filled in before meaningful work begins.

## Task Description

Describe exactly what must be done.

Be specific about:

- components to change
- behavior to add, change, or remove
- environments affected
- users or systems affected
- expected output

This section MUST be filled in before meaningful work begins.

## Delivery Posture

Choose the posture for this task.

- Cost posture: Cost-optimized / Balanced / Best-practice-first
- Complexity posture: Minimal change / Moderate refactor / Strategic refactor
- Risk posture: Conservative / Standard / Aggressive
- Delivery urgency: Low / Normal / Urgent / Critical

## Constraints

List constraints that affect execution.

Examples:

- must not break existing endpoints
- must preserve backward compatibility
- must avoid high-cost infrastructure
- must use existing deployment pattern
- must not expose secrets
- must work in dev before QA
- must not change production yet

## Required Reading

List required files.

Recommended baseline:

- `AGENTS.md`
- `docs/operating-model/agent-workflow.md`
- `docs/operating-model/task-lifecycle.md`
- `docs/policy/coding-policy.md`
- `docs/policy/testing-policy.md`
- `docs/policy/git-ready-policy.md`
- `docs/policy/cleanliness-policy.md`

Task-specific docs:

- 

## Affected Areas

List affected areas.

- Application:
- API:
- Infrastructure:
- Configuration:
- Data:
- Auth:
- Logging / Telemetry:
- Tests:
- Documentation:
- Examples / Schemas:

## Out of Scope

List what should NOT be done in this task.

- 

## Assumptions

List assumptions.

- 

If an assumption is critical, it should be clarified before work starts.

## Open Questions

List unresolved questions.

- 

If open questions block safe implementation, the task should remain blocked or clarification should be requested.

## Implementation Notes

Add guidance for implementation.

Include:

- preferred approach
- files likely to change
- patterns to reuse
- anti-patterns to avoid
- migration or compatibility notes

## Definition of Done

The task is complete when:

- [ ] 
- [ ] 
- [ ] 

Definition of Done MUST be specific, testable, and evidence-based.

Avoid vague criteria such as:

- "make it better"
- "fix issue"
- "clean up"
- "update code"

## Evidence Required

List evidence required to prove completion.

Examples:

- [ ] test output
- [ ] API response examples
- [ ] deployment output
- [ ] logs
- [ ] screenshots
- [ ] updated docs
- [ ] updated examples or schemas
- [ ] manual verification notes
- [ ] known gaps updated

Evidence MUST be provided before the task is marked done.

## Verification Plan

Describe how the task will be verified.

Examples:

- unit tests
- integration tests
- API tests
- infrastructure validation
- deployment smoke test
- log check
- alarm check
- manual QA flow

## Documentation Updates Required

List docs expected to be updated.

- [ ] `docs/state-editable/current-implementation.md`
- [ ] `docs/state-editable/target-architecture.md`
- [ ] `docs/state-editable/api-surface.md`
- [ ] `docs/state-editable/domain-rules.md`
- [ ] `docs/state-editable/known-gaps.md`
- [ ] `docs/state-editable/changelog.md`
- [ ] `docs/reference-editable/faq.md`
- [ ] `docs/reference-editable/troubleshooting.md`
- [ ] Other:

## Examples / Schemas to Update

List examples or schemas that may need review.

- [ ] request examples
- [ ] response examples
- [ ] error examples
- [ ] JSON schemas
- [ ] Postman collections
- [ ] diagrams
- [ ] QA guide examples

## Risks

List risks.

| Risk | Impact | Mitigation |
|---|---|---|
|  |  |  |

## Known Gaps

List known gaps introduced, discovered, or resolved by this task.

- 

If a gap is durable, update:

- `docs/state-editable/known-gaps.md`

## Work Notes

Use this section for task-local notes.

Do not store durable project truth only here. Durable truth should be promoted into `docs/state-editable/` or `docs/reference-editable/`.

## Completion Notes

Fill this in when the task is complete.

Include:

- what was changed
- what was verified
- what was not verified
- known gaps
- follow-up tasks
- evidence links or references

## Evidence

Paste or link evidence here.

Examples:

```text
Command:
Result:
Notes:
```

## Follow-Up Tasks

List follow-up tasks if needed.

- 

## Final Review Checklist

Before moving this task to `tasks-editable/done/`, confirm:

- [ ] Definition of Done satisfied
- [ ] Evidence recorded
- [ ] Required tests or validation completed
- [ ] Skipped checks explained
- [ ] State docs updated if needed
- [ ] Examples and schemas updated if affected
- [ ] Known gaps recorded
- [ ] Changelog updated if meaningful
- [ ] Change is Git-ready
- [ ] Temporary work promoted, archived, or removed
