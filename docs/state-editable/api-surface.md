# API Surface

## Purpose

This document describes the API surface for the project.

This file is part of `docs/state-editable/`, which means it represents living project truth. It must be updated whenever endpoints, request payloads, response payloads, headers, authentication requirements, examples, schemas, or API behavior changes.

The purpose of this document is to help contributors, agents, testers, and integrators understand how the API currently behaves and how it is expected to evolve.

## Document Status

> Update this section for the project.

- Status: Draft
- Last reviewed:
- Reviewed by:
- Applies to environments:
- Known gaps:

## API Summary

> Fill this section in for the project.

Describe the API in plain language.

Include:

- what the API does
- who or what consumes it
- what business capabilities it exposes
- current implementation status
- target API direction
- known gaps or temporary behavior

Example:

This API supports cashless payment operations such as wallet creation, card creation, card assignment, wallet/card top-up, and fare payment. It may currently be exposed through API Gateway and backed by Lambda functions and DynamoDB. The current API surface may be functional but still require stronger validation, authorization, consistent error handling, schemas, and production-ready examples.

## API Environments

Document the API environments.

| Environment | Base URL | Status | Notes |
|---|---|---|---|
| Dev |  |  |  |
| QA |  |  |  |
| Prod |  |  |  |

Do not include secrets or sensitive API keys in this file.

## Authentication and Authorization

Describe how the API is currently protected.

Examples:

- no authentication
- API key
- JWT
- IAM
- custom authorizer
- role-based authorization
- temporary development-only access

| Environment | Auth Method | Required Headers | Notes |
|---|---|---|---|
| Dev |  |  |  |
| QA |  |  |  |
| Prod |  |  |  |

If role-based authorization is not implemented yet, state that clearly and link to known gaps.

## Common Headers

Document common headers.

| Header | Required | Purpose | Example |
|---|---|---|---|
| `Content-Type` | Yes | Request content type | `application/json` |
| `x-api-key` | Maybe | API key where used | `<redacted>` |
| `Authorization` | Maybe | Token where used | `Bearer <token>` |
| `X-Correlation-Id` | Recommended | Request tracing | `<uuid>` |

Use placeholders only. Do not include real credentials.

## Common Response Standards

Document response conventions.

Include:

- success response shape
- error response shape
- status code usage
- correlation ID usage
- validation error shape
- pagination shape if applicable

### Example Success Response

```json
{
  "success": true,
  "data": {},
  "message": "Operation completed successfully"
}
```

### Example Error Response

```json
{
  "success": false,
  "error": {
    "code": "VALIDATION_ERROR",
    "message": "The request is invalid"
  }
}
```

Update examples to match the real API.

## Status Code Guidance

Document expected status code behavior.

| Status Code | Meaning | Example |
|---:|---|---|
| 200 | Successful request | Successful read or operation |
| 201 | Resource created | Wallet or card created |
| 400 | Invalid request | Missing or invalid input |
| 401 | Unauthenticated | Missing or invalid token |
| 403 | Unauthorized | Authenticated but not allowed |
| 404 | Not found | Resource does not exist |
| 409 | Conflict | Duplicate or invalid state transition |
| 500 | Server error | Unexpected failure |

Update this table to match actual project behavior.

## Endpoint Inventory

Document all endpoints here.

| Method | Path | Purpose | Current Status | Target Status | Notes |
|---|---|---|---|---|
| POST | `/wallets` | Create wallet |  |  |  |
| POST | `/cards` | Create card |  |  |  |
| POST | `/cards/assign` | Assign card |  |  |  |
| POST | `/wallets/top-up` | Top up wallet |  |  |  |
| POST | `/cards/top-up` | Top up card |  |  |  |
| POST | `/fares/pay` | Pay fare |  |  |  |

Update paths to match actual implementation.

## Endpoint Detail Template

Use this template for each endpoint.

```md
## Endpoint: <METHOD> <PATH>

### Purpose

### Current Status

### Target Status

### Authentication / Authorization

### Required Headers

### Request Body

### Request Example

### Success Response

### Error Responses

### Business Rules

### Validation Rules

### Side Effects

### Logs / Metrics

### Known Gaps

### Test Evidence
```

## Endpoint: POST /wallets

### Purpose

Creates a wallet.

### Current Status

> Update this section.

### Target Status

> Update this section.

### Authentication / Authorization

> Update this section.

### Required Headers

| Header | Required | Notes |
|---|---|---|
| `Content-Type` | Yes | `application/json` |

### Request Body

```json
{
  "userId": "<user-id>"
}
```

### Request Example

```bash
curl -X POST "<base-url>/wallets" \
  -H "Content-Type: application/json" \
  -d '{"userId":"example-user-id"}'
```

### Success Response

