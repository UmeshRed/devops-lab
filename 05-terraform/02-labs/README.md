# Labs: Terraform

Inspect the local Terraform CLI without creating infrastructure.

## Prerequisites

- Terraform installed on the workstation.
- A terminal. No cloud account is required for this check.

## Steps

1. Run `terraform version`.
2. Expected result: Terraform prints its CLI version and platform.
3. If you have a disposable local project, enter its configuration directory and run `terraform fmt -check` followed by `terraform validate` after `terraform init -backend=false`.
4. Review any validation error before changing configuration.

## Cleanup

The version check creates no files or infrastructure. If you initialized a disposable project, `terraform init` may create `.terraform/` and a lock file; keep the lock file with reviewed configuration, and remove the disposable project directory when done. Never remove a shared state file as cleanup.
