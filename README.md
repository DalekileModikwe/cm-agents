# Project Repository Template

## Purpose

This repository provides a structured project template for software, cloud, infrastructure, API, and agent-assisted engineering work.

It is designed to support both human contributors and coding agents by storing project context, policies, workflows, tasks, decisions, and evidence directly in the repository.

The goal is to avoid losing important context in chat history, meetings, memory, or compressed agent context.

## What This Repository Is For

Use this repository structure when a project needs:

- clear engineering policies
- durable architecture context
- task-based execution
- agent-friendly instructions
- reusable agent skills
- evidence-based task completion
- living documentation
- project-specific setup and build guides
- visible known gaps and decisions
- clean handoff between humans and agents

This template is especially useful for projects involving:

- APIs
- serverless workloads
- Lambda functions
- C#/.NET services
- cloud infrastructure
- CloudFormation or Terraform
- AWS deployments
- shared configuration
- production-readiness hardening
- multi-agent development workflows

The template is written with code/cloud/infrastructure projects in mind. It can still be used for documentation-only, research, or operations-only projects, but in that case treat the coding policy, testing policy, build docs, and tech-stack rules in `.codex/` as optional — keep what applies and strip the rest.

## Repository Philosophy

This repository treats documentation as operational context, not decoration.

Important rules, decisions, and project facts should live in files, not only in conversations.

The repository should help contributors answer:

- what exists today?
- what is the target state?
- what rules must be followed?
- what task is being worked on?
- how do we know the task is complete?
- what gaps still exist?
- what decisions have been made?
- how should agents work safely?

## Recommended Folder Structure

```text
/
├─ README.md
├─ AGENTS.md
├─ .codex/
│  ├─ config.toml
│  └─ rules/
│     └─ default.rules
├─ .claude/
│  ├─ settings.json
│  ├─ permissions.md
│  └─ README.md
├─ .agents/
│  └─ skills-editable/
│     ├─ README.md
│     └─ <skill-name>/
│        ├─ SKILL.md
│        ├─ references/
│        ├─ scripts/
│        └─ assets/
├─ docs/
│  ├─ operating-model/
│  │  ├─ agent-workflow.md
│  │  ├─ task-lifecycle.md
│  │  ├─ policy-governance.md
│  │  └─ evidence-standard.md
│  ├─ policy/
│  │  ├─ coding-policy.md
│  │  ├─ configuration-centralization-policy.md
│  │  ├─ comment-policy.md
│  │  ├─ naming-conventions-policy.md
│  │  ├─ logging-policy.md
│  │  ├─ testing-policy.md
│  │  ├─ git-ready-policy.md
│  │  ├─ cleanliness-policy.md
│  │  ├─ production-ready-criteria.md
│  │  └─ human-contributor-rules.md
│  ├─ state-editable/
│  │  ├─ architecture.md
│  │  ├─ current-implementation.md
│  │  ├─ target-architecture.md
│  │  ├─ api-surface.md
│  │  ├─ domain-rules.md
│  │  ├─ decision-log.md
│  │  ├─ known-gaps.md
│  │  └─ changelog.md
│  ├─ reference-editable/
│  │  ├─ setup.md
│  │  ├─ getting-started.md
│  │  ├─ how-to-build.md
│  │  ├─ telemetry.md
│  │  ├─ faq.md
│  │  └─ troubleshooting.md
│  └─ templates/
│     ├─ architecture-template.md
│     ├─ task-template.md
│     ├─ skill-template.md
│     ├─ decision-log-entry-template.md
│     ├─ policy-change-template.md
│     ├─ evidence-template.md
│     ├─ domain-rules-template.md
│     └─ api-surface-template.md
├─ tasks-editable/
│  ├─ active/
│  ├─ backlog/
│  └─ done/
└─ work-editable/
   ├─ active/
   └─ archive/
```

> Templates (including the task template) are canonical in `docs/templates/`. Earlier versions of this repo kept a duplicate `tasks-editable/templates/task-template.md`; that file is now a pointer to the canonical one. Copy `docs/templates/task-template.md` into `tasks-editable/active/<task-name>.md` when creating a new task.

## Important Root Files

### `README.md`

Human-facing entry point.

