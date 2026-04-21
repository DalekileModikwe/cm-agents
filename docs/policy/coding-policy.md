# Coding Policy

## Purpose

This document defines how code must be written, extended, reviewed, and maintained in this repository. Its purpose is to keep the codebase modular, explicit, maintainable, and friendly to both human contributors and coding agents.

This repository must optimize for long-term maintainability, junior readability, predictable structure, and safe extension over clever shortcuts or fast but fragile implementations.

This policy exists to ensure that contributors do not only make the code work, but make the repository easier to reason about, safer to change, and easier to mature over time.

## Scope

This policy applies to:

- application code
- Lambda functions
- shared libraries and helpers
- infrastructure-supporting code
- scripts used for build, deployment, or maintenance
- code generated or modified by agents
- temporary code that may later become permanent

This policy must be followed for both new work and changes to existing code.

## Required Reading

Before starting non-trivial work, contributors must read the following, where available:

1. `AGENTS.md`
2. `docs/operating-model/agent-workflow.md`
3. `docs/state-editable/current-implementation.md`
4. `docs/state-editable/target-architecture.md`
5. `docs/state-editable/domain-rules.md`
6. Relevant task file under `tasks-editable/active/`
7. Any policy file directly related to the task

If any of the required context is missing, stale, vague, or incomplete, contributors must update or clarify that context before implementing significant changes.

## Core Principle

The repository must be built and maintained in a way that allows contributors to understand what exists, why it exists, how it behaves, and how to extend it safely.

Working code is not enough.

Code must also be:

- understandable
- traceable
- explicit
- maintainable
- testable
- structured for future extension
- friendly to troubleshooting
- friendly to junior contributors
- suitable for safe iterative maturity

## Contributor Mindset

### Think architecturally first

Contributors must think about the architecture before editing code.

Before changing implementation, contributors must consider:

- where the responsibility should live
- whether the change increases or reduces coupling
- whether logic is being duplicated
- whether a reusable abstraction is more appropriate
- whether configuration is being centralized correctly
- whether the change fits current architecture or target architecture
- whether the change introduces future migration pain
- whether the change makes the repository clearer or noisier

Code must not be added in isolation from the wider structure of the repository.

### Prefer maturity over convenience

A convenient implementation is acceptable only when the trade-off is understood, documented, and intentionally accepted.

Contributors must question whether a convenient shortcut:

- creates duplication
- increases fragility
- hides logic
- makes future refactoring harder
- introduces hard-coded behavior
- prevents observability
- prevents safe scaling of the implementation

### Push back before proceeding blindly

Contributors must not follow instructions blindly when those instructions appear to conflict with architecture, policy, maintainability, or long-term repository health.

Contributors are expected to challenge weak approaches and raise concerns when:

- the task creates avoidable technical debt
- the requested implementation conflicts with existing policy
- the change would make the codebase harder to understand
- the change would create unnecessary one-off behavior
- the change introduces duplicated or scattered logic
- the change leaves stale documentation or stale code behind

Pushback is part of responsible contribution.

### Optimize for developer quality of life

The repository must remain easy to navigate and easy to reason about.

Contributors must prefer:

- direct naming
- explicit flow
- small understandable units
- obvious placement of responsibilities
- readable files
- predictable directory structure
- maintainable code over clever code
- boring code over impressive code

A future contributor should be able to open a file and understand what is happening without unnecessary mental overhead.

## Implementation Rules

### Reuse before duplication

Contributors must actively look for opportunities to reuse existing logic before introducing new copies of similar logic.

Where shared behavior exists, contributors should prefer:

- shared helpers
- shared validation routines
- shared mapping logic
- shared constants
- shared configuration access
- reusable abstractions with clear purpose

Duplication is only acceptable when:

- the duplication is temporary and documented
- reuse would create worse coupling
- the logic is intentionally isolated for operational reasons
- a shared abstraction would add unnecessary complexity at the current stage

If duplication is introduced intentionally, the contributor must record why.

### Prefer explicit modular boundaries

Responsibilities should be separated clearly.

Code should be organized so that a reader can tell:

- what the unit does
- what it depends on
- what inputs it accepts
- what outputs it produces
- what validation occurs
- where errors are handled
- what side effects occur

Contributors must avoid large units that mix unrelated responsibilities unless that structure is explicitly temporary and documented.

### Avoid hard-coded values

Contributors must prefer:

- parameters
- configuration files
- environment variables
- defaults defined in a single deliberate location
- centralized constants where appropriate

Contributors must not scatter environment-specific or product-specific values through ad hoc hard-coded logic unless the change is temporary, justified, and documented.

### Write code for readability first

The repository is expected to support contributors with mixed experience levels. Code must therefore be readable and easy to trace.

Prefer:

- multiple clear steps over dense one-liners
- named variables over confusing inline expressions
- clear branching over compressed logic
- simple control flow over clever chaining
- direct structure over magical behavior

Compactness is not a goal by itself.

### Prefer predictable flow inside functions

As a default pattern, contributors should structure functions and handlers in an order that makes their intent easy to follow.

