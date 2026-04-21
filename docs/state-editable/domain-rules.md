# Domain Rules

## Purpose

This document captures the business rules, domain assumptions, validation expectations, and behavioral rules for this project.

This file is part of `docs/state-editable/`, which means it represents living project truth. It must be updated whenever business rules are added, changed, clarified, or discovered.

The purpose of this document is to prevent business logic from being hidden only inside code, task notes, chat history, or agent context.

## Document Status

> Update this section for the project.

- Status: Draft
- Last reviewed:
- Reviewed by:
- Applies to environments:
- Known gaps:

## Domain Summary

> Fill this section in for the project.

Describe the domain in plain language.

Include:

- what business problem the system solves
- who uses the system
- what entities exist
- what flows matter most
- what rules must be protected
- what assumptions currently exist

Example:

This project supports cashless payment operations for transport-related fare payments. It may include wallets, cards, users, operators, top-ups, assignments, and fare payment flows. The domain rules define how those entities should behave and what constraints must be enforced before the system can be considered mature or production-ready.

## Core Domain Concepts

Document the main business concepts.

| Concept | Meaning | Notes |
|---|---|---|
| Wallet |  |  |
| Card |  |  |
| User |  |  |
| Transport Operator |  |  |
| Fare |  |  |
| Top-Up |  |  |
| Assignment |  |  |
| Transaction |  |  |

## Domain Entities

Document each major entity and its expected behavior.

## Entity: Wallet

### Description

A wallet represents a stored-value or account-like balance container associated with a user, customer, operator, or other domain actor.

### Key Fields

| Field | Meaning | Required | Notes |
|---|---|---|---|
| `walletId` | Unique wallet identifier | Yes |  |
| `userId` | Associated user identifier | Maybe |  |
| `balance` | Current wallet balance | Yes |  |
| `status` | Wallet state | Yes |  |

### Rules

Document wallet rules here.

Examples:

- a wallet must have a unique identifier
- a wallet balance must not become negative unless explicitly allowed
- a wallet must belong to a valid actor
- top-ups must increase wallet balance
- fare payments must reduce wallet balance
- wallet status must control whether operations are allowed

### Known Gaps

- 

## Entity: Card

### Description

A card represents a payment, access, or fare instrument that can be created, assigned, topped up, or used for fare payment depending on the project design.

### Key Fields

| Field | Meaning | Required | Notes |
|---|---|---|---|
| `cardId` | Unique card identifier | Yes |  |
| `cardNumber` | Card number or external card reference | Maybe |  |
| `walletId` | Associated wallet identifier | Maybe |  |
| `userId` | Associated user identifier | Maybe |  |
| `status` | Card state | Yes |  |
| `balance` | Card balance if card holds value | Maybe |  |

### Rules

Document card rules here.

Examples:

- a card must have a unique identifier
- a card may require assignment before use
- a card may not be assignable to multiple wallets unless explicitly allowed
- a blocked card must not be used for fare payment
- card top-up behavior must be clearly defined

### Known Gaps

- 

## Entity: Assignment

### Description

Assignment links a card to a user, wallet, operator, or other valid domain actor.

### Rules

Examples:

- a card must exist before it can be assigned
- a wallet or user must exist before assignment
- duplicate assignment must be handled safely
- reassignment rules must be explicit
- assignment must be auditable where required

### Known Gaps

- 

## Entity: Top-Up

### Description

A top-up increases the balance of a wallet or card.

### Rules

Examples:

- top-up amount must be positive
- top-up target must exist
- top-up target must be active
- duplicate top-up handling must be defined
- top-up must produce a transaction record where applicable
- failed top-up must not update balance
- top-up source or payment reference must be captured where required

### Known Gaps

- 

## Entity: Fare Payment

### Description

A fare payment deducts value from a wallet, card, or supported payment method in exchange for transport fare usage.

### Rules

Examples:

- fare amount must be positive
- payment source must exist
- payment source must have sufficient balance where applicable
- blocked or inactive cards must not pay fares
- failed fare payment must not deduct value
- duplicate fare payment behavior must be defined
- payment must produce a transaction record where applicable
- operator, route, trip, or fare reference must be captured where required

### Known Gaps

- 

## Business Flows

Document the expected behavior of important business flows.

## Flow: Create Wallet

### Purpose

Creates a wallet for a valid actor.

### Preconditions

- actor exists or can be referenced safely
- wallet does not already exist where uniqueness is required

### Success Outcome

- wallet is created
- wallet is stored
- response includes wallet identifier
- relevant logs or events are emitted

### Failure Conditions

- missing required actor identifier
- duplicate wallet conflict
- invalid request payload
- storage failure

### Known Gaps

- 

## Flow: Create Card

### Purpose

Creates a card record.

### Preconditions

- card identifier or card details are valid
- duplicate card handling is defined

### Success Outcome

- card is created
- card status is initialized
- response includes card identifier

### Failure Conditions

- invalid card details
- duplicate card
- storage failure

### Known Gaps

- 

## Flow: Assign Card

### Purpose

Associates a card with a valid actor, such as a wallet or user.

### Preconditions

- card exists
- target actor exists
- assignment is allowed

### Success Outcome

