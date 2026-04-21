# How to Build

## Purpose

This document explains how to build, validate, and prepare the project for local development, testing, and deployment.

This file is part of `docs/reference-editable/`, which means it must be customized per project. Contributors and agents must not assume the commands in this file are complete until they have been verified for the specific repository.

## Build Status

> Update this section for the project.

- Status: Draft
- Last reviewed:
- Reviewed by:
- Applies to components:
- Known gaps:

## Required Reading

Before building the project, read:

1. `README.md`
2. `AGENTS.md`
3. `docs/reference-editable/setup.md`
4. `docs/reference-editable/getting-started.md`
5. `docs/policy/testing-policy.md`
6. `docs/policy/git-ready-policy.md`
7. relevant task file under `tasks-editable/active/`, if building for a task

## Build Philosophy

Build instructions must be:

- repeatable
- environment-aware
- easy to follow
- safe for junior contributors
- clear about prerequisites
- clear about expected outputs
- clear about what to do when something fails

A contributor should not need hidden tribal knowledge to build the project.

## Project Components

> Update this table to match the project.

| Component | Type | Build Required | Notes |
|---|---|---|---|
| API | Application | Yes |  |
| Lambda functions | Serverless | Yes |  |
| Infrastructure | IaC | Yes |  |
| Shared library | Library | Yes |  |
| Documentation | Docs | No |  |

## Prerequisites

Before building, ensure the setup steps in `docs/reference-editable/setup.md` are complete.

Common prerequisites may include:

- Git
- Node.js / npm
- .NET SDK
- Python
- Docker
- AWS CLI
- configured AWS profile
- access to private package feeds
- required environment variables
- required local config files

## Environment Setup

Document any required environment setup here.

Examples:

```bash
export ENVIRONMENT=dev
export AWS_REGION=us-east-1
export AWS_PROFILE=<profile-name>
```

If using Windows PowerShell:

```powershell
$env:ENVIRONMENT="dev"
$env:AWS_REGION="us-east-1"
$env:AWS_PROFILE="<profile-name>"
```

Do not commit real secrets into this file.

## Install Dependencies

Document dependency installation commands per component.

### Node.js Example

```bash
npm install
```

### .NET Example

```bash
dotnet restore
```

### Python Example

```bash
pip install -r requirements.txt
```

### Docker Example

```bash
docker compose build
```

Update this section with the actual commands for the project.

## Build Commands

Document the build commands required for each component.

| Component | Command | Expected Result |
|---|---|---|
|  |  |  |

Examples:

```bash
npm run build
```

```bash
dotnet build
```

```bash
docker build -t <image-name> .
```

```bash
sam build
```

## Running Locally

Document how to run the application locally.

Examples:

```bash
npm run dev
```

```bash
dotnet run
```

```bash
sam local start-api
```

```bash
docker compose up
```

Include:

- local ports
- required environment variables
- mock dependencies
- local data requirements
- known limitations

## Testing Commands

Document the commands used to run tests.

Examples:

```bash
npm test
```

```bash
dotnet test
```

```bash
pytest
```

```bash
npm run test:integration
```

Testing expectations are defined in `docs/policy/testing-policy.md`.

## Infrastructure Validation

If the repository includes infrastructure, document validation commands here.

Examples:

```bash
aws cloudformation validate-template --template-body file://template.yaml
```

```bash
sam validate
```

```bash
terraform fmt -check
terraform validate
terraform plan
```

```bash
cfn-lint template.yaml
```

Infrastructure validation must confirm more than syntax where possible. It should also support confidence that resources, parameters, permissions, and outputs are configured correctly.

## Deployment Build or Package Steps

Document how deployable artifacts are produced.

Examples:

```bash
npm run package
```

```bash
dotnet publish -c Release
```

```bash
sam package
```

```bash
docker build -t <image-name>:<tag> .
```

Include:

- artifact location
- naming convention
- environment-specific differences
- version/tag expectations
- whether the artifact is used by CI/CD

## API Verification After Build

If the build produces an API or endpoint, document smoke checks.

Examples:

```bash
curl <health-endpoint>
```

```bash
curl -X POST <endpoint> -H "Content-Type: application/json" -d '{}'
```

Document expected status codes and response shapes where safe.

## Lambda or Serverless Verification

If the build includes Lambda or serverless components, document how to verify handlers.

Examples:

```bash
sam local invoke <function-name> -e events/sample-event.json
```

```bash
aws lambda invoke --function-name <function-name> response.json
```

Include expected output and known limitations.

## Instance-Based Service Verification

If the application runs on instances, containers, or ECS, document how to verify:

- container starts
- service binds to the expected port
- health check passes
- logs appear
- dependency access works
- environment variables are loaded

## Build Outputs

Document expected outputs.

| Output | Location | Purpose |
|---|---|---|
|  |  |  |

Examples:

- compiled binaries
- deployment packages
- Docker images
- CloudFormation packaged templates
- generated API schemas
- test reports
- coverage reports

## Common Build Issues

Document common issues and fixes.

| Issue | Likely Cause | Fix |
|---|---|---|
|  |  |  |

Examples:

- dependency install fails
- AWS credentials missing
- private package feed access denied
- environment variable missing
- Docker daemon not running
- template validation fails
- test dependency unavailable

## Build Evidence

When build verification is part of a task, acceptable evidence may include:

- successful build output
- successful test output
- successful infrastructure validation output
- successful local run screenshot or output
- successful smoke test response
- generated artifact confirmation
- explanation of skipped build steps

Evidence expectations are defined in `docs/operating-model/evidence-standard.md`.

## Agent Instructions

Agents using this file must:

- verify whether commands are current before relying on them
- update this file when build commands or outputs change
- avoid inventing commands as final truth without validation
- record skipped build or validation steps in the task file
- update known gaps if build instructions are incomplete
- preserve clear examples for humans

## Human Contributor Instructions

Human contributors should update this file when:

- dependencies change
- build commands change
- project structure changes
- local run steps change
- infrastructure validation changes
- packaging or deployment artifacts change
- repeated build issues are discovered

## Known Gaps

Document known build gaps here.

- 

## Related Documents

- `README.md`
- `AGENTS.md`
- `docs/reference-editable/setup.md`
- `docs/reference-editable/getting-started.md`
- `docs/reference-editable/telemetry.md`
- `docs/reference-editable/troubleshooting.md`
- `docs/policy/testing-policy.md`
- `docs/policy/git-ready-policy.md`
- `docs/operating-model/evidence-standard.md`
