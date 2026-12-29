# DevOps projects

Projects turn isolated tool knowledge into a system you can build, explain, and operate. Start small, keep the environment reproducible, and show how you verified behavior and recovered from a failure.

## ELI5: build a small delivery service

Imagine a neighborhood delivery service. A useful project demonstrates the whole journey: receive a request, run the software, observe it, and improve it when something breaks. A portfolio project should tell that story clearly rather than collect unrelated tools.

```mermaid
flowchart LR
  Code[Application and tests] --> CI[Continuous integration]
  CI --> Image[Versioned container image]
  Image --> Deploy[Repeatable deployment]
  Deploy --> Observe[Metrics, logs, and alerts]
  Observe --> Improve[Incident notes and next change]
```

## Suggested capstone: a small web service

Build a tiny HTTP service with a health endpoint. Add a Dockerfile, automated test workflow, deployment manifest, and a short runbook. Keep the first version local so the project works without a cloud account.

### Milestones

1. Document prerequisites and run the service locally.
2. Add one automated test and a CI workflow that runs on a pull request.
3. Build a versioned container image and explain how to reproduce it.
4. Deploy with Kubernetes or another documented runtime.
5. Add a readiness signal, logs, and a basic service-level objective.
6. Simulate a failure, collect evidence, recover, and write a short incident review.

## Project quality checklist

- A new learner can start from a clean checkout using the README.
- Credentials and personal data are absent from source control.
- Commands state where to run them and what result to expect.
- Every external resource has a cleanup or cost boundary.
- The architecture diagram matches the actual implementation.
- Trade-offs and known limitations are stated honestly.

## Production lesson

Do not add Kubernetes, Terraform, or a cloud service just to make a diagram look impressive. Add a tool when it solves a problem the project can demonstrate. A small reliable service with clear recovery steps is stronger evidence than a complex stack that cannot be reproduced.

## Practice questions

1. What is the smallest end-to-end path from a code change to a running release?
2. Which user-visible signal tells you a release is unhealthy?
3. How would you recover if the new release starts but returns errors?

## References

- [The Twelve-Factor App](https://12factor.net/)
- [Google SRE Workbook](https://sre.google/workbook/table-of-contents/)
- [GitHub Actions](https://docs.github.com/en/actions)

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
