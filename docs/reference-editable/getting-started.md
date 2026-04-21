# Getting Started

## Purpose

This document gives new human contributors and agents a practical starting point for working in this repository.

This file is part of `docs/reference-editable/`, which means it should be customized for each project. It should explain how to understand the repository, where to start, what to read first, and how to avoid common mistakes.

## Getting Started Status

> Update this section for the project.

- Status: Draft
- Last reviewed:
- Reviewed by:
- Applies to:
- Known gaps:

## What This Repository Is

> Fill this section in for the project.

Describe the repository in plain language.

Include:

- project name
- business purpose
- technical purpose
- primary users or systems
- main workloads or services
- current implementation style
- target implementation direction

Example:

This repository contains the implementation and supporting infrastructure for a cashless payments API. It supports wallet creation, card creation, card assignment, wallet/card top-up, and fare payment flows. The project may include serverless functions, APIs, infrastructure templates, shared logic, and documentation used by both human contributors and coding agents.

## Who Should Read This

This guide is intended for:

- new developers
- junior contributors
- senior reviewers
- coding agents
- DevOps engineers
- QA support contributors
- project maintainers

## First Files to Read

Read these files first:

1. `README.md`
2. `AGENTS.md`
3. `docs/operating-model/agent-workflow.md`
4. `docs/operating-model/task-lifecycle.md`
5. `docs/policy/coding-policy.md`
6. `docs/state-editable/current-implementation.md`
7. `docs/state-editable/target-architecture.md`
8. `docs/state-editable/domain-rules.md`
9. relevant task file under `tasks-editable/active/`

If any of these files are missing or incomplete, update or request clarification before making meaningful changes.

## Repository Map

> Update this section to match the project.

High-level structure:

```text
/
├─ README.md
├─ AGENTS.md
├─ docs/
│  ├─ operating-model/
│  ├─ policy/
│  ├─ state-editable/
│  ├─ reference-editable/
│  └─ templates/
├─ tasks-editable/
├─ work-editable/
├─ .agents/
└─ .codex/
```

## Important Folder Meanings

### `docs/operating-model/`

Defines how work should be approached, including agent workflow, task lifecycle, evidence standards, and policy governance.

### `docs/policy/`

Defines engineering and repository policies that contributors must follow.

### `docs/state-editable/`

Contains living project truth, such as current implementation, target architecture, API surface, domain rules, known gaps, and changelog.

This folder should be actively maintained.

### `docs/reference-editable/`

Contains practical reference guides such as setup, build, telemetry, and FAQ.

These files help contributors work effectively but may need to be filled in per project.

### `tasks-editable/`

Contains task definitions, active work, backlog items, and completed task records.

Every meaningful piece of work should have a task file.

### `work-editable/`

Temporary scratch space for investigation notes and task-local working notes.

Durable truth should be promoted out of this folder and into the correct documentation location.

## Before You Start a Task

Before starting work:

1. read the task file
2. confirm the task has enough context
3. identify required policies
4. identify required state documents
5. check whether setup/build instructions are sufficient
6. clarify missing information
7. plan the work
8. only then implement

Do not start coding from a vague task.

## How to Choose What to Read

Use the task type to decide which docs matter.

### For API or Application Changes

Read:

- `docs/policy/coding-policy.md`
- `docs/policy/testing-policy.md`
- `docs/policy/logging-policy.md`
- `docs/policy/configuration-centralization-policy.md`
- `docs/state-editable/api-surface.md`
- `docs/state-editable/domain-rules.md`

### For Infrastructure Changes

Read:

- `docs/policy/configuration-centralization-policy.md`
- `docs/policy/testing-policy.md`
- `docs/policy/logging-policy.md`
- `docs/policy/production-ready-criteria.md`
- `docs/state-editable/architecture.md`
- `docs/state-editable/current-implementation.md`
- `docs/state-editable/target-architecture.md`

### For Documentation Changes

Read:

- `docs/policy/cleanliness-policy.md`
- `docs/policy/human-contributor-rules.md`
- relevant state or reference docs
- relevant task file

### For Agent Work

Read:

- `AGENTS.md`
- `docs/operating-model/agent-workflow.md`
- `docs/operating-model/task-lifecycle.md`
- relevant policies
- relevant task file

## Local Setup

For setup instructions, use:

- `docs/reference-editable/setup.md`

If setup instructions are incomplete, update them as setup details are discovered.

## Build Instructions

For build instructions, use:

- `docs/reference-editable/how-to-build.md`

If build commands vary by component, document them clearly.

## Testing Instructions

Testing expectations are defined in:

- `docs/policy/testing-policy.md`

Project-specific commands should be documented in:

- `docs/reference-editable/how-to-build.md`
- relevant task files
- CI/CD documentation, if available

## Logging and Telemetry

Logging expectations are defined in:

- `docs/policy/logging-policy.md`

Project-specific telemetry details should be documented in:

- `docs/reference-editable/telemetry.md`

## Working With Tasks

Each meaningful task should include:

- background/context
- task description
- constraints
- required reading
- definition of done
- evidence required
- expected verification
- completion notes

Use the task template when creating new tasks.

## Working With `*-editable` Folders

Folders marked `-editable` are meant to be filled in and maintained for the project.

Examples:

- `docs/state-editable/`
- `docs/reference-editable/`
- `tasks-editable/`
- `work-editable/`

If required context is missing from these folders, contributors and agents should gather requirements and update the relevant files before continuing with major work.

## Completion Expectations

Before work is considered complete, ensure:

- task definition of done is satisfied
- evidence is recorded
- relevant tests or checks were run
- skipped verification is explained
- state docs were updated if repository truth changed
- examples, schemas, and reference material were updated if affected
- known gaps are recorded
- the work is Git-ready

## Common Mistakes to Avoid

Avoid:

- coding before reading the task
- ignoring stale docs
- assuming missing requirements
- leaving examples or schemas outdated
- hard-coding environment-specific values
- skipping verification without explanation
- leaving temporary notes in permanent docs
- treating agent output as automatically correct
- marking work complete without evidence

## New Contributor Checklist

Use this checklist when joining or starting work:

- [ ] Read `README.md`
- [ ] Read `AGENTS.md`
- [ ] Read this document
- [ ] Read setup instructions
- [ ] Read the active task file
- [ ] Identify relevant policies
- [ ] Identify relevant state docs
- [ ] Confirm local setup works
- [ ] Confirm build/test commands
- [ ] Ask for clarification if required context is missing

## Agent Instructions

Agents using this file must:

- treat it as a starting guide, not the only context
- inspect relevant policies and state docs before implementation
- update this file if onboarding or workflow steps change
- avoid assuming missing project-specific information
- ask for clarification or draft missing context where needed

## Human Contributor Instructions

Human contributors should update this file when:

- onboarding steps change
- repository structure changes
- common contributor confusion is discovered
- setup/build/test flow changes
- new required reading is added
- the project matures

## Known Gaps

Document known onboarding or contributor-startup gaps here.

- 

## Related Documents

- `README.md`
- `AGENTS.md`
- `docs/reference-editable/setup.md`
- `docs/reference-editable/how-to-build.md`
- `docs/reference-editable/telemetry.md`
- `docs/reference-editable/faq.md`
- `docs/operating-model/agent-workflow.md`
- `docs/operating-model/task-lifecycle.md`
- `docs/policy/coding-policy.md`