Use it to explain:

- what the repository is
- how it is structured
- where contributors should start
- how tasks are handled
- where project context lives

### `AGENTS.md`

Agent-facing operating contract.

Agents must read this before doing meaningful work.

It defines:

- required reading
- task workflow
- editable context rules
- policy compliance
- documentation update expectations
- evidence expectations
- completion checklist

## Main Documentation Areas

### `docs/operating-model/`

Defines how work is performed.

Use this folder for:

- agent workflow
- task lifecycle
- evidence standards
- policy governance

### `docs/policy/`

Defines engineering and repository rules.

Use this folder for:

- coding standards
- configuration standards
- comment standards
- naming standards
- logging expectations
- testing expectations
- Git readiness
- cleanliness
- production readiness
- human contributor behavior

### `docs/state-editable/`

Contains living project truth.

Use this folder for:

- architecture
- current implementation
- target architecture
- API surface
- domain rules
- decisions
- known gaps
- changelog

This folder should be updated when implementation changes.

### `docs/reference-editable/`

Contains practical working reference docs.

Use this folder for:

- setup instructions
- getting started guide
- build instructions
- telemetry guide
- FAQ
- troubleshooting guide

### `docs/templates/`

Contains reusable templates for creating or refreshing docs.

Use templates when creating new project files, task files, evidence records, decision log entries, or policy change proposals.

## `-editable` Convention

Folders marked `-editable` contain project-specific or task-specific context.

Examples:

- `docs/state-editable/`
- `docs/reference-editable/`
- `tasks-editable/`
- `work-editable/`
- `.agents/skills-editable/`

These folders are expected to be maintained by contributors and agents.

However, `-editable` does not mean contributors may invent critical context. If key information is missing, contributors should gather requirements or record assumptions clearly before proceeding.

## Task Workflow

Tasks live in:

```text
tasks-editable/
├─ backlog/
├─ active/
├─ done/
└─ templates/
```

Every meaningful task should include:

- background/context
- task description
- delivery posture
- constraints
- required reading
- definition of done
- evidence required
- verification plan
- documentation updates required
- completion notes

A task should not be considered complete without evidence.

## Skills

Reusable agent workflows live in:

```text
.agents/skills-editable/
```

A skill is a repeatable workflow, not a single task.

Examples:

- add endpoint
- split Lambda
- run test audit
- investigate with AWS CLI
- deploy infrastructure
- cost review
- update state docs
- propose policy update

Each skill should have a `SKILL.md` file and may include:

- `references/`
- `scripts/`
- `assets/`

## Per-Agent Configuration Folders

Each coding agent has its own configuration folder. This template currently ships with two:

```text
.codex/                      # Codex configuration
├─ config.toml
└─ rules/
   └─ default.rules

.claude/                     # Claude Code configuration
├─ settings.json
├─ permissions.md
└─ README.md
```

These folders define project-level defaults and command/permission rules for the matching agent. They are peers, not replacements for each other. A project that uses only one agent can delete the unused folder; a project that uses both should keep both in sync on intent (even though the file formats differ).

As other agents are adopted (e.g. `.cursor/`, `.aider/`, or a tool-agnostic `.agent/`), follow the same pattern: give each agent its own folder and keep its configuration scoped there. The shared operating contract lives in `AGENTS.md` and `docs/`, not in any one agent's folder.

Do not store secrets or private environment values in these files.

## How to Start as a Human Contributor

Start here:

1. Read `README.md`.
2. Read `AGENTS.md` if working with agents.
3. Read `docs/reference-editable/getting-started.md`.
4. Read `docs/reference-editable/setup.md`.
5. Read the active task file.
6. Read relevant policies.
7. Read relevant state docs.
8. Confirm setup/build/test commands.
9. Start work only once task context is clear.

## How Agents Should Start

Agents must begin with:

1. `AGENTS.md`
2. the active task file
3. `docs/operating-model/agent-workflow.md`
4. `docs/operating-model/task-lifecycle.md`
5. relevant policy files
6. relevant state files

Agents must not code from vague instructions without clarifying or creating the missing task context.

## Definition of Good Work

Good work in this repository is:

- task-aligned
- policy-compliant
- maintainable
- readable
- verified
- evidence-backed
- documented
- clean
- honest about known gaps
- easy for another contributor to continue

## Production Readiness

Implemented does not mean production-ready.

Production-ready work should be:

- functionally correct
- tested
- observable
- documented
- secure enough for intended use
- configurable
- supportable
- aligned with examples and schemas
- honest about known gaps

Refer to:

- `docs/policy/production-ready-criteria.md`

## Evidence-Based Completion

Tasks should not be closed based only on confidence.

Evidence may include:

- test output
- API request/response output
- build output
- deployment output
- log excerpts
- alarm or metric evidence
- screenshots
- updated docs
- known gap entries
- manual verification notes

Refer to:

- `docs/operating-model/evidence-standard.md`

## Known Gaps

Known gaps must be recorded in:

- `docs/state-editable/known-gaps.md`

Examples:

- missing validation
- missing authorization
- stale examples
- incomplete telemetry
- weak testing
- temporary infrastructure
- duplicated logic
- unclear business rules

Do not hide temporary compromises.

## Changelog

Meaningful changes should be recorded in:

- `docs/state-editable/changelog.md`

This helps contributors understand progress without reconstructing history from commits or chats.

## Decision Log

Meaningful architecture, policy, operational, cost, and product decisions should be recorded in:

- `docs/state-editable/decision-log.md`

Decisions should capture reasoning, alternatives, trade-offs, risks, and follow-up.

## Security Warning

Never commit:

- secrets
- tokens
- credentials
- API keys
- production-sensitive payloads
- private customer data
- unredacted sensitive logs

Use placeholders in documentation.

## Project Customization Checklist

When duplicating this template for a new project, work through the three groups below.

### Must update (project facts)

- [ ] `README.md` — describe the actual project
- [ ] `AGENTS.md` — keep the operating contract but strip any leftover template framing
- [ ] `docs/state-editable/architecture.md`
- [ ] `docs/state-editable/current-implementation.md`
- [ ] `docs/state-editable/target-architecture.md`
- [ ] `docs/state-editable/domain-rules.md`
- [ ] `docs/state-editable/api-surface.md`
- [ ] `docs/state-editable/decision-log.md`
- [ ] `docs/state-editable/known-gaps.md`
- [ ] `docs/state-editable/changelog.md`
- [ ] `docs/reference-editable/setup.md`
- [ ] `docs/reference-editable/getting-started.md`
- [ ] `docs/reference-editable/how-to-build.md`
- [ ] `docs/reference-editable/telemetry.md`
- [ ] `docs/reference-editable/faq.md`
- [ ] `docs/reference-editable/troubleshooting.md`

### Review and trim (template defaults, often project-specific)

- [ ] `.codex/config.toml` — set the real Codex model; trim `shell_environment_policy.include_only` to only the env vars this project uses
- [ ] `.codex/rules/default.rules` — remove the AWS, CloudFormation, Lambda, Terraform, npm, dotnet, or pytest blocks that do not apply to this project
- [ ] `.claude/settings.json` — trim `permissions.allow` and env entries to this project's real needs
- [ ] `.claude/permissions.md` — remove stack-specific entries that do not apply
- [ ] `docs/policy/*` — replace the cashless-payments / wallet / card / AWS example terminology with project-appropriate examples (search for "example" markers added in the policy files)
- [ ] `.agents/skills-editable/` — keep only the seed skill folders that match this project; delete the rest; populate `SKILL.md` as real patterns emerge (see `.agents/skills-editable/README.md`)

### Verify before first commit

- [ ] internal markdown links resolve (no stale paths left over)
- [ ] `docs/templates/` is still the single home for templates (no duplicates reintroduced elsewhere)
- [ ] secrets, tokens, and customer-specific data have not been pasted into any doc or config
- [ ] `docs/state-editable/template-review-*.md` — delete or move to `work-editable/archive/` once the review findings have been applied

## Related Documents

- `AGENTS.md`
- `docs/reference-editable/getting-started.md`
- `docs/reference-editable/setup.md`
- `docs/operating-model/agent-workflow.md`
- `docs/operating-model/task-lifecycle.md`
- `docs/policy/coding-policy.md`
- `docs/policy/production-ready-criteria.md`