```json
{
  "success": true,
  "data": {
    "walletId": "<wallet-id>"
  }
}
```

### Error Responses

Document expected 400, 401, 403, 409, and 500 behavior where relevant.

### Business Rules

> Link to `docs/state-editable/domain-rules.md`.

### Validation Rules

> Update this section.

### Side Effects

> Update this section.

### Logs / Metrics

> Update this section.

### Known Gaps

> Update this section.

### Test Evidence

> Update this section.

## Endpoint: POST /cards

### Purpose

Creates a card.

### Current Status

> Update this section.

### Target Status

> Update this section.

### Request Body

```json
{
  "cardNumber": "<card-number>",
  "userId": "<user-id>"
}
```

### Known Gaps

> Update this section.

## Endpoint: POST /cards/assign

### Purpose

Assigns a card to a user or wallet.

### Current Status

> Update this section.

### Target Status

> Update this section.

### Request Body

```json
{
  "cardId": "<card-id>",
  "walletId": "<wallet-id>",
  "userId": "<user-id>"
}
```

### Known Gaps

> Update this section.

## Endpoint: POST /wallets/top-up

### Purpose

Tops up a wallet.

### Current Status

> Update this section.

### Target Status

> Update this section.

### Request Body

```json
{
  "walletId": "<wallet-id>",
  "amount": 100.00
}
```

### Known Gaps

> Update this section.

## Endpoint: POST /cards/top-up

### Purpose

Tops up a card.

### Current Status

> Update this section.

### Target Status

> Update this section.

### Request Body

```json
{
  "cardId": "<card-id>",
  "amount": 100.00
}
```

### Known Gaps

> Update this section.

## Endpoint: POST /fares/pay

### Purpose

Pays a fare using a wallet, card, or supported payment method.

### Current Status

> Update this section.

### Target Status

> Update this section.

### Request Body

```json
{
  "walletId": "<wallet-id>",
  "cardId": "<card-id>",
  "amount": 20.00,
  "fareReference": "<fare-reference>"
}
```

### Known Gaps

> Update this section.

## Validation Standards

Document API validation rules.

Examples:

- required fields must be present
- amount must be positive
- IDs must use expected format
- duplicate operations must be handled safely
- invalid state transitions must be rejected
- request payloads must not silently accept unknown critical fields if that creates risk

Detailed business rules should live in:

- `docs/state-editable/domain-rules.md`

## Error Handling Standards

Document expected error behavior.

Include:

- validation errors
- authentication errors
- authorization errors
- not found errors
- conflicts
- downstream failures
- unexpected server errors

API errors should be consistent and easy to troubleshoot.

## Versioning and Compatibility

Document versioning strategy.

Examples:

- no versioning yet
- `/v1`
- `/v2`
- separate API Gateway stages
- parallel endpoints during migration
- deprecated routes retained temporarily

If old and new API versions coexist, document the migration path.

## Examples and Schemas

Examples and schemas must be kept current.

Document where examples and schemas are stored.

Examples:

- Postman collections
- OpenAPI files
- JSON schema files
- request examples in this document
- QA test examples
- integration examples

Stale examples are not acceptable because they mislead contributors, testers, agents, and integrators.

## Known API Gaps

List known API gaps or link to:

- `docs/state-editable/known-gaps.md`

Examples:

- missing role-based authorization
- missing validation
- inconsistent error shape
- missing get-wallet-by-user-id endpoint
- incomplete response schemas
- outdated Postman collection
- no Route 53 custom domain
- examples not yet verified

## API Test Evidence

Document useful API test evidence.

Examples:

- Postman collection results
- curl command output
- automated integration tests
- QA screenshots
- logs
- API Gateway execution logs
- Lambda logs
- alarm or metric evidence

Refer to:

- `docs/operating-model/evidence-standard.md`

## Agent Instructions

Agents working with this file must:

- update this file when endpoints change
- keep examples and schemas current
- avoid inventing endpoint behavior without verification
- distinguish current API behavior from target API behavior
- record known gaps when behavior is incomplete
- update task evidence when API behavior is verified

## Human Contributor Instructions

Human contributors should update this file when:

- endpoints are added or removed
- paths change
- request or response shapes change
- auth requirements change
- error handling changes
- examples or schemas change
- API versions are introduced
- QA or integration guidance changes

## Related Documents

- `README.md`
- `AGENTS.md`
- `docs/state-editable/architecture.md`
- `docs/state-editable/current-implementation.md`
- `docs/state-editable/target-architecture.md`
- `docs/state-editable/domain-rules.md`
- `docs/state-editable/known-gaps.md`
- `docs/reference-editable/faq.md`
- `docs/policy/testing-policy.md`
- `docs/policy/production-ready-criteria.md`
