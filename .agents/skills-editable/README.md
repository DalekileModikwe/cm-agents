# Skills

## Purpose

This folder contains reusable agent skills for the project.

A skill is a focused, repeatable workflow — not a one-off task. A task describes a specific piece of work to do now; a skill describes how a recurring class of work should be done well, every time.

Use the skill template at `docs/templates/skill-template.md` as the starting point for any new skill.

## How Skills Grow in This Repository

Skills are not meant to be designed up front and then left alone. They are meant to grow organically out of real work.

The recommended rhythm is:

1. Start with an empty or near-empty skills folder. The subdirectories here (`add-endpoint/`, `split-lambda/`, `run-test-audit/`, and so on) are seed suggestions, not requirements. Keep the ones that match this project, delete or ignore the ones that do not.
2. As you execute tasks, watch for patterns. If you find yourself (or an agent) doing the same kind of work more than once — adding an endpoint, splitting a Lambda, running a test audit, investigating with AWS CLI, reviewing costs, refreshing state docs, proposing a policy change — that is a candidate skill.
3. When the pattern is clear enough to capture, create `<skill-name>/SKILL.md` from the template and write down the workflow. Keep it short, imperative, and honest about what the agent actually does, not what you wish it did.
4. Review and refine skills as you use them. If an agent keeps making the same mistake inside a skill, the skill is missing a step or a warning. Update it.
5. Over time, the skills folder becomes the first place an agent looks when picking up a task. The goal is that for most recurring work there is already a relevant skill, so the agent does not have to reinvent the approach.

In other words: the skills catalogue is a living record of what this project already knows how to do well. It should always reflect current practice, and it should grow alongside the project, not ahead of it.

## Seed Directories

The following skill directories are intentionally empty. They exist as naming suggestions for common project needs. Keep the ones you plan to fill in, and delete the ones that do not apply to this project.

- `add-endpoint/`
- `split-lambda/`
- `run-test-audit/`
- `aws-cli-investigation/`
- `deploy-infrastructure/`
- `cost-review/`
- `update-state-docs/`
- `propose-policy-update/`

None of these are required. If the project is not a Lambda project, `split-lambda/` is noise. If the project does not use AWS, `aws-cli-investigation/` and `deploy-infrastructure/` are noise. Treat this list as a menu, not a specification.

## Creating a New Skill

1. Copy `docs/templates/skill-template.md` to `.agents/skills-editable/<skill-name>/SKILL.md`.
2. Fill in metadata, description, when to use, required reading, workflow, and expected outputs.
3. Link the skill from any task that uses it, so future agents can find the pattern.
4. Add `references/`, `scripts/`, or `assets/` subfolders only if you have real content for them. Empty subfolders are clutter.

## Maintaining Skills

Skills should be reviewed when:

- the skill is used and an agent is confused or makes a mistake
- the underlying policy, state, or tooling changes
- the skill's required reading becomes stale
- the project acquires a better way of doing the work

Stale skills are worse than missing skills because they mislead confidently. If a skill is no longer accurate and cannot be updated quickly, mark it `Status: Deprecated` in the metadata or delete it.

## Relationship to Tasks

Tasks live in `tasks-editable/`. Skills live here. The expected loop is:

- A task describes what is being done now.
- A skill describes how that class of work is done.
- A task that matches an existing skill should reference that skill in its "required reading" section.
- A task that reveals a new repeatable pattern should end with a note to create a new skill, or create one directly.

If you find you have many tasks but no skills, the repository is not yet capturing its own knowledge. That is the gap this folder exists to close.

## Related Documents

- `docs/templates/skill-template.md`
- `AGENTS.md`
- `docs/operating-model/agent-workflow.md`
- `docs/operating-model/task-lifecycle.md`
