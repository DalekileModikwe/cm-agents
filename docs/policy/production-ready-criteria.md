# Production-Ready Criteria Policy

## Purpose

This document defines the minimum criteria that must be satisfied before a change, feature, service, workflow, or infrastructure component can be considered production-ready.

The goal is to ensure that production work is not judged only by whether it functions, but also by whether it is safe, observable, maintainable, supportable, and aligned with repository standards.

Production readiness is a release quality standard, not just a coding milestone.

---

## Core Principle

Something is production-ready only when it can be deployed, operated, monitored, supported, and changed with acceptable confidence and acceptable risk.

Working behavior alone is not enough.

---

## Scope

This policy applies to:

- application features
- APIs
- Lambda and serverless workloads
- instance-based services
- background jobs
- infrastructure changes
- integrations with third-party systems
- deployment workflows
- security-sensitive changes
- changes that alter production behavior directly or indirectly

---

## Minimum Production-Ready Standard

Before work is considered production-ready, contributors must confirm that it is:

- functionally correct
- sufficiently tested
- observable
- operationally supportable
- documented
- appropriately secured
- configurable without unsafe hard-coding
- reviewable and maintainable
- aligned with current architecture and target architecture
- clear about known limitations and accepted risks

---

## Functional Readiness

The implementation must satisfy the intended task and expected behavior.

Contributors must confirm:

- success paths behave correctly
- failure paths have been considered
- inputs are validated appropriately
- response behavior is explicit and consistent
- side effects are understood
- integration behavior is known
- critical business rules are enforced

A feature must not be treated as production-ready if it only works in ideal conditions.

---

## Testing Readiness

Production-ready work must be tested at the level appropriate to the change.

Examples include:

- unit tests
- integration tests
- endpoint tests
- infrastructure validation
- permission validation
- failure-path testing
- manual validation for critical paths where automation is not yet available

Contributors must verify at least the most important success and failure scenarios.

Examples of expected behavior to validate may include:

- valid requests succeed
- invalid requests fail safely with expected 4xx outcomes
- unexpected failures surface cleanly with expected 5xx handling
- retries or recovery behavior work as designed
- environment-specific behavior is correct
- deployment outputs and resource bindings are correct

Coverage targets such as 80 percent may be used as a guide, but meaningful test coverage matters more than empty percentage achievement.

---

## Logging and Observability Readiness

Production-ready work must be observable.

Contributors must ensure:

- important behavior is logged
- failures are logged with useful context
- logs avoid sensitive data
- critical flows emit meaningful telemetry where appropriate
- operational metrics can be inspected
- alerts exist for important failure conditions where needed

Examples may include (the `repeated payment failures` example is illustrative — replace with project-appropriate business-flow alarms):

- alarms for elevated 5xx errors
- alarms for repeated payment failures
- metrics for latency, throughput, retries, or downstream dependency failures
- dashboards or log queries that support incident response

If a production issue occurs, responders should have a reasonable chance of diagnosing it from the available telemetry.

---

## Security and Access Readiness

Production-ready work must not weaken the security posture of the repository or deployed environment.

Contributors must confirm:

- secrets are not hard-coded
- access control has been considered
- authentication and authorization requirements are respected
- sensitive operations are appropriately protected
- sensitive data is not logged
- permissions are no broader than necessary where practical
- externally exposed behavior has been assessed appropriately

Security gaps must not be hidden inside otherwise functional work.

---

## Configuration Readiness

Production-ready work must have clean configuration behavior.

Contributors must ensure:

- environment-specific values are not scattered in code
- configuration is centralized appropriately
- secrets are stored securely
- defaults are explicit
- production behavior can be adjusted without code edits where appropriate
- configuration names are clear and consistent

Work that depends on hidden hard-coded values is not production-ready.

---

## Deployment and Rollout Readiness

The path to deployment must be understood.

Contributors must confirm:

- the deployment approach is known
- the deployment can be repeated safely
- infrastructure dependencies are understood
- rollback or recovery thinking exists where appropriate
- migration or compatibility impacts are known
- monitoring exists for early detection after release where needed

For incremental rollouts or temporary coexistence of old and new implementations, the transition path must be documented.

---

## Documentation Readiness

Production-ready work must leave the repository in a trustworthy state.

Contributors must update the relevant project documentation when repository truth changes.

This may include:

- `docs/state-editable/current-implementation.md`
- `docs/state-editable/target-architecture.md`
- `docs/state-editable/api-surface.md`
- `docs/state-editable/domain-rules.md`
- `docs/state-editable/known-gaps.md`
- `docs/state-editable/changelog.md`
- setup, build, troubleshooting, FAQ, or telemetry docs where relevant
- task files and evidence notes where relevant