A preferred order is:

1. explain intent with comments where needed
2. validate inputs
3. handle exits or early failures
4. execute core behavior
5. handle external responses or downstream results
6. log meaningful context
7. return structured results

Not every function must use this exact shape, but function flow should feel deliberate and easy to trace.

### Keep files easy to scan

Files should be organized in a way that allows readers to find:

- public entry points
- constants and configuration
- helpers
- mappings
- validation
- core orchestration logic

Contributors must avoid files that become difficult to scan due to poor ordering, inconsistent naming, or mixed responsibilities.

## Comments and Documentation in Code

### Comments must explain intent

Comments must help a contributor understand:

- why the code exists
- what the code is trying to achieve
- important trade-offs
- constraints
- deficiencies
- non-obvious behavior
- temporary compromises

Comments must not merely narrate syntax that is already obvious from reading the code.

### Prefer planning comments before implementation

Where useful, contributors should write the intended structure of a function or block before fully implementing it.

This is encouraged when it improves clarity, especially for:

- complex handlers
- validation-heavy flows
- integrations
- external adapter logic
- recovery paths
- orchestration logic

This repository prefers intentional structure over improvisational code growth.

### Comments should help juniors and troubleshooters

A contributor opening the code should be able to understand:

- what the function is for
- what assumptions it makes
- how it may fail
- where its limitations are
- what to inspect during troubleshooting

Comments should be especially useful in areas that may be read by junior engineers, maintainers, or incident responders.

### Keep comments current

Stale comments are harmful.

If code changes, the contributor must ensure related comments remain correct. If a comment can no longer be trusted, it must be updated or removed immediately.

## Future-Oriented Thinking

Contributors must think beyond the immediate patch.

Before finishing a change, contributors must consider:

- whether the change makes future work easier or harder
- whether the change creates a clean extension point
- whether the change forces future copy-paste
- whether the change introduces one-off handling that should instead be generalized
- whether the change increases hidden complexity
- whether the repository remains lean and navigable afterward

Short-term delivery must not quietly create long-term confusion.

## Temporary Implementations

Temporary implementations are allowed when necessary, but only when they are treated as temporary deliberately.

Temporary work must be:

- clearly identifiable
- documented
- justified
- tracked for later review or removal

Contributors must not allow temporary code to masquerade as permanent architecture.

Where appropriate, add follow-up notes to:

- `docs/state-editable/known-gaps.md`
- `docs/state-editable/decision-log.md`
- relevant task files
- backlog items or TODO notes with explicit reasoning

## Staleness and Repository Cleanliness

Contributors must actively prevent the buildup of stale repository content.

This applies to:

- stale code
- stale comments
- stale configuration
- stale scripts
- stale infrastructure definitions
- stale references in documentation

If a contributor identifies something that should later be removed, simplified, or migrated, they should record it clearly with the reason.

The repository should remain lean, navigable, and intentional.

## Agent and Human Contributor Expectations

### For human contributors

Human contributors must not treat this policy as optional guidance. It defines how changes must be approached and evaluated.

### For agent contributors

Agents must:

- read relevant context before coding
- avoid assuming missing requirements
- update state files when code changes repository truth
- raise policy conflicts when encountered
- avoid closing tasks without required verification
- prefer maintainable and explicit implementation patterns
- avoid silently introducing shortcuts that conflict with this policy

If an agent identifies that this policy is incomplete, ambiguous, or obstructive, it must propose or apply a policy improvement in accordance with policy governance.

## Definition of Good Contribution

A good contribution in this repository is one that:

- solves the task
- aligns with architecture
- minimizes unnecessary duplication
- improves or preserves readability
- keeps behavior explicit
- documents important intent
- leaves the repository easier to maintain
- does not silently increase fragility
- does not leave stale context behind

## Anti-Patterns

The following are discouraged unless explicitly justified and documented:

- hard-coded environment behavior scattered through the code
- copy-paste forks of similar logic
- giant functions with mixed concerns
- clever code that reduces readability
- comments that merely restate syntax
- hidden coupling
- inconsistent naming
- magical defaults with unclear origin
- temporary code with no follow-up path
- finishing implementation without updating affected docs
- leaving stale code or comments in place

## When to Update This Policy

This policy should be updated when:

- repeated contributor mistakes reveal missing guidance
- the architecture matures in a way that changes coding expectations
- the repository adopts new structural patterns
- a policy rule is found to be harmful, incomplete, or unclear
- work repeatedly exposes the same preventable ambiguity

Policy updates must improve clarity, safety, and maintainability.

## Related Documents

- `AGENTS.md`
- `docs/operating-model/agent-workflow.md`
- `docs/operating-model/policy-governance.md`
- `docs/policy/comment-policy.md`
- `docs/policy/naming-conventions-policy.md`
- `docs/policy/testing-policy.md`
- `docs/policy/cleanliness-policy.md`
- `docs/state-editable/current-implementation.md`
- `docs/state-editable/target-architecture.md`
- `docs/state-editable/domain-rules.md`
