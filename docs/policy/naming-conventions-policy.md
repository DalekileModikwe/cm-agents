# Naming Conventions Policy

## Purpose

This document defines how names must be chosen across the repository.

Good naming improves readability, traceability, and maintainability.

---

## Core Principle

Names must be:

- clear
- descriptive
- consistent
- unambiguous

A reader should understand the purpose of something from its name alone.

---

## General Rules

- avoid abbreviations unless widely understood
- prefer full words over shortened forms
- use consistent naming across the codebase
- avoid generic names like `data`, `value`, `temp`

---

## Variables

Variables must:

- describe what they represent
- use meaningful context
- avoid vague naming

Good:
- `walletBalance`
- `paymentRequest`
- `retryCount`

Bad:
- `x`
- `data`
- `val`

---

## Functions

Functions must:

- describe what they do
- use verb-based naming

Good:
- `createWallet`
- `validatePaymentRequest`
- `assignCardToUser`

Bad:
- `process`
- `handle`
- `doStuff`

---

## Files

Files must:

- reflect their main responsibility
- align with contained logic

---

## Constants

Constants must:

- use uppercase
- be descriptive

Example:
- `MAX_RETRY_ATTEMPTS`
- `DEFAULT_TIMEOUT_SECONDS`

---

## Configuration Names

Must be:

- uppercase
- environment-friendly
- consistent

Example:
- `API_BASE_URL`
- `DYNAMODB_TABLE_NAME`

---

## Consistency Rule

If a naming pattern exists, follow it.

Do not introduce variations unless necessary.

---

## Anti-Patterns

- inconsistent naming
- unclear abbreviations
- mixed casing styles
- duplicate naming for different concepts

---

## When to Update

Update when:

- naming confusion arises
- new patterns are introduced

---

## Related Documents

- `docs/policy/coding-policy.md`
