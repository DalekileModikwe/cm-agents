# Configuration & Centralization Policy

## Purpose

This document defines how configuration must be managed, structured, and accessed across the repository.

The goal is to ensure that all configurable behavior is:

- centralized
- explicit
- environment-aware
- easy to change
- safe to extend
- consistent across services

This policy exists to prevent scattered configuration, hidden behavior, and hard-coded values that make the system fragile and difficult to maintain.

---

## Core Principle

All configurable behavior must be centralized, traceable, and environment-driven.

No contributor should need to search the entire repository to understand or change a configuration value.

---

## What Counts as Configuration

Configuration includes any value that may change based on:

- environment (dev, QA, prod)
- deployment context
- region
- tenant or client
- feature enablement
- scaling or performance tuning
- external integrations
- security parameters
- API endpoints
- retry logic or thresholds

If a value might change in the future, it must be treated as configuration.

---

## Allowed Sources of Configuration

Contributors must prefer the following sources (in order of precedence):

1. Environment variables
2. Parameter stores (e.g., AWS Systems Manager Parameter Store)
3. Secrets managers (for sensitive data)
4. Configuration files (where appropriate)
5. Centralized constants (only for truly static values)

---

## Disallowed Practices

The following are NOT allowed unless explicitly justified and documented:

- Hard-coded environment-specific values inside code
- Duplicating the same configuration value across multiple files
- Encoding environment behavior using string replacements scattered in logic
- Embedding secrets directly in code
- Using “magic values” with no clear origin
- Mixing configuration with business logic
- Hiding configuration behind deeply nested or unclear structures

---

## Centralization Rules

### Single Source of Truth

Each configuration value must have a single, clearly defined source.

If a value appears in multiple places, it must be refactored into a shared configuration source.

---

### Clear Ownership

Each configuration domain must have a clear ownership location.

Examples:

- API endpoints → central API config
- DynamoDB table names → data config
- Feature flags → feature config
- Retry thresholds → operational config

---

### Consistent Access Patterns

Configuration must be accessed in a consistent way across the repository.

Prefer:

- shared configuration loaders
- standardized helper functions
- consistent naming conventions
- clear interfaces for retrieving config values

Avoid:

- ad hoc retrieval logic
- direct environment reads scattered everywhere
- inconsistent naming of the same variable

---

## Environment Awareness

All configuration must support environment-specific behavior.

Contributors must:

- avoid hardcoding environment names
- use environment variables or config layers
- ensure dev, QA, and production can behave differently without code changes

---

## Defaults and Overrides

Configuration should support safe defaults where appropriate.

Rules:

- defaults must be explicit
- defaults must be documented
- overrides must be easy to apply
- defaults must not hide critical misconfigurations

---

## Secrets Handling

Sensitive values must never be stored in code.

Examples:

- API keys
- database credentials
- tokens
- encryption keys

These must be stored in:

- secrets manager
- secure parameter store

Access must be controlled and explicit.

---

## Naming Conventions

Configuration keys must be:

- descriptive
- consistent
- scoped appropriately

Examples (domain-specific items below are illustrative — replace with project-appropriate keys):

- `PAYMENT_API_BASE_URL`
- `DYNAMODB_WALLET_TABLE`
- `FEATURE_ENABLE_BNPL`
- `RETRY_MAX_ATTEMPTS`

Avoid:

- vague names like `VALUE1`, `TEMP`, `CONFIG_A`
- inconsistent naming across services

---

## Structure Guidelines

Configuration should be structured logically.

Preferred grouping:

- application config
- infrastructure config
- integration config
- feature flags
- operational thresholds

---

## Duplication Handling

If duplication is discovered:

1. Identify the correct single source
2. Refactor existing usage to use that source
3. Remove duplicate definitions
4. Document the change if it affects behavior

Temporary duplication must be:

- documented
- tracked in known gaps
- resolved later

---

## Temporary Configuration

Temporary configuration is allowed but must be:

- clearly marked
- documented with reason
- tracked for removal

Temporary configuration must NOT become permanent by neglect.

---

## Agent and Contributor Expectations

### Contributors must:

- identify configuration before coding logic
- centralize new configuration immediately
- avoid introducing new hard-coded values
- update configuration docs when needed

### Agents must:

- detect hard-coded values and question them
- prefer centralized config patterns
- update state docs if configuration changes
- raise policy conflicts when necessary

---

## Validation

Before completing a task, contributors must check:

- no new hard-coded environment values exist
- configuration is not duplicated
- configuration is discoverable
- configuration naming is consistent
- secrets are handled securely
- environment-specific behavior works correctly

---

## Anti-Patterns

- scattering config across multiple files
- hiding config in business logic
- inconsistent variable names
- implicit defaults with no visibility
- encoding logic in config without documentation
- mixing secrets with normal config

---

## When to Update This Policy

This policy should be updated when:

- new configuration patterns are introduced
- repeated mistakes occur
- architecture changes require new config structures
- existing rules become insufficient or unclear

---

## Related Documents

- `docs/policy/coding-policy.md`
- `docs/policy/naming-conventions-policy.md`
- `docs/operating-model/policy-governance.md`
- `docs/state-editable/current-implementation.md`
