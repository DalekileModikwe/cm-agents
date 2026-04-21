# Setup

## Purpose

This document explains how to prepare a local or working environment for this repository.

This file is part of `docs/reference-editable/`, which means it is expected to be updated for each project. Contributors and agents must not assume this file is complete by default.

If setup details are missing, stale, or unclear, they must be clarified and updated before relying on them.

## Setup Status

> Update this section for the project.

- Status: Draft
- Last reviewed:
- Reviewed by:
- Applies to environments:
- Known gaps:

## Required Reading

Before setting up the project, read:

1. `README.md`
2. `AGENTS.md`
3. `docs/operating-model/agent-workflow.md`
4. `docs/reference-editable/getting-started.md`
5. `docs/reference-editable/how-to-build.md`, if available
6. relevant task file under `tasks-editable/active/`, if setup is being done for a task

## Prerequisites

List the required local tools, accounts, permissions, and environment access here.

Examples may include:

- Git
- Node.js / npm
- .NET SDK
- Python
- Docker
- AWS CLI
- AWS account access
- configured AWS profile
- access to required repositories
- access to required secrets or parameters
- local editor or IDE
- Postman or API testing tool

## Tool Versions

Document expected versions where relevant.

| Tool | Required Version | Notes |
|---|---:|---|
| Git |  |  |
| Node.js |  |  |
| .NET SDK |  |  |
| Python |  |  |
| Docker |  |  |
| AWS CLI |  |  |

## Repository Clone

Document how to clone the repository.

```bash
git clone <repository-url>
cd <repository-folder>
```

If the repository uses submodules, private package feeds, or additional setup steps, document them here.

## Environment Variables

Document required environment variables.

| Variable | Required | Example / Description | Source |
|---|---|---|---|
| `ENVIRONMENT` | Yes | `dev`, `qa`, `prod` | Local config / pipeline |
| `AWS_REGION` | Yes | `us-east-1` | Local config / pipeline |
|  |  |  |  |

Do not place real secrets in this file.

If a variable is sensitive, document where it comes from, not the value.

## Secrets and Parameters

Document required secrets and parameters without exposing their values.

Examples:

| Name / Path | Purpose | Environment | Source |
|---|---|---|---|
|  |  |  | AWS Secrets Manager |
|  |  |  | AWS SSM Parameter Store |

Rules:

- do not commit secrets
- do not paste tokens into examples
- use placeholder values only
- document how to retrieve values safely

## AWS Setup

If this project uses AWS, document the required AWS setup.

### AWS Profile

```bash
aws configure sso
# or
aws configure --profile <profile-name>
```

### Validate Access

```bash
aws sts get-caller-identity --profile <profile-name>
```

Expected result:

- account ID:
- role:
- region:

### Required AWS Permissions

Document the minimum permissions required for common work.

Examples:

- read logs
- deploy infrastructure
- read parameters
- read secrets
- invoke test endpoints
- inspect CloudFormation stacks
- inspect Lambda functions
- inspect API Gateway

## Local Configuration

Document any project-specific local configuration.

Examples:

- `.env`
- `appsettings.Development.json`
- local config JSON
- local AWS profile mapping
- local port configuration
- mock service configuration

## Dependency Installation

Document how to install dependencies.

Examples:

```bash
npm install
```

```bash
dotnet restore
```

```bash
pip install -r requirements.txt
```

Update this section with the real commands for the project.

## Database or Data Store Setup

Document setup for databases or data stores, if applicable.

Examples:

- local database setup
- DynamoDB local
- seed data
- migrations
- test data
- required tables
- required indexes

## Running Locally

Document how to run the project locally.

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

Update this section with project-specific commands.

## API Testing Setup

If applicable, document how to test APIs locally or against an environment.

Examples:

- base URLs
- Postman collection
- environment file
- required headers
- API key handling
- auth token setup
- common test payloads

Do not include real secrets or production-sensitive tokens.

## Infrastructure Setup

If infrastructure is part of the project, document how to prepare for infrastructure work.

Examples:

- required deployment account
- target environment
- CloudFormation parameters
- Terraform variables
- Service Catalog product setup
- deployment role
- validation command
- dry-run or change-set process

## Verification

After setup, contributors should verify that the environment works.

Examples:

```bash
npm test
```

```bash
dotnet test
```

```bash
aws sts get-caller-identity
```

```bash
curl <health-endpoint>
```

Record the expected result for this project.

## Common Setup Issues

Document common issues and fixes here.

| Issue | Cause | Fix |
|---|---|---|
|  |  |  |

## Setup Evidence

When setup is part of a task, acceptable evidence may include:

- successful dependency installation output
- successful build output
- successful test output
- successful AWS identity check
- screenshot or output of running service
- successful API health check
- notes confirming required tools and access

## Agent Instructions

Agents working with this file must:

- check whether setup instructions are complete before relying on them
- update this file if setup steps are discovered or corrected
- avoid inventing secrets or account-specific values
- use placeholders for sensitive details
- record setup blockers in the relevant task file

## Human Contributor Instructions

Human contributors should update this file when:

- setup commands change
- dependencies change
- required permissions change
- local environment requirements change
- onboarding pain points are discovered
- setup issues repeat across contributors

## Known Gaps

Document known setup gaps here.

- 

## Related Documents

- `README.md`
- `AGENTS.md`
- `docs/reference-editable/getting-started.md`
- `docs/reference-editable/how-to-build.md`
- `docs/reference-editable/troubleshooting.md`
- `docs/policy/configuration-centralization-policy.md`
- `docs/policy/testing-policy.md`
