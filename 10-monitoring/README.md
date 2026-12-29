# Monitoring and observability

Monitoring collects signals about a system so teams can notice symptoms, understand causes, and decide what action to take. Observability combines metrics, logs, traces, and context to explain system behavior.

## ELI5: a hospital monitor

A monitor displays vital signs. It helps staff notice a problem, but a number alone does not diagnose the cause. Good observability connects a symptom to the request, service, and dependency involved.

```mermaid
flowchart LR
  App[Application] --> Metrics[Metrics]
  App --> Logs[Structured logs]
  App --> Traces[Distributed traces]
  Metrics --> Alert[Symptom-based alert]
  Logs --> Diagnose[Investigation]
  Traces --> Diagnose
  Alert --> OnCall[On-call response]
```

## Four useful questions

What is slow? What is failing? Which users or requests are affected? What changed? Metrics show rates, errors, duration, and saturation over time; logs capture event detail; traces show a request's path across services.

## Alerting

Alert on user-visible symptoms and service-level objectives, not every unusual metric. Include impact, a link to evidence, and an actionable next step. A warning that never changes an operator's decision creates noise.

## Common failures

Missing telemetry may result from dropped labels, bad scrape targets, clock skew, sampling, or pipeline backpressure. A dashboard can look healthy while telemetry is stale. Check freshness and cardinality as well as values.

## Production practice

Keep dashboards tied to service objectives, preserve enough history for incident review, control high-cardinality labels, protect sensitive log fields, and test alerts. Define ownership and escalation paths before an incident.

## Practice question

Why is a latency average insufficient? Averages hide tail latency; percentiles and request volume reveal slow experiences and whether the sample is meaningful.

## References

- [Google SRE Workbook: alerting on SLOs](https://sre.google/workbook/alerting-on-slos/)
- [OpenTelemetry documentation](https://opentelemetry.io/docs/)
- [Prometheus documentation](https://prometheus.io/docs/introduction/overview/)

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
