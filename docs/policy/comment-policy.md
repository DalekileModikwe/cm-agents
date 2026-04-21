# Comment Policy

## Purpose

This document defines how comments must be written, structured, and maintained within the repository.

Comments exist to explain intent, trade-offs, constraints, and non-obvious behavior — not to repeat code.

---

## Core Principle

Comments must explain **why**, not just **what**.

A reader should understand:
- the purpose of the code
- important decisions
- limitations and trade-offs
- how to troubleshoot or extend it

---

## What Comments Must Include

Comments should explain:

- intent of the function or block
- expected inputs and outputs
- validation assumptions
- error handling approach
- known limitations or edge cases
- external dependencies or integrations
- any temporary or incomplete logic

---

## What Comments Must NOT Do

Avoid:

- narrating obvious syntax
- repeating variable names
- explaining trivial operations
- adding noise that reduces clarity

---

## Function-Level Comments

Every meaningful function should include:

- purpose
- input expectations
- output expectations
- failure scenarios
- important constraints

---

## Inline Comments

Use inline comments only when:

- logic is not obvious
- there are tricky conditions
- decisions are not intuitive
- future contributors may struggle to follow reasoning

---

## Planning Comments

Contributors are encouraged to:

- write comments before implementation for complex logic
- outline steps before coding
- use comments to structure thinking

---

## Maintenance Rules

- comments must stay up to date
- stale comments must be removed or updated immediately
- incorrect comments are worse than no comments

---

## Tone and Style

Comments must be:

- clear
- concise
- direct
- helpful to junior developers
- written in plain language

---

## Anti-Patterns

- outdated comments
- redundant comments
- misleading explanations
- over-commenting simple logic

---

## When to Update

Update this policy when:

- repeated comment issues arise
- new patterns require guidance

---

## Related Documents

- `docs/policy/coding-policy.md`
