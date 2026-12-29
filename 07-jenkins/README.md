# Jenkins

Jenkins is an automation server used to run build, test, and delivery pipelines. A Jenkins controller coordinates jobs and agents execute work in configured environments.

## ELI5: a workshop manager

The controller is the workshop manager. A pipeline is the task card: fetch the source, build it, test it, and publish an artifact. Agents are workbenches with the tools needed for each stage.

```mermaid
flowchart LR
  Git[Repository event] --> Controller[Jenkins controller]
  Controller --> Queue[Build queue]
  Queue --> Agent[Build agent]
  Agent --> Stages[Build and test stages]
  Stages --> Artifact[Artifact or deployment]
```

## Pipeline shape

A declarative `Jenkinsfile` makes the pipeline reviewable with the application. Its stages should show clear boundaries such as checkout, test, build, and publish. Keep credentials in Jenkins Credentials and bind them only to the stage that needs them.

```groovy
pipeline {
  agent any
  stages {
    stage('Verify') {
      steps { echo 'This stage runs inside Jenkins' }
    }
  }
}
```

This minimal pipeline proves that a controller and agent can run a stage; a real project should replace the echo with its actual checks.

## Operations and failure diagnosis

Queue growth can mean agents are offline, labels do not match, or capacity is exhausted. A red stage may be an application failure, a missing tool, or a credential issue. Read the stage log and agent status before retrying.

## Production guidance

Keep the controller focused on orchestration, isolate untrusted builds, patch Jenkins and plugins, restrict script approvals and credentials, back up controller configuration, and monitor queue time and agent availability. Do not expose an unauthenticated controller to the internet.

## Practice question

Why use an agent label? It routes work to machines with the required operating system, tools, trust level, or capacity.

## References

- [Jenkins documentation](https://www.jenkins.io/doc/)
- [Pipeline syntax](https://www.jenkins.io/doc/book/pipeline/syntax/)
- [Jenkins security](https://www.jenkins.io/doc/book/security/)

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
