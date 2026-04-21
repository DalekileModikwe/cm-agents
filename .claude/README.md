# `.claude/`

## Purpose

This folder contains Claude-agent-specific project configuration.

It is the Claude-facing peer of `.codex/`, which contains Codex-specific
configuration. The two folders do not replace each other — they sit side
by side so that a project can work with either agent (or both) without
churn.

## Files

- `settings.json` — Claude Code project settings, including the
  `permissions` block that controls which commands are allowed, must be
  approved, or are denied
- `permissions.md` — human-readable guidance for the `settings.json`
  permissions block; the Claude peer of `.codex/rules/default.rules`
- `README.md` — this file

## Where the Operating Contract Lives

Configuration in this folder only controls tool behavior. The shared
operating contract for agents lives elsewhere:

- `AGENTS.md` — root operating contract for all agents
- `docs/operating-model/` — workflow, task lifecycle, policy governance,
  evidence standards
- `docs/policy/` — engineering and repository rules
- `docs/state-editable/` — living project truth
- `.agents/skills-editable/` — reusable agent workflows

Claude and Codex both read those documents. Nothing in `.claude/` should
duplicate or override them.

## Customization

When copying this template into a new project:

- trim `settings.json` `permissions.allow` and `permissions.ask` to what
  the project actually uses (AWS? .NET? Node? Python? Terraform? Remove
  the entries that do not apply)
- update `permissions.md` to match the trimmed settings
- never commit secrets, tokens, credentials, or private environment
  values into any file in this folder

## Adding Other Agents

As other agents are adopted (for example `.cursor/`, `.aider/`, or a
tool-agnostic `.agent/`), follow the same pattern: give each agent its
own folder, keep agent-specific configuration scoped there, and keep the
shared operating contract in `AGENTS.md` and `docs/`.

## Related Documents

- `.claude/settings.json`
- `.claude/permissions.md`
- `.codex/config.toml`
- `.codex/rules/default.rules`
- `AGENTS.md`
- `README.md`
