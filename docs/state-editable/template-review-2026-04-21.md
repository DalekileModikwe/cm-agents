# Template Review — Logic Gaps and Recommended Fixes

Reviewed on: 2026-04-21
Reviewer: Claude (Cowork)
Scope: every file in `C:\Users\Dalekile Modikwe\Desktop\agents`, evaluated as a reusable project template.

## Verdict

The operating model, policy set, and workflow philosophy are strong and internally coherent. However, the template as it stands will mislead new projects because the documentation, the folder listing, and the actual files on disk disagree with each other in several places. A few pieces of content are also silently project-specific (cashless-payments / AWS) in documents that are framed as generic. None of this is catastrophic; all of it is fixable, and most of it is small.

## Critical Bugs (fix before copying to any new project)

### 1. `.agents/skills` vs `.agents/skills-editable`

The folder on disk is `.agents/skills/`. README.md, AGENTS.md, `.codex/config.toml` (line 128), and `.agents/skills/skill-template.md` (line 5) all refer to `.agents/skills-editable/`. This violates the repo's own `-editable` convention and will confuse the first person who tries to follow the instructions.

Fix: rename the directory to `.agents/skills-editable/` OR strip `-editable` from the four referring documents. Pick one and make everything agree. Recommended: rename to `skills-editable/` because the convention is already documented and the rest of the repo commits to it.

### 2. `naming-conventions-policy.md` does not exist

README.md (line 83) and AGENTS.md (line 98) reference `naming-conventions-policy.md`. The actual file is `naming-conventions.md` (no `-policy` suffix). Every other policy file uses the `-policy.md` suffix, so this file is the odd one out.

Fix: rename the file to `naming-conventions-policy.md` so the actual file matches both the references and the convention. Also update `Folder and File structure.txt` line 28 and `docs/operating-model/policy-governance.md` line 280, which currently have the short form.

### 3. `troubleshooting.md` is in the wrong folder

README.md lists `troubleshooting.md` under `docs/reference-editable/`. Every doc that links to it (`faq.md`, `setup.md`, `how-to-build.md`, both task templates) points to `docs/reference-editable/troubleshooting.md`. But the actual file is at `docs/state-editable/troubleshooting.md`. So every one of those links is broken in a fresh clone.

Fix: move the file from `docs/state-editable/` to `docs/reference-editable/`, and correct `Folder and File structure.txt` line 44, which currently shows it under state-editable.

### 4. All eight example skill directories are empty

`.agents/skills/{add-endpoint,split-lambda,run-test-audit,aws-cli-investigation,deploy-infrastructure,cost-review,update-state-docs,propose-policy-update}/` all exist but contain zero files. There is a `skill-template.md` at the skills root, but no `SKILL.md` inside any of the example directories. README and AGENTS describe skills as a core mechanism, so the first agent that looks for one finds nothing.

Fix: either populate at least one or two canonical examples (recommended: `update-state-docs` and `propose-policy-update`, since those are the most generic) using `skill-template.md`, or delete the empty directories and explicitly list them as "examples to create later." Leaving empty-named scaffolds is worse than either option.

## Project-Specific Content Leaking into Template-Level Files

The following files are presented as generic policy, but contain cashless-payments-specific examples that will confuse a new project (e.g. a Rails app, a data-science repo, a documentation-only project):

- `docs/policy/naming-conventions.md` — examples use `walletBalance`, `paymentRequest`, `createWallet`, `validatePaymentRequest`, `assignCardToUser`.
- `docs/policy/testing-policy.md` — scenarios reference "create wallet", "top up card", "fare payment".
- `docs/policy/configuration-centralization-policy.md` — examples include `PAYMENT_API_BASE_URL`, `DYNAMODB_WALLET_TABLE`, `FEATURE_ENABLE_BNPL`.
- `docs/policy/logging-policy.md` — references "wallet ID, card ID", "payment-sensitive information".
- `docs/policy/production-ready-criteria.md` — alarm example is "repeated payment failures".
- `.agents/skills/skill-template.md` (line 39) — architecture prose describes "a cashless payments API that supports wallet creation, card creation, card assignment, wallet and card top-ups, and fare payment flows."
- `docs/reference-editable/faq.md` (line 55-56) — default answer to "what is this repository for?" describes a cashless payments system.

Fix: replace payment-domain examples with neutral ones (orders, users, sessions, retries, widgets) OR mark them explicitly with "Example (cashless payments) — replace per project." The latter is cheaper but the former is cleaner.

## AWS/CloudFormation/Lambda Hard-Coded into `.codex/`

`.codex/rules/default.rules` has roughly 14 rules for CloudFormation validation, Lambda invocation, CloudWatch logs, and Terraform. `.codex/config.toml` forwards `AWS_PROFILE`, `AWS_REGION`, `AWS_DEFAULT_REGION`, `DOTNET_ENVIRONMENT`, `ASPNETCORE_ENVIRONMENT`, and `NODE_ENV` unconditionally. None of this is labeled as "example" or "AWS-only."

A Python-only project, a Go microservice, a documentation repo, or an on-prem Kubernetes project will inherit AWS rules that do not apply and environment variables that do not exist. In the worst case, a Codex rule designed for CloudFormation fires on a completely unrelated command.

