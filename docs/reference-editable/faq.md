# FAQ

## Purpose

This document captures frequently asked questions for this project.

This file is part of `docs/reference-editable/`, which means it should be updated as contributors, agents, QA users, or operators ask recurring questions.

The goal is to reduce repeated explanation, preserve useful answers, and make onboarding easier.

## FAQ Status

> Update this section for the project.

- Status: Draft
- Last reviewed:
- Reviewed by:
- Applies to:
- Known gaps:

## How to Use This FAQ

Use this file to capture:

- common contributor questions
- repeated setup issues
- common architecture questions
- common API questions
- common testing questions
- common deployment questions
- common troubleshooting questions
- known project-specific explanations

If a question becomes large or important enough, move the detailed answer into the appropriate document and link to it from here.

## Required Reading

Before relying only on this FAQ, contributors should also read:

1. `README.md`
2. `AGENTS.md`
3. `docs/reference-editable/getting-started.md`
4. `docs/reference-editable/setup.md`
5. relevant task file under `tasks-editable/active/`

This FAQ is a shortcut for recurring answers, not a replacement for project context.

## General Project Questions

### What is this repository for?

> Fill this in for the project.

Example (illustrative — replace entirely with the actual project description):

This repository supports the implementation, infrastructure, and documentation for a cashless payments system. It may include APIs, Lambda functions, infrastructure templates, shared code, testing assets, and operational documentation.

### What is the current implementation?

Refer to:

- `docs/state-editable/current-implementation.md`

### What is the target architecture?

Refer to:

- `docs/state-editable/target-architecture.md`

### Where are the business/domain rules documented?

Refer to:

- `docs/state-editable/domain-rules.md`

## Agent and Contributor Questions

### What should an agent read before starting work?

An agent should start with:

1. `AGENTS.md`
2. relevant task file under `tasks-editable/active/`
3. `docs/operating-model/agent-workflow.md`
4. `docs/operating-model/task-lifecycle.md`
5. relevant policy files
6. relevant state files

### What does `-editable` mean?

Folders or files marked with `-editable` are expected to be filled in and maintained for each project or task.

Examples:

- `docs/state-editable/`
- `docs/reference-editable/`
- `tasks-editable/`
- `work-editable/`

Agents and humans should update these files when repository truth changes, but they should not invent critical missing context without clarification.

### Can agents edit policy files?

Agents may make low-risk corrections, such as fixing stale paths or clarifying wording. Material policy changes should follow:

- `docs/operating-model/policy-governance.md`

### Can agents update state files?

Yes. Agents should update state files when implementation changes repository truth.

Examples:

- endpoint changes
- architecture changes
- new known gaps
- updated domain rules
- updated troubleshooting notes

## Task Questions

### Where should tasks be written?

Tasks should live under:

- `tasks-editable/backlog/`
- `tasks-editable/active/`
- `tasks-editable/done/`

Use:

- `tasks-editable/templates/task-template.md`

### What must a task include?

A proper task should include:

- background/context
- task description
- constraints
- required reading
- definition of done
- evidence required
- expected verification
- expected documentation updates
- completion notes

### What if the task is vague?

If a task is vague, contributors or agents should clarify it before starting meaningful implementation.

If needed, update the task file first.

## Setup Questions

### Where are setup instructions?

Refer to:

- `docs/reference-editable/setup.md`

### Where are build instructions?

Refer to:

- `docs/reference-editable/how-to-build.md`

### What if setup instructions are missing or outdated?

Update `docs/reference-editable/setup.md` once the correct steps are known.

If the issue blocks current work, record the blocker in the active task file.

## Testing Questions

### Where is the testing policy?

Refer to:

- `docs/policy/testing-policy.md`

### What kind of tests are expected?

Testing depends on the task, but may include:

- unit tests
- integration tests
- API tests
- infrastructure validation
- deployment validation
- manual verification
- observability checks

### Is 80 percent code coverage required?

Around 80 percent coverage can be used as a guideline where code coverage is relevant, but meaningful testing matters more than chasing a number.

Critical paths and failure paths matter most.

## Logging and Telemetry Questions

### Where is the logging policy?

Refer to:

- `docs/policy/logging-policy.md`

### Where is project telemetry documented?

Refer to:

- `docs/reference-editable/telemetry.md`

### What should be logged?

Important operations, validation outcomes, external calls, failures, final outcomes, deployment events, and operationally meaningful events should be logged.

Logs must avoid sensitive data.

## Infrastructure Questions

### Where is architecture documented?

Refer to:

- `docs/state-editable/architecture.md`

### Where are infrastructure validation expectations documented?

Refer to:

- `docs/policy/testing-policy.md`
- `docs/reference-editable/how-to-build.md`

### What evidence is expected for infrastructure changes?

Examples may include:

- template validation output
- deployment output
- stack events
- resource configuration evidence
- permission validation
- smoke test results
- alarm or dashboard evidence

Refer to:

- `docs/operating-model/evidence-standard.md`

## Documentation Questions

### When should docs be updated?

Docs should be updated whenever implementation changes repository truth.

This includes changes to:

- architecture
- current implementation
- target architecture
- API surface
- domain rules
- examples
- schemas
- setup
- build process
- telemetry
- troubleshooting

### Are examples and schemas important?

Yes. Stale examples and schemas are harmful because they mislead contributors, testers, and agents.

If behavior changes, examples and schemas must be reviewed and updated where affected.

## Production Readiness Questions

### What does production-ready mean?

Refer to:

- `docs/policy/production-ready-criteria.md`

Production-ready work should be functional, tested, observable, secure, documented, configurable, and supportable.

### Can work be complete but not production-ready?

Yes.

A task can be implemented or partially complete while still not being production-ready. Known gaps and limitations must be recorded honestly.

## Troubleshooting Questions

### Where should troubleshooting knowledge go?

Use:

- `docs/reference-editable/troubleshooting.md`

If the troubleshooting detail reflects durable project truth or known system behavior, also consider updating:

- `docs/state-editable/known-gaps.md`
- `docs/state-editable/current-implementation.md`
- `docs/state-editable/changelog.md`

### What if a fix is discovered during troubleshooting?

Record:

- issue
- cause
- fix
- verification
- affected components
- follow-up work if needed

## Add New Questions Here

Use this section for new recurring questions.

### Question

Answer.

### Question

Answer.

## Agent Instructions

Agents updating this FAQ must:

- keep answers concise and useful
- link to authoritative docs instead of duplicating large sections
- avoid inventing project-specific facts
- update this FAQ when repeated questions are discovered
- move large answers into dedicated docs where appropriate

## Human Contributor Instructions

Human contributors should update this FAQ when:

- the same question is asked repeatedly
- onboarding confusion is discovered
- project-specific behavior needs a simple explanation
- task execution reveals useful recurring guidance

## Related Documents

- `README.md`
- `AGENTS.md`
- `docs/reference-editable/getting-started.md`
- `docs/reference-editable/setup.md`
- `docs/reference-editable/how-to-build.md`
- `docs/reference-editable/telemetry.md`
- `docs/reference-editable/troubleshooting.md`
- `docs/operating-model/agent-workflow.md`
- `docs/operating-model/task-lifecycle.md`
