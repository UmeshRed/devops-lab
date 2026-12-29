# AWS

Amazon Web Services provides cloud services through APIs, the console, and tools such as the AWS CLI. Cloud engineering combines service design with identity, networking, reliability, and cost controls.

## ELI5: a city of rented services

AWS is like a city where you rent compute, storage, databases, and network paths. IAM is the access office that decides who may use each service. A well-designed city has boundaries, backups, and a plan for outages.

```mermaid
flowchart TD
  User[Engineer or workload identity] --> IAM[IAM authentication and authorization]
  IAM --> VPC[Network boundary]
  VPC --> Compute[Compute service]
  Compute --> Data[Database or object storage]
  Monitor[Logs, metrics, alarms] --> Compute
```

## Confirm identity before changing anything

```bash
aws sts get-caller-identity
```

This read-only call reports the account and principal used by the current credentials. Stop if it is not the expected account. Never paste access keys into a command or repository.

## Design building blocks

Regions contain Availability Zones. A VPC defines network boundaries; subnets place resources in zones; route tables and security groups control paths. IAM roles provide temporary permissions to workloads. Choose managed services where their operational model fits.

## Common problems

`AccessDenied` may be an identity policy, resource policy, permission boundary, session policy, or organization control. A timeout may be routing, DNS, security group, network ACL, or service health. Debug the full request path rather than granting broad administrator access.

## Production guidance

Use roles and short-lived credentials, least privilege, multi-zone design where needed, encryption, budgets, logs, backups, and tested recovery. Tag ownership and environment. Model cost and failure domains before building.

## Practice question

How do security groups and network ACLs differ? Security groups are stateful and attach to network interfaces; network ACLs are stateless and apply at subnet boundaries.

## References

- [AWS documentation](https://docs.aws.amazon.com/)
- [AWS Well-Architected Framework](https://docs.aws.amazon.com/wellarchitected/latest/framework/welcome.html)
- [AWS CLI reference](https://docs.aws.amazon.com/cli/latest/reference/)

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
