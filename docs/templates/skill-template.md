# Skill Template

> Intended location:
>
> `.agents/skills-editable/<skill-name>/SKILL.md`

## Purpose

Use this template to create a reusable agent skill.

A skill is a focused, reusable workflow that helps an agent perform a specific class of work consistently. It is not a single task. A task describes one piece of work to do now; a skill describes how to do a repeatable type of work well.

Examples of skills:

- add an API endpoint
- split a Lambda function
- run test and audit checks
- investigate with AWS CLI
- deploy infrastructure
- perform cost review
- update state docs
- propose a policy update

## Folder Structure

Recommended skill structure:

```text
.agents/
└─ skills-editable/
   └─ <skill-name>/
      ├─ SKILL.md
      ├─ references/
      │  └─ README.md
      ├─ scripts/
      │  └─ README.md
      └─ assets/
         └─ README.md
```

Minimum required structure:

```text
.agents/
└─ skills-editable/
   └─ <skill-name>/
      └─ SKILL.md
```

## Naming Rules

Skill folder names should be:

- lowercase
- hyphen-separated
- action-oriented
- specific enough to describe the workflow

Good examples:

- `add-endpoint`
- `split-lambda`
- `run-test-audit`
- `aws-cli-investigation`
- `deploy-infrastructure`
- `cost-review`
- `update-state-docs`
- `propose-policy-update`

Avoid:

- `misc`
- `helper`
- `do-work`
- `general-dev`
- `project-stuff`

---

# <Skill Name>

## Metadata

- Skill name:
- Skill folder:
- Version:
- Owner:
- Last reviewed:
- Status: Draft / Active / Deprecated
- Applies to:
- Related policies:
- Related state docs:

## Description

Describe what this skill does in one concise paragraph.

The description should be clear enough for an agent to know when to use this skill.

Example:

Use this skill when adding, changing, or reviewing an API endpoint. It guides the agent through reading API context, checking domain rules, updating implementation, verifying request/response behavior, updating examples and schemas, and recording evidence.

(The "API endpoint" framing is illustrative. Replace the description with a project-appropriate scope when creating a real skill from this template.)

## When to Use This Skill

Use this skill when:

- 
- 
- 

Examples:

- adding a new endpoint
- changing request or response behavior
- updating validation
- updating endpoint documentation
- adding endpoint tests

## When Not to Use This Skill

Do not use this skill when:

- 
- 
- 

Examples:

- the task is purely documentation-only
- the task is infrastructure-only
- another more specific skill applies

## Required Inputs

Before using this skill, the agent must identify or gather:

- active task file
- target component or endpoint
- affected environment
- expected outcome
- definition of done
- evidence required
- constraints
- delivery posture
- relevant business/domain rules
- relevant architecture context

If required inputs are missing, the agent must pause and clarify or update the relevant `*-editable` files before implementation.

## Required Reading

The agent must read the following before execution:

- `AGENTS.md`
- `docs/operating-model/agent-workflow.md`
- `docs/operating-model/task-lifecycle.md`
- relevant task file under `tasks-editable/active/`
- relevant policy files under `docs/policy/`
- relevant state files under `docs/state-editable/`

Skill-specific required reading:

- 
- 
- 

## Relevant Policies

List policies that usually apply.

Examples:

- `docs/policy/coding-policy.md`
- `docs/policy/configuration-centralization-policy.md`
- `docs/policy/comment-policy.md`
- `docs/policy/naming-conventions-policy.md`
- `docs/policy/logging-policy.md`
- `docs/policy/testing-policy.md`
- `docs/policy/git-ready-policy.md`
- `docs/policy/cleanliness-policy.md`
- `docs/policy/production-ready-criteria.md`

## Relevant State Docs

List state docs this skill may read or update.

Examples:

- `docs/state-editable/architecture.md`
- `docs/state-editable/current-implementation.md`
- `docs/state-editable/target-architecture.md`
- `docs/state-editable/api-surface.md`
- `docs/state-editable/domain-rules.md`
- `docs/state-editable/known-gaps.md`
- `docs/state-editable/changelog.md`
- `docs/state-editable/decision-log.md`

## Expected Outputs

By the end of this skill, the agent should produce:

- implementation changes where applicable
- updated documentation where repository truth changed
- test or validation evidence
- known gaps if any were discovered
- task completion notes
- follow-up tasks where required

## Workflow

Use imperative, step-by-step instructions.

### Step 1: Understand the Task

- Read the active task file.
- Identify the requested outcome.
- Identify affected components.
- Identify constraints and delivery posture.
- Identify required evidence.
- Check for ambiguity or missing context.

If the task is not clear enough, stop and clarify before making implementation changes.

