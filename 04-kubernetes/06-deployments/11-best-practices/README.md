# Deployment best practices

- **Use stable selectors.** Choose application labels once; Deployment selectors are immutable.
- **Use versioned images.** Avoid `latest` for releases so a rollout can be traced to a specific artifact.
- **Set requests from measurements.** Requests affect scheduling and cluster capacity; arbitrary values can leave Pods unschedulable or waste resources.
- **Add meaningful probes.** Readiness should reflect ability to serve. Liveness should detect a stuck process, not an ordinary dependency outage.
- **Keep replica count intentional.** Replicas improve redundancy only when the cluster can schedule them across useful failure domains.
- **Review changes before applying.** Use version control and `kubectl diff -f deployment.yaml` to understand the intended change.
- **Observe the rollout.** Wait for rollout status and check error rate, latency, saturation, and application behavior.
- **Plan rollback boundaries.** Database and external changes may not be reversible with a Deployment rollback.
- **Use least privilege.** Run with only needed user and Linux capabilities; protect image pull credentials and workload update permissions.
- **Clean up experiments.** Remove lab resources so they do not consume capacity or confuse later exercises.