### Examples, Schemas, and Reference Artifacts Must Be Current

Production-ready work also requires supporting examples and reference material to remain current.

Contributors must review and update, where applicable:

- example payloads
- sample requests and responses
- schema examples
- API examples
- setup examples
- integration examples
- infrastructure examples
- diagrams that reflect the implementation
- troubleshooting examples

Stale examples and stale schemas are harmful because they make the repository appear correct while misleading contributors and operators.

A feature is not fully production-ready if the code is updated but the supporting examples and schemas now describe old behavior.

---

## Operational Support Readiness

Production-ready work must be supportable by another contributor or operator.

Contributors must ensure that someone else can reasonably answer:

- what this component does
- how it is configured
- how to verify it works
- how it fails
- where to inspect logs and metrics
- what to do when it breaks
- what known limitations still exist

A production-ready implementation must not depend on undocumented tribal knowledge.

---

## Compatibility and Migration Readiness

If the work changes contracts, structure, deployment shape, or behavior, the contributor must confirm that compatibility and migration impact have been considered.

Examples include:

- old versus new endpoints
- temporary parallel stacks
- schema changes
- data shape changes
- client compatibility expectations
- phased migration requirements

Production-ready work must be honest about whether it is:

- backward compatible
- partially compatible with caveats
- intentionally versioned
- dependent on a migration plan

---

## Cleanliness and Repository Health Readiness

Production-ready work must align with repository cleanliness.

Contributors must ensure that the work does not leave behind:

- stale docs
- stale examples
- dead code
- misleading comments
- temporary scaffolding with no follow-up path
- duplicated configuration with no explanation
- confusing parallel implementations without documentation

Production readiness includes repository trustworthiness, not just runtime trustworthiness.

---

## Known Gaps and Accepted Risks

Production-ready work does not require perfection, but it does require honesty.

If there are known limitations, contributors must document them clearly.

Examples include:

- partial observability
- deferred cleanup
- temporary duplication
- known cost trade-offs
- incomplete automation
- phased migration dependencies
- manual operational steps that still exist

Known gaps must be recorded in the appropriate state or task files and must not be hidden.

---

## Agent and Human Contributor Expectations

### Human contributors must:

- avoid declaring work production-ready prematurely
- verify that documentation and examples are current
- ensure operational supportability exists
- make known risks explicit

### Agent contributors must:

- verify more than just implementation completion
- check whether docs, examples, and schemas became stale
- assess observability, testing, and configuration readiness
- avoid marking work production-ready when significant requirements remain unresolved
- record known gaps clearly when full readiness is not yet achieved

Agents must not confuse "implemented" with "production-ready."

---

## Production-Ready Review Questions

Before declaring work production-ready, contributors should ask:

- Does it behave correctly for both normal and failure conditions?
- Is it tested appropriately for the change?
- Can it be observed and supported in production?
- Are logs, metrics, and alarms sufficient?
- Is configuration centralized and safe?
- Are security expectations respected?
- Are examples, schemas, and diagrams current?
- Are current and target state docs aligned with reality?
- Are known gaps explicitly recorded?
- Can another contributor safely operate or extend this?

If the answer is no to a critical question, the work is not yet production-ready.

---

## Anti-Patterns

The following are not production-ready behaviors:

- shipping without meaningful failure-path validation
- shipping with weak or missing observability
- leaving stale examples or outdated schemas
- relying on hard-coded production values
- expecting tribal knowledge to fill documentation gaps
- omitting alerts for important failures
- hiding known operational risk
- leaving versioning or migration impact unclear
- treating cleanup debt as invisible

---

## Definition of Production-Ready Work

Production-ready work is work that:

- behaves correctly
- is sufficiently verified
- is observable and supportable
- is documented honestly
- respects security and configuration standards
- keeps examples and schemas current
- makes known risks explicit
- can be operated with reasonable confidence

---

## When to Update This Policy

This policy should be updated when:

- production incidents reveal missing readiness expectations
- repeated release issues expose gaps in guidance
- operational patterns mature
- observability or testing expectations change
- contributors repeatedly miss updates to examples, schemas, or supporting docs

---

## Related Documents

- `docs/policy/coding-policy.md`
- `docs/policy/configuration-centralization-policy.md`
- `docs/policy/logging-policy.md`
- `docs/policy/testing-policy.md`
- `docs/policy/git-ready-policy.md`
- `docs/policy/cleanliness-policy.md`
- `docs/operating-model/evidence-standard.md`
- `docs/state-editable/current-implementation.md`
- `docs/state-editable/target-architecture.md`
- `docs/state-editable/known-gaps.md`
- `docs/state-editable/changelog.md`
