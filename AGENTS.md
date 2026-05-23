# AGENTS.md

Project instructions for GitHub Copilot and other VS Code agents working in this repository.

## Project Overview

AWS infrastructure workshop using Terraform. Stacks are independent directories prefixed with a two-digit number, for example `01-networking-stack-ai`. The `00-remote-backend-stack-ai` stack, when present, is excluded from bulk operations.

## Workflow

- Prefer native Terraform commands for the stack you are changing.
- Validate with `terraform fmt` and `terraform validate` before broader changes.
- Use `terraform plan` before `terraform apply`.
- When a stack has per-environment variables, prefer `envs/*.tfvars` if present.
- Do not use community modules; use native `hashicorp/aws` resources only.

## Terraform Conventions

- Keep file names semantically grouped with dot-separated names, such as `vpc.tf`, `vpc.public-subnets.tf`, and `vpc.flow-logs.tf`.
- Use grouped object variables instead of many scalar variables.
- Keep resource identifiers singular and avoid repeating the resource type in the name.
- Place `count` or `for_each` first, and `tags` near the end of the block before `depends_on` or `lifecycle`.
- Prefer explicit, readable Terraform over abstractions that hide the AWS resources being created.

## Repository Structure

- `docs/` contains ADRs and implementation notes.
- `00-remote-backend-stack-ai/` provisions the remote S3 backend for Terraform state.
- `01-networking-stack-ai/` provisions the VPC networking foundation.

## Important Notes

- This repository already contains legacy agent guidance in `.copilot-agent-assets/`, but this file is the Copilot-native instruction source for the workspace.
- When making changes, keep them aligned with the approved ADRs in `docs/`.
- If a task touches AWS provider versions or service behavior, verify against the configured Terraform and AWS guidance before citing specifics.