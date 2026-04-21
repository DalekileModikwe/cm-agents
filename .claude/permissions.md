# Claude Code Permissions

## Purpose

This file is the human-readable companion to `.claude/settings.json`.

It explains the intent behind the `permissions` block in `settings.json` so
that humans and agents can understand why a command is in `allow`, `ask`,
or `deny` before adding, removing, or trusting it.

This file is the Claude-facing peer of `.codex/rules/default.rules`. Keep
the two in sync on intent (what is safe vs. what must be approved), even
though the file formats differ.

## Posture

The default posture for this project is:

- read-only inspection of the working tree is safe
- mutating Git state requires approval
- installing dependencies requires approval
- running tests or builds requires approval (test scripts can execute
  arbitrary project code)
- deploying or destroying infrastructure requires approval
- invoking cloud resources (for example, Lambda) requires approval
- shell wrappers that can hide compound commands require approval
- reading `.env`, secret files, private keys, and similar is denied

## Allowed Commands

The `allow` list in `settings.json` covers safe, read-only inspection:

- `git status`, `git diff`, `git log`, `git show`
- `rg`, `find`, `ls`, `cat`
- reads, edits, and writes inside the project directory

These do not mutate external state and are safe for routine use.

## Ask-Before-Running Commands

The `ask` list covers anything that:

- changes Git history or the remote
- installs packages or executes lifecycle scripts
- runs tests or builds (which execute project code)
- deploys, mutates, or destroys infrastructure
- invokes cloud resources (Lambda, log queries, etc.)
- wraps other commands through a shell (`bash -lc`, `sh -c`, `zsh -c`)
- destructively removes files (`rm`, `rmdir`)

Claude must surface these commands for explicit approval before running
them, even if the task seems routine.

## Denied Reads

The `deny` list blocks reading common secret-bearing paths:

- `.env`, `.env.*`
- any path under `secrets/`
- `*.pem`, `*.key`

If a project uses different conventions (for example, `config/*.secret`),
extend the deny list accordingly.

## Per-Project Customization

The EXAMPLE lists in `settings.json` include entries for AWS, .NET, and
Node. Trim them to only the commands this project actually uses. Treat
unused entries as noise — they add no value and risk accidentally matching
unrelated commands.

## What Not To Do

Do not:

- add broad wildcards like `Bash(*)` to `allow`
- paste secrets, tokens, or credentials into `settings.json` or this file
- silently move a risky command from `ask` to `allow` without recording
  the reasoning
- remove the `deny` entries for secret-bearing paths unless the project
  genuinely stores them elsewhere and the new location is also denied

## Related Documents

- `.claude/settings.json`
- `.claude/README.md`
- `.codex/rules/default.rules`
- `.codex/config.toml`
- `AGENTS.md`
- `docs/policy/git-ready-policy.md`
- `docs/policy/cleanliness-policy.md`