Fix: split the AWS rules into a clearly labeled section like `# --- AWS stack (keep only if this project uses AWS) ---`, and add a top-of-file comment telling the user to strip what does not apply. Same for the `include_only` env-var block.

## Stale Model Version

`.codex/config.toml` hardcodes `model = "gpt-5.4"` in five places (default, and four profiles). This is not a real model string and will silently break when a new project spins up Codex. It also encodes an OpenAI assumption into what otherwise reads as a tool-agnostic template.

Fix: either set it to a current supported model and comment that it should be reviewed, or set it to a placeholder like `# model = "<set per project>"`.

## Customization Checklist Is Incomplete

The "Project Customization Checklist" in README.md (lines 436-452) misses at least the following, every one of which a new project must actually edit:

- `docs/state-editable/decision-log.md`
- `docs/state-editable/known-gaps.md`
- `docs/state-editable/changelog.md`
- `docs/reference-editable/getting-started.md`
- `docs/reference-editable/telemetry.md`
- `docs/reference-editable/faq.md`
- `docs/reference-editable/troubleshooting.md`
- Policy example blocks (wallet/payment terminology → project terminology)
- `.codex/config.toml` model version
- `.codex/config.toml` `shell_environment_policy` (remove unused env vars)
- `.codex/rules/default.rules` (strip AWS/CFN/Lambda/Terraform rules if inapplicable)
- Decision on whether to keep or delete empty skill directories
- Decision on whether to keep or delete `.agents/skills/skill-template.md` after setting up skills

Fix: rewrite the checklist into three groups — "Must update" (project facts), "Review and trim" (tool config, example skills), "Verify links" (run a link check after customization). Also fix the typo/duplication — the current list has `domain-rules.md` listed but not `decision-log.md`, which reads like a copy-paste slip.

## Three Folder-Structure Documents That Disagree

There are three sources of truth for the folder structure, and no two of them agree.

| Thing | README.md | AGENTS.md | Folder and File structure.txt | Disk |
|-------|-----------|-----------|-------------------------------|------|
| skills folder | `skills-editable/` | `skills-editable/` | `skills/` | `skills/` |
| naming policy | `naming-conventions-policy.md` | `naming-conventions-policy.md` | `naming-conventions.md` | `naming-conventions.md` |
| `troubleshooting.md` | `reference-editable/` | not shown | `state-editable/` | `state-editable/` |
| `changelog.md` | `state-editable/` (shown) | not shown in diagram | `state-editable/` | `state-editable/` |

Fix: keep one canonical folder-structure diagram (README.md is the natural home) and have AGENTS.md and `Folder and File structure.txt` either reference it or be regenerated from a simple `tree` output. Maintaining three drifting copies is the root cause of most of the bugs above.

## Implicit Assumption: This Is a Code Repo

Every policy, workflow step, and completion criterion assumes code, tests, builds, infrastructure, deployments, and observability. There is no guidance for:

- documentation-only projects
- research projects
- ops/runbook repositories
- writing/content projects
- multi-repo "umbrella" workspaces

For many Cowork/agent use cases this is fine because those projects will still have code. But if the intent is to use this across "any project Claude helps with," that assumption needs to be stated, and ideally a lighter variant ("docs-only mode") should exist that skips coding-policy, testing-policy, build rules, etc.

Fix: add a paragraph at the top of README.md under "What This Repository Is For" that either scopes the template to software/cloud/infra work explicitly, or offers a short "lightweight variant" checklist (remove testing-policy, coding-policy, how-to-build.md, .codex/rules/default.rules AWS block, etc.).

## Smaller Issues Worth Cleaning Up

- `docs/templates/task-template.md` and `tasks-editable/templates/task-template.md` are duplicated. Pick one as canonical and have the other be a symlink or a short pointer. Two copies will drift.
- `.agents/skills/skill-template.md` duplicates the concept of `docs/templates/` but lives under `.agents/`. Either move it into `docs/templates/skill-template.md` or document why it sits outside.
- `docs/state-editable/*.md` placeholder files (architecture.md, current-implementation.md, setup.md, etc.) use "Fill this section in for the project" and similar phrases. Fine, but add a one-line "Status: TEMPLATE — replace before first use" banner so it is obvious they have not been customized yet.
- "Folder and File structure.txt" is plain text instead of Markdown. Convert it to `docs/reference-editable/folder-structure.md` or delete it; mixing plain `.txt` with a Markdown repo is a small smell and it is the least-visible source of truth today.
- Policy governance says material policy changes must follow `policy-governance.md`, but does not say whether dropping a whole policy (e.g. removing `testing-policy.md` for a non-code project) is a "material change." Clarify.

## Recommended Order of Fixes

If you only have time for one pass, do these four and the template will be in good shape for general reuse:

1. Pick one name — `skills-editable` or `skills` — and make the disk, README, AGENTS, Codex config, and skill template all agree.
2. Rename `naming-conventions.md` to `naming-conventions-policy.md` (or rename all the references — but the former is one file move vs. five file edits).
3. Move `troubleshooting.md` into `docs/reference-editable/` where every other doc expects it.
4. Mark the AWS/CFN/Lambda/payments content as "example — remove if not applicable" so it does not silently contaminate new projects.

The rest (checklist completeness, model version, empty skill dirs, duplicated templates, non-code guidance) can be done incrementally as you hit real projects that expose them.
