# Domain Rules Template

## Purpose

Use this template to create or refresh `docs/state-editable/domain-rules.md` for a project.

This template helps contributors and agents capture business rules, validation rules, state transitions, data integrity expectations, and important domain behavior in a consistent way.

Do not leave unused template sections in the final document unless they are useful placeholders.

---

# Domain Rules

## Document Status

- Status:
- Last reviewed:
- Reviewed by:
- Applies to environments:
- Known gaps:

## Domain Summary

Describe the business domain in plain language.

Include:

- what business problem the system solves
- who uses the system
- major entities
- major flows
- rules that must be protected
- known assumptions

## Core Domain Concepts

| Concept | Meaning | Notes |
|---|---|---|
|  |  |  |

## Domain Entities

Use this section to document each major entity.

---

## Entity: <Entity Name>

### Description

Describe the entity.

### Key Fields

| Field | Meaning | Required | Notes |
|---|---|---|---|
|  |  |  |  |

### Rules

List rules for this entity.

- 
- 
- 

### Valid States

| State | Meaning | Allowed Operations |
|---|---|---|
|  |  |  |

### Invalid States / Behaviors

List behaviors that must be rejected.

- 

### Known Gaps

- 

---

## Business Flows

Use this section to document important flows.

---

## Flow: <Flow Name>

### Purpose

Describe the flow.

### Preconditions

List what must be true before the flow can begin.

- 

### Inputs

| Input | Required | Notes |
|---|---|---|
|  |  |  |

### Success Outcome

Describe what must happen when the flow succeeds.

- 

### Failure Conditions

Describe what should cause the flow to fail.

| Failure Condition | Expected Result | Notes |
|---|---|---|
|  |  |  |

### Side Effects

List side effects.

Examples:

- record created
- balance updated
- event emitted
- transaction history created
- log emitted
- metric emitted

### Audit / History Requirements

Document whether this flow must be auditable.

- 

### Known Gaps

- 

---

## Validation Rules

Document validation rules that apply across the domain.

Examples:

- required fields
- ID format
- positive amounts
- allowed statuses
- duplicate handling
- invalid state transitions
- required references
- date/time expectations

| Rule | Applies To | Expected Behavior |
|---|---|---|
|  |  |  |

## State Transition Rules

Document valid state transitions.

| Entity | From State | To State | Allowed? | Notes |
|---|---|---|---|---|
|  |  |  |  |  |

## Idempotency and Duplicate Handling

Document how duplicate operations should be handled.

Examples:

- duplicate request
- duplicate transaction reference
- repeated assignment
- retried API call
- network retry after unknown outcome

| Scenario | Expected Behavior | Notes |
|---|---|---|
|  |  |  |

## Error and Failure Rules

Document domain-level error behavior.

| Scenario | Expected Status / Outcome | Notes |
|---|---|---|
| Invalid input | 400 |  |
| Unauthenticated | 401 |  |
| Unauthorized | 403 |  |
| Not found | 404 |  |
| Conflict | 409 |  |
| Unexpected failure | 500 |  |

## Data Integrity Rules

Document rules that protect correctness.

Examples:

- balances must remain consistent
- failed operations must not update state incorrectly
- transaction records must match balance changes
- duplicate writes must be prevented where required
- partial failures must not leave inconsistent state

- 

## Security and Access Rules

Document business-level access rules.

Examples:

- who can create resources
- who can view resources
- who can update resources
- role-based restrictions
- operator-specific access
- admin-only actions

| Actor / Role | Allowed Actions | Restricted Actions |
|---|---|---|
|  |  |  |

## Audit Rules

Document what must be auditable.

Examples:

- payment events
- top-ups
- assignment changes
- blocked operations
- admin actions
- security-sensitive changes

| Event | Audit Required | Notes |
|---|---|---|
|  |  |  |

## Examples and Schemas

List examples and schemas that must align with these rules.

- request examples
- response examples
- error examples
- JSON schemas
- Postman examples
- QA flow examples

## Known Domain Gaps

List gaps.

| Gap | Impact | Follow-Up |
|---|---|---|
|  |  |  |

## Review Checklist

Before finalizing domain rules, confirm:

- [ ] major entities are documented
- [ ] major flows are documented
- [ ] validation rules are clear
- [ ] state transitions are clear
- [ ] duplicate handling is defined
- [ ] failure behavior is defined
- [ ] access rules are documented
- [ ] known gaps are captured
- [ ] examples and schemas are aligned or marked for update
