# Terraform

Terraform describes infrastructure as configuration, compares it with provider state, and proposes changes before applying them. It can manage cloud resources and many other APIs through providers.

## ELI5: a building plan with a change preview

A blueprint says what a building should contain. Terraform's plan is a preview of construction or removal before the crew acts. Review the preview because infrastructure changes can affect real services and cost money.

```mermaid
flowchart LR
  Config[HCL configuration] --> Plan[terraform plan]
  Provider[Provider APIs] <--> Plan
  State[State mapping] <--> Plan
  Plan --> Apply[terraform apply]
  Apply --> Infra[Managed infrastructure]
```

## Safe local workflow

Run these commands inside a directory that contains Terraform configuration (`*.tf` files):

```bash
terraform fmt -check
terraform init
terraform validate
terraform plan
```

`fmt -check` reports formatting drift without changing files; `init` installs providers and configures the backend; `validate` checks configuration structure; `plan` previews changes. Do not run `apply` until the plan and target account are reviewed.

## Core concepts

Resources describe managed objects; data sources read existing objects; variables parameterize modules; outputs expose selected values. State maps configuration addresses to real resources and may contain sensitive values. A backend controls where state is stored and how teams coordinate changes.

## Production guidance

Use remote state with access control and locking, isolate environments, pin provider versions, review plans, protect state backups, and limit cloud credentials. Avoid manual console edits that create drift. Use imports or moved blocks deliberately when adopting or refactoring existing resources.

## Common failure

If a plan proposes replacement, inspect the exact attribute change and provider behavior before applying. If state is locked, confirm no active operation owns the lock; do not force-unlock someone else's run.

## Practice question

Why is state sensitive? It can include resource identifiers and values marked sensitive, so access and storage need protection.

## References

- [Terraform language](https://developer.hashicorp.com/terraform/language)
- [Terraform CLI](https://developer.hashicorp.com/terraform/cli)
- [Terraform state](https://developer.hashicorp.com/terraform/language/state)

## Numbered learning sections

| Section |
| --- |
| [Theory](01-theory/README.md) |
| [Labs](02-labs/README.md) |
| [Examples](03-examples/README.md) |
| [YAML](04-yaml/README.md) |
| [Commands](05-commands/README.md) |
| [Cheat sheets](06-cheatsheets/README.md) |
| [Common errors](07-common-errors/README.md) |
| [Troubleshooting](08-troubleshooting/README.md) |
| [Interview questions](09-interview-questions/README.md) |
| [Real-world](10-real-world/README.md) |
| [Best practices](11-best-practices/README.md) |
| [Production](12-production/README.md) |
| [Diagrams](13-diagrams/README.md) |
| [References](14-references/README.md) |
