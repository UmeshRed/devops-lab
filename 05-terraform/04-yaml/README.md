# YAML: Terraform

Terraform itself uses HCL, not YAML. YAML can configure a CI workflow that runs Terraform, as in this GitHub Actions example:

```yaml
name: terraform-plan
on:
  pull_request:
permissions:
  contents: read
jobs:
  plan:
    runs-on: ubuntu-latest
    steps:
      - uses: actions/checkout@v4
      - run: terraform -chdir=infra init -backend=false
      - run: terraform -chdir=infra validate
```

The `infra` directory must contain the Terraform configuration. `-backend=false` keeps this validation example from initializing a remote backend, but provider plugins still need to be available. Indentation groups YAML values under their parent keys.

Before a workflow runs against real infrastructure, check the event scope, credentials, backend, and whether the job can apply changes. This example only initializes and validates; it does not apply infrastructure.
