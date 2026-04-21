# Cleanliness Policy

## Purpose

This document defines how repository cleanliness must be maintained over time.

The purpose of this policy is to prevent the gradual accumulation of stale, confusing, duplicated, abandoned, or low-value repository content.

A clean repository is easier to navigate, easier to troubleshoot, easier to review, and easier to extend safely.

---

## Core Principle

Every contribution must leave the repository as clean as or cleaner than it was found.

Cleanliness is not cosmetic. It is part of maintainability.

---

## Scope

This policy applies to:

- source code
- Lambda handlers and helpers
- infrastructure definitions
- configuration
- test files
- scripts
- documentation
- temporary work files
- task files
- agent-created artifacts intended to remain in the repository

---

## What Cleanliness Means

A clean repository is one where contributors can quickly understand:

- what is active
- what is temporary
- what is authoritative
- what is deprecated
- what should be removed later
- where responsibilities live

Repository cleanliness is about reducing confusion, not chasing perfection.

---

## Required Cleanliness Standards

Contributors must avoid leaving behind:

- stale code
- stale comments
- stale documentation
- duplicated logic without justification
- unused files with unclear purpose
- abandoned experiments
- debug scaffolding
- commented-out old code
- placeholder values that were never finalized
- temporary notes in permanent locations without context

If something is no longer trustworthy or useful, it must be updated, relocated, clearly marked, or removed.

---

## Temporary vs Permanent Content

Temporary content is allowed when needed, but it must be clearly distinguishable from permanent repository truth.

Temporary work should live in appropriate locations such as:

- `work-editable/active/`
- task-local notes
- clearly marked temporary sections in active task files

Temporary material must not silently remain in permanent folders without explanation.

If temporary content becomes durable knowledge, it should be promoted into the correct permanent location.

---

## Handling Stale Content

When contributors identify stale content, they must do one of the following:

1. update it
2. remove it
3. mark it clearly as stale with a follow-up path
4. record it in known gaps or task notes if immediate cleanup is not possible

Known stale content must not be ignored indefinitely.

Examples of stale content include:

- outdated architecture descriptions
- comments that no longer reflect behavior
- configuration references that are no longer used
- obsolete helper functions
- scripts no longer used by the workflow
- outdated troubleshooting steps

---

## Dead Code and Unused Files

Contributors must be cautious with dead code and unused files.

Dead code should not remain in the repository simply because it might be useful someday.

If code or files are retained intentionally, their purpose must be clear.

Avoid:

- keeping obsolete implementations without explanation
- leaving superseded versions mixed with active ones
- storing historical code in active directories without context

If historical retention matters, place it in an appropriate archive or document the reason it remains.

---

## Directory Hygiene

Directories should remain easy to scan and logically organized.

Contributors must avoid:

- dropping one-off files into unrelated directories
- creating duplicate folders with overlapping purpose
- leaving files in draft locations after they become permanent
- creating nested structures with no clear value

New folders should be created intentionally and named clearly.

---

## File Hygiene

Each file kept in the repository should have a clear purpose.

Contributors should question whether a file is:

- still needed
- in the correct location
- still accurate
- duplicating another file
- a draft that should be promoted, archived, or removed

Files with unclear purpose increase cognitive load and reduce trust in the repository.

---

## Documentation Hygiene

Documentation must remain aligned with the actual state of the project.

Contributors must not leave behind:

- stale setup instructions
- outdated endpoint information
- invalid troubleshooting steps
- architecture docs that no longer reflect reality
- policy files that contradict current standards

If implementation changes repository truth, corresponding documentation must be reviewed.

---

## TODO and Follow-Up Hygiene

TODOs are allowed only when they are useful and specific.

A good TODO should indicate:

- what needs follow-up
- why it is not done now
- what risk or trade-off exists

Avoid vague TODOs such as:

- `TODO: fix this`
- `TODO: improve`
- `TODO: refactor later`

TODOs must not become a dumping ground for neglected cleanup.

---

## Cleanliness During Refactoring

Refactoring work must not leave the repository in an in-between state without clear documentation.

When changing structure, contributors must ensure that:

- old paths are removed or intentionally retained
- references are updated
- duplicate implementations are not left active accidentally
- temporary bridging logic is documented
- obsolete docs are cleaned up

Refactoring is incomplete if it leaves confusing remnants behind.

---

## Generated and Support Artifacts

Generated or support artifacts should only remain in the repository when they have clear value.

Contributors must avoid committing:

- disposable local outputs
- irrelevant generated files
- noisy transient artifacts
- debug dumps
- one-time investigation scraps in permanent folders

If an artifact is intentionally preserved, its value should be obvious.

---

## Agent and Human Contributor Expectations

### Human contributors must:

- clean up obvious residue from their work
- avoid leaving repository clutter for others
- review whether related docs and files remain accurate
- record deferred cleanup explicitly when needed

### Agent contributors must:

- detect stale or low-value residue introduced by a task
- update or relocate context when work changes repository truth
- avoid creating temporary files in permanent locations
- avoid preserving redundant or obsolete material without reason
- propose cleanup when direct cleanup is unsafe within scope

Agents should treat repository hygiene as part of task completion, not as optional polish.

---

## Cleanliness Review Before Completion

Before marking a task complete, contributors must ask:

- Did this work leave stale docs behind?
- Did this work leave duplicate logic without explanation?
- Did this work introduce temporary files in permanent locations?
- Did this work leave dead code or debug code behind?
- Did this work make the repository easier or harder to navigate?
- Is any follow-up cleanup explicitly recorded?

If the answer reveals avoidable clutter, the task is not cleanly complete.

---

## Anti-Patterns

The following are cleanliness anti-patterns:

- commented-out old code kept in active files
- obsolete implementations left beside active ones without explanation
- draft docs left in permanent state folders
- vague TODOs with no path forward
- stale task files marked active
- duplicated configuration scattered across files
- abandoned scripts with no known owner
- debugging residue committed as normal work
- stale architecture or setup documentation

---

## Definition of Clean Contribution

A clean contribution is one that:

- solves the intended task
- removes or clearly isolates temporary residue
- does not leave stale context behind
- keeps files and folders purposeful
- reduces confusion rather than adding it
- helps future contributors trust what they are reading

---

## When to Update This Policy

This policy should be updated when:

- the repository accumulates recurring clutter patterns
- contributors repeatedly leave stale artifacts behind
- new workspace conventions are introduced
- agent workflows reveal new cleanliness risks
- guidance needs to be clearer about temporary vs permanent content

---

## Related Documents

- `docs/policy/coding-policy.md`
- `docs/policy/comment-policy.md`
- `docs/policy/git-ready-policy.md`
- `docs/operating-model/agent-workflow.md`
- `docs/state-editable/known-gaps.md`
- `docs/state-editable/changelog.md`
- `docs/reference-editable/troubleshooting.md`