- assignment is stored
- card status or linkage is updated
- assignment is auditable where required

### Failure Conditions

- card not found
- wallet/user not found
- card already assigned
- invalid assignment state

### Known Gaps

- 

## Flow: Top Up Wallet

### Purpose

Adds value to a wallet.

### Preconditions

- wallet exists
- wallet is active
- amount is valid
- top-up reference is valid where required

### Success Outcome

- wallet balance increases
- transaction record is created where applicable
- logs/metrics are emitted

### Failure Conditions

- wallet not found
- wallet inactive or blocked
- invalid amount
- duplicate top-up
- storage failure

### Known Gaps

- 

## Flow: Top Up Card

### Purpose

Adds value to a card, where card-level value is supported.

### Preconditions

- card exists
- card is active
- amount is valid
- top-up reference is valid where required

### Success Outcome

- card balance increases
- transaction record is created where applicable
- logs/metrics are emitted

### Failure Conditions

- card not found
- card inactive or blocked
- invalid amount
- duplicate top-up
- storage failure

### Known Gaps

- 

## Flow: Pay Fare

### Purpose

Deducts fare value from a valid payment source.

### Preconditions

- payment source exists
- payment source is active
- amount is valid
- balance is sufficient where applicable
- fare reference is valid where required

### Success Outcome

- fare amount is deducted
- transaction record is created
- response confirms payment
- logs/metrics are emitted

### Failure Conditions

- payment source not found
- insufficient balance
- blocked card or wallet
- invalid fare amount
- duplicate fare reference
- downstream failure
- storage failure

### Known Gaps

- 

## Validation Rules

Document validation rules that apply across the domain.

Examples:

- required fields must be present
- IDs must use expected format
- amount must be positive
- balance must not go below allowed threshold
- state transitions must be valid
- duplicate operations must be handled safely
- invalid requests must return clear errors
- unknown critical fields must not create unsafe behavior

## State Rules

Document valid statuses and transitions.

Example:

| Entity | Status | Meaning | Allowed Operations |
|---|---|---|---|
| Wallet | Active | Wallet can be used | Top-up, pay fare |
| Wallet | Blocked | Wallet cannot be used | None or limited admin actions |
| Card | Active | Card can be used | Assign, top-up, pay fare |
| Card | Blocked | Card cannot be used | None or limited admin actions |

## Idempotency and Duplicate Handling

Document how duplicate requests should be handled.

Examples:

- duplicate top-up reference
- duplicate fare payment
- repeated assignment request
- retried API call
- network retry after unknown outcome

Rules should define whether the system should:

- return previous result
- reject as duplicate
- create a new record
- require idempotency key
- require transaction reference

## Error and Failure Rules

Document domain-level failure behavior.

Examples:

- invalid request should return 400
- unauthorized request should return 401 or 403
- missing entity should return 404
- invalid state transition should return 409
- unexpected system failure should return 500
- failed payment must not update balance
- failed write must not return success

## Audit and History Rules

Document what must be auditable.

Examples:

- top-up events
- fare payment events
- card assignment
- balance changes
- failed critical operations
- admin or operator actions
- security-sensitive actions

## Security and Access Rules

Document business-level access rules.

Examples:

- users may only access their own wallet
- operators may only access their assigned transport data
- admin roles may perform support actions
- role-based access must be enforced for sensitive operations
- API key alone may be temporary and not target-state access control

## Data Integrity Rules

Document rules that protect data correctness.

Examples:

- balances must be updated consistently
- transaction records must match balance changes
- references must be unique where required
- invalid writes must be rejected
- partial failure must not leave inconsistent state
- record updates must be traceable where required

## Known Domain Gaps

List known gaps or link to:

- `docs/state-editable/known-gaps.md`

Examples:

- idempotency rules not finalized
- duplicate handling not implemented
- role-based access not implemented
- transaction history model incomplete
- get-wallet-by-user-id behavior not implemented
- schemas incomplete
- validation not fully enforced

## Examples and Schemas

Domain examples and schemas must be kept current.

Document or link to:

- example wallet payloads
- example card payloads
- example top-up payloads
- example fare payment payloads
- response examples
- error examples
- JSON schemas
- Postman examples

Stale examples and schemas can cause incorrect implementation and testing.

## Agent Instructions

Agents working with this file must:

- treat this file as authoritative domain context
- update it when business rules are discovered or changed
- avoid inventing critical business rules without clarification
- raise gaps when code behavior and domain rules conflict
- update known gaps when rules are missing or incomplete
- ensure API and implementation changes do not contradict domain rules

## Human Contributor Instructions

Human contributors should update this file when:

- business rules change
- validation rules are clarified
- entity behavior changes
- edge cases are discovered
- QA or production reveals domain ambiguity
- endpoint behavior changes business meaning
- new flows are introduced

## Related Documents

- `README.md`
- `AGENTS.md`
- `docs/state-editable/architecture.md`
- `docs/state-editable/current-implementation.md`
- `docs/state-editable/target-architecture.md`
- `docs/state-editable/api-surface.md`
- `docs/state-editable/known-gaps.md`
- `docs/policy/testing-policy.md`
- `docs/policy/production-ready-criteria.md`
