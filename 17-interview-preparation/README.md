# DevOps interview preparation

Strong DevOps interviews test how you reason about systems, automation, risk, and recovery. Prepare to explain decisions and evidence, not only define tool names.

## ELI5: explain how you would fix a city service

If a delivery service is failing, first find who is affected, then locate the failing part, reduce harm, restore service, and prevent a repeat. An incident answer should follow the same order.

## A practical answer structure

For a scenario question:

1. Clarify impact, scope, and recent changes.
2. State what you would check first and why.
3. Separate observations from hypotheses.
4. Reduce customer impact with a reversible action.
5. Verify recovery using a user-facing signal.
6. Explain follow-up prevention and trade-offs.

## Sample scenario

**A deployment completed, but latency doubled. What do you do?** Check the service objective and affected traffic first. Compare latency and saturation by version, inspect recent changes and traces, and determine whether rollback is safe. If the new version is the likely cause, revert it and verify recovery. Then investigate why pre-release checks or canary signals missed the regression.

## Study areas

- **Beginner:** Linux files, processes, permissions, Git, containers, and basic networking.
- **Intermediate:** CI/CD, Kubernetes workloads, infrastructure as code, secrets, and monitoring.
- **Advanced:** failure domains, capacity, release strategies, security boundaries, and recovery.
- **SRE:** service-level objectives, incident command, toil, error budgets, and learning reviews.

## Interview practice

For each answer, give a concrete example, name the evidence you would collect, and state the risk of your proposed action. If you do not know a detail, say what you would verify and where. Avoid claiming production experience you do not have.

## Questions to practice

1. How would you debug a container that repeatedly restarts?
2. How do you keep a rollout from sending traffic to an unready instance?
3. What belongs in Terraform state, and how do you protect it?
4. Describe an alert you would page on and the user impact it represents.
5. How would you respond to an exposed cloud credential?

## References

- [Google SRE book](https://sre.google/sre-book/table-of-contents/)
- [Google SRE Workbook](https://sre.google/workbook/table-of-contents/)
- [Kubernetes concepts](https://kubernetes.io/docs/concepts/)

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
