# API Surface Template

## Purpose

Use this template to create or refresh `docs/state-editable/api-surface.md` for a project.

This template helps contributors and agents document API routes, contracts, request/response examples, validation behavior, authentication requirements, known gaps, and testing evidence in a consistent way.

Do not leave unused template sections in the final API surface document unless they are useful placeholders.

---

# API Surface

## Document Status

- Status:
- Last reviewed:
- Reviewed by:
- Applies to environments:
- Known gaps:

## API Summary

Describe the API in plain language.

Include:

- what the API does
- who or what consumes it
- business capabilities exposed
- current implementation status
- target API direction
- known temporary behavior
- known production-readiness gaps

## API Environments

| Environment | Base URL | Status | Notes |
|---|---|---|---|
| Dev |  |  |  |
| QA |  |  |  |
| Prod |  |  |  |

Do not include secrets, tokens, real API keys, or sensitive values in this document.

## API Versioning Strategy

Describe the versioning strategy.

Examples:

- no versioning yet
- `/v1`
- `/v2`
- API Gateway stages
- parallel endpoints during migration
- old endpoints retained temporarily
- deprecation timeline

## Authentication and Authorization

Describe current and target API access control.

| Environment | Auth Method | Required Headers | Notes |
|---|---|---|---|
| Dev |  |  |  |
| QA |  |  |  |
| Prod |  |  |  |

Include:

- API key usage
- JWT usage
- IAM usage
- custom authorizer usage
- role-based authorization expectations
- temporary access controls
- known security gaps

## Common Headers

| Header | Required | Purpose | Example |
|---|---|---|---|
| `Content-Type` | Yes | Request content type | `application/json` |
| `Authorization` | Maybe | Bearer token where used | `Bearer <token>` |
| `x-api-key` | Maybe | API key where used | `<redacted>` |
| `X-Correlation-Id` | Recommended | Request tracing | `<uuid>` |

Use placeholders only.

## Common Request Rules

Document rules that apply to most or all requests.

Examples:

- requests must be JSON
- required fields must be present
- IDs must use expected format
- amounts must be positive
- unsupported fields should be handled intentionally
- correlation IDs should be accepted or generated
- idempotency keys should be used where required

## Common Response Standards

Document the standard response shape.

### Success Response Shape

```json
{
  "success": true,
  "data": {},
  "message": "Operation completed successfully"
}
```

### Error Response Shape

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

| Status Code | Meaning | Example |
|---:|---|---|
| 200 | Successful request | Successful read or operation |
| 201 | Resource created | Wallet, card, or transaction created |
| 400 | Invalid request | Missing or invalid input |
| 401 | Unauthenticated | Missing or invalid token |
| 403 | Unauthorized | Authenticated but not allowed |
| 404 | Not found | Resource does not exist |
| 409 | Conflict | Duplicate or invalid state transition |
| 429 | Too many requests | Rate or throttle limit exceeded |
| 500 | Server error | Unexpected failure |

Update this table to match actual behavior.

## Endpoint Inventory

| Method | Path | Purpose | Current Status | Target Status | Notes |
|---|---|---|---|---|---|
|  |  |  |  |  |  |

## Endpoint Detail Template

Copy this section for each endpoint.

```md
## Endpoint: <METHOD> <PATH>

### Purpose

### Current Status

### Target Status

### Owner / Component

### Authentication / Authorization

### Required Headers

### Query Parameters

### Path Parameters

### Request Body

### Request Example

### Success Response

### Error Responses

### Status Codes

### Business Rules

### Validation Rules

### Side Effects

### Idempotency / Duplicate Handling

### Logs / Metrics / Traces

### Security Notes

### Known Gaps

### Test Evidence
```

---

## Endpoint: <METHOD> <PATH>

### Purpose

Describe what this endpoint does.

### Current Status

- Status:
- Environment(s):
- Implementation:
- Known limitations:

### Target Status

Describe expected target behavior.

### Owner / Component

- API layer:
- Compute layer:
- Data layer:
- Related function/service:

### Authentication / Authorization

Describe access requirements.

- Auth required:
- Roles allowed:
- API key required:
- Token required:
- Notes:

### Required Headers

