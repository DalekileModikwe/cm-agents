# Changelog

## Purpose

This document records meaningful changes made to the project over time.

This file is part of `docs/state-editable/`, which means it represents living project history. It should be updated when features, infrastructure, documentation, policies, APIs, or operational behavior change in ways future contributors should know about.

The purpose of this document is to preserve project movement without requiring contributors or agents to reconstruct history from Git commits, chat history, or memory.

## Document Status

> Update this section for the project.

- Status: Draft
- Last reviewed:
- Reviewed by:
- Applies to:
- Known gaps:

## Core Principle

The changelog should explain what changed in a way that helps future contributors understand project progress.

It should not replace Git history, but it should summarize important changes in human-readable form.

## What Should Be Logged

Record meaningful changes such as:

- new features
- changed API behavior
- endpoint additions or removals
- request or response schema changes
- infrastructure changes
- deployment process changes
- configuration changes
- testing improvements
- logging or telemetry changes
- policy changes
- documentation structure changes
- known gap resolutions
- production-readiness improvements
- major refactors
- temporary compromises introduced or removed

## What Does Not Need to Be Logged

Avoid cluttering this file with:

- tiny formatting changes
- routine typo fixes
- trivial internal code cleanup
- every small commit
- temporary scratch work
- task progress that belongs only in task files

If the change would matter to a future contributor, log it.

## Change Categories

Use one or more of these categories:

- Added
- Changed
- Fixed
- Removed
- Deprecated
- Security
- Infrastructure
- Documentation
- Testing
- Telemetry
- Configuration
- Policy
- Known Gap
- Migration

## Changelog Entry Template

Use this template for new entries.

```md
## <YYYY-MM-DD> - <Short Change Title>

- Category:
- Related Task:
- Related Files:
- Contributor:

### Summary

### Details

### Verification / Evidence

### Follow-Up

### Known Gaps
```

## Change Index

| Date | Change | Category | Related Area |
|---|---|---|---|
|  |  |  |  |

## Unreleased

Use this section for changes that are completed or in progress but not yet released or formally promoted.

### Added

- 

### Changed

- 

### Fixed

- 

### Removed

- 

### Documentation

- 

### Known Gaps

- 

## Example Entry

## YYYY-MM-DD - Added Initial Cashless Payment API Endpoints

- Category: Added
- Related Task:
- Related Files:
  - `docs/state-editable/api-surface.md`
  - `docs/state-editable/current-implementation.md`
- Contributor:

### Summary

Added initial API functionality for core cashless payment flows.

### Details

The implementation includes initial support for operations such as creating wallets, creating cards, assigning cards, topping up wallets/cards, and paying fares. The implementation may still require further validation, role-based authorization, testing, telemetry, and production hardening.

### Verification / Evidence

Add test output, API responses, deployment output, screenshots, or task references.

### Follow-Up

- strengthen validation
- update examples and schemas
- improve telemetry
- add role-based authorization
- update production-ready checks

### Known Gaps

Link to relevant gaps in `docs/state-editable/known-gaps.md`.

## Example Entry

## YYYY-MM-DD - Updated Repository Policy Structure

- Category: Policy / Documentation
- Related Task:
- Related Files:
  - `docs/policy/`
  - `docs/operating-model/`
- Contributor:

### Summary

Added policy and operating model documents to guide human and agent contributors.

### Details

The repository now includes policies for coding, configuration, comments, naming, logging, testing, Git readiness, cleanliness, production readiness, and human contributor behavior. It also includes operating model guidance for agent workflow, task lifecycle, policy governance, and evidence standards.

### Verification / Evidence

Policy files created and available in the repository.

### Follow-Up

- keep policies current as project patterns mature
- update `AGENTS.md` to reference the policy structure
- ensure tasks reference required policies

### Known Gaps

Policy examples may need to be customized per project.

## Release Sections

When releases are formalized, use dated sections.

Example:

```md
## 2026-04-21 - Release: Dev Environment API Hardening

### Added

### Changed

### Fixed

### Infrastructure

### Testing

### Documentation

### Known Gaps
```

## API Change Notes

Record API changes that affect consumers.

Examples:

- new endpoint
- removed endpoint
- changed request payload
- changed response payload
- changed status code behavior
- changed auth requirement
- changed error response shape

API changes should also update:

- `docs/state-editable/api-surface.md`
- examples and schemas where applicable

## Infrastructure Change Notes

Record infrastructure changes that affect deployments, runtime, cost, security, or operations.

Examples:

- new stack
- changed parameter
- changed IAM role
- new alarm
- changed API Gateway route
- new Lambda function
- Route 53 or certificate change

Infrastructure changes should also update:

- `docs/state-editable/architecture.md`
- `docs/reference-editable/telemetry.md`
- `docs/reference-editable/how-to-build.md` if build/deploy steps change

## Documentation Change Notes

Record documentation changes when they materially affect how contributors work.

Examples:

- added new policy folder
- changed task template
- updated architecture docs
- updated API examples
- corrected stale setup instructions
- added troubleshooting guidance

## Known Gap Change Notes

When a known gap is added, changed, or resolved, record it if future contributors should know.

Examples:

- validation gap added
- auth gap resolved
- telemetry gap discovered
- stale examples fixed
- temporary Lambda structure replaced

Known gap details should live in:

- `docs/state-editable/known-gaps.md`

## Verification Expectations

Changelog entries should include evidence where relevant.

Evidence may include:

- task file reference
- test result
- deployment output
- screenshot
- log reference
- documentation link
- manual verification note

Refer to:

- `docs/operating-model/evidence-standard.md`

## Agent Instructions

Agents working with this file must:

- update it when meaningful repository truth changes
- avoid logging trivial changes
- link entries to task files where possible
- include verification or evidence where relevant
- update related state docs when changelog entries imply changed truth
- avoid treating the changelog as a replacement for detailed docs

## Human Contributor Instructions

Human contributors should update this file when:

- a meaningful task is completed
- a release is prepared
- an API or infrastructure change occurs
- a known gap is resolved
- project documentation structure changes
- production-readiness status changes

## Related Documents

- `README.md`
- `AGENTS.md`
- `docs/state-editable/architecture.md`
- `docs/state-editable/current-implementation.md`
- `docs/state-editable/target-architecture.md`
- `docs/state-editable/api-surface.md`
- `docs/state-editable/known-gaps.md`
- `docs/state-editable/decision-log.md`
- `docs/operating-model/evidence-standard.md`