### Step 2: Load Relevant Context

- Read required policy files.
- Read relevant state docs.
- Check current implementation.
- Check target architecture.
- Check domain rules.
- Check known gaps.
- Check relevant examples or schemas.

Do not assume context from memory.

### Step 3: Plan the Work

Create a short plan that includes:

- files to inspect
- files likely to change
- validation approach
- testing approach
- docs likely to update
- known risks
- assumptions

### Step 4: Execute the Work

Perform the task according to repository policies.

Rules:

- keep changes scoped
- prefer maintainable implementation
- avoid unnecessary duplication
- centralize configuration
- avoid hard-coded environment values
- preserve or improve readability
- keep examples and schemas current
- avoid creating stale docs

### Step 5: Verify the Work

Run or define verification appropriate to the task.

Examples:

- unit tests
- integration tests
- API tests
- infrastructure validation
- build checks
- deployment checks
- log checks
- alarm checks
- manual verification

If verification cannot be run, state why and record the limitation.

### Step 6: Update Repository Context

Update affected docs where repository truth changed.

Possible updates:

- current implementation
- target architecture
- API surface
- domain rules
- known gaps
- changelog
- troubleshooting
- telemetry
- setup or build docs
- examples or schemas

### Step 7: Record Evidence

Record evidence in the task file or supporting evidence file.

Evidence should include:

- what was verified
- how it was verified
- expected result
- actual result
- skipped checks
- known gaps
- follow-up required

### Step 8: Completion Review

Before declaring completion, confirm:

- task definition of done is satisfied
- evidence is present
- state docs are not stale
- examples and schemas are updated if affected
- tests or validations are complete or skipped with explanation
- known gaps are recorded
- change is Git-ready
- temporary work is archived, promoted, or removed

## Decision Rules

Use these rules when choosing an approach.

### Prefer

- clear, maintainable implementation
- explicit steps
- centralized configuration
- reusable helpers where appropriate
- documented trade-offs
- small, reviewable changes
- evidence-backed completion

### Avoid

- broad unrelated changes
- hidden assumptions
- hard-coded environment values
- unnecessary cleverness
- undocumented temporary shortcuts
- stale examples or schemas
- closing work without verification

## Policy Conflict Handling

If this skill reveals a conflict with policy:

1. identify the policy
2. describe the conflict
3. decide whether to comply, request clarification, propose an exception, or propose a policy update
4. record the decision in the task file
5. update `docs/state-editable/decision-log.md` or `docs/state-editable/known-gaps.md` if needed

## References

Use the `references/` folder for supporting material that is useful but too detailed for `SKILL.md`.

Recommended references:

- `references/examples.md`
- `references/checklist.md`
- `references/common-errors.md`
- `references/project-notes.md`

Guidance:

- keep references directly linked from `SKILL.md`
- avoid deep reference chains
- avoid hiding required instructions only in references
- keep references concise and task-relevant

## Scripts

Use the `scripts/` folder only for deterministic or repetitive actions that are safer as code than as instructions.

Examples:

- validation scripts
- report generation
- cost calculation helpers
- formatting helpers
- test runners
- evidence collection helpers

Rules:

- scripts must be readable
- scripts must not require secrets in plain text
- scripts must not make risky changes without clear warning
- scripts must include usage instructions
- scripts should be reviewed before use

## Assets

Use the `assets/` folder for static supporting files.

Examples:

- diagrams
- sample payloads
- screenshots
- seed templates
- reference JSON files

Assets should not contain secrets or sensitive production data.

## Security Rules

This skill must not instruct agents or humans to:

- paste secrets into chat
- commit credentials
- expose tokens in logs
- run unknown scripts without review
- bypass approval for risky actions
- send sensitive data to external systems
- make destructive production changes without explicit approval

## Skill Maintenance

Update this skill when:

- agents repeatedly make mistakes in this workflow
- the repository structure changes
- required reading changes
- policies change
- verification expectations change
- better examples are discovered
- scripts or references become stale

## Skill Test Prompts

Use these prompts to test whether the skill is triggered appropriately.

### Should Trigger

- 
- 
- 

### Should Not Trigger

- 
- 
- 

## Review Checklist

Before activating this skill, confirm:

- [ ] skill has one clear job
- [ ] description clearly explains when to use it
- [ ] required inputs are listed
- [ ] required reading is listed
- [ ] workflow is step-by-step and imperative
- [ ] outputs are clear
- [ ] verification expectations are included
- [ ] evidence expectations are included
- [ ] policy conflict handling is included
- [ ] security risks are addressed
- [ ] references are shallow and directly linked
- [ ] scripts, if any, are reviewed and safe