| Header | Required | Notes |
|---|---|---|
|  |  |  |

### Query Parameters

| Parameter | Required | Type | Notes |
|---|---|---|---|
|  |  |  |  |

### Path Parameters

| Parameter | Required | Type | Notes |
|---|---|---|---|
|  |  |  |  |

### Request Body

```json
{
}
```

### Request Example

```bash
curl -X <METHOD> "<base-url>/<path>" \
  -H "Content-Type: application/json" \
  -d '{}'
```

### Success Response

```json
{
}
```

### Error Responses

Document expected error responses.

#### 400 Bad Request

```json
{
  "success": false,
  "error": {
    "code": "VALIDATION_ERROR",
    "message": "The request is invalid"
  }
}
```

#### 401 Unauthorized

```json
{
  "success": false,
  "error": {
    "code": "UNAUTHENTICATED",
    "message": "Authentication is required"
  }
}
```

#### 403 Forbidden

```json
{
  "success": false,
  "error": {
    "code": "FORBIDDEN",
    "message": "You are not allowed to perform this action"
  }
}
```

#### 404 Not Found

```json
{
  "success": false,
  "error": {
    "code": "NOT_FOUND",
    "message": "The requested resource was not found"
  }
}
```

#### 409 Conflict

```json
{
  "success": false,
  "error": {
    "code": "CONFLICT",
    "message": "The request conflicts with the current state"
  }
}
```

#### 500 Internal Server Error

```json
{
  "success": false,
  "error": {
    "code": "INTERNAL_ERROR",
    "message": "An unexpected error occurred"
  }
}
```

### Status Codes

| Status Code | Scenario | Notes |
|---:|---|---|
|  |  |  |

### Business Rules

List or link business rules.

Related file:

- `docs/state-editable/domain-rules.md`

### Validation Rules

List validation rules.

- 
- 

### Side Effects

List side effects.

Examples:

- record created
- record updated
- balance changed
- transaction record created
- event emitted
- metric emitted
- external system called

### Idempotency / Duplicate Handling

Document how duplicate requests are handled.

Examples:

- idempotency key required
- duplicate reference rejected
- previous result returned
- duplicate creates conflict
- behavior not yet defined

### Logs / Metrics / Traces

Document expected observability.

Examples:

- request received log
- validation failure log
- success metric
- failure metric
- correlation ID
- alarm triggered by repeated failures

### Security Notes

Document security considerations.

Examples:

- sensitive fields not logged
- role restriction required
- API key temporary only
- token validation required
- production behavior differs from dev

### Known Gaps

List known gaps.

Examples:

- validation incomplete
- auth not implemented
- example not verified
- schema missing
- error shape inconsistent
- tests missing
- logs missing

### Test Evidence

Add or link evidence.

Examples:

- Postman result
- curl response
- automated test output
- logs
- screenshots
- QA notes

## API Examples

Add reusable examples here.

### Example: Successful Request

```bash
curl -X POST "<base-url>/<path>" \
  -H "Content-Type: application/json" \
  -d '{}'
```

### Example: Validation Failure

```bash
curl -X POST "<base-url>/<path>" \
  -H "Content-Type: application/json" \
  -d '{}'
```

## Schemas

Document or link schemas.

| Schema | Location | Status | Notes |
|---|---|---|---|
|  |  |  |  |

Schemas may include:

- request JSON schema
- response JSON schema
- event schema
- error schema
- OpenAPI specification
- Postman collection

## API Testing Guidance

Document how to test the API.

Include:

- base URL
- required environment
- required headers
- auth setup
- sample requests
- expected status codes
- expected logs
- expected metrics
- known test data

## API Known Gaps

List known gaps or link to:

- `docs/state-editable/known-gaps.md`

| Gap | Impact | Follow-Up |
|---|---|---|
|  |  |  |

## Review Checklist

Before finalizing this API surface document, confirm:

- [ ] endpoints are listed
- [ ] paths and methods are current
- [ ] auth requirements are documented
- [ ] request examples are current
- [ ] response examples are current
- [ ] error examples are current
- [ ] schemas are current or gaps are recorded
- [ ] known gaps are listed or linked
- [ ] testing evidence is included where available
- [ ] no secrets or sensitive values are present
