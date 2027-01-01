# Cronjobs: YAML example

## A short-lived lab schedule using an explicit UTC timezone

The manifest uses a stable Kubernetes API where one exists. Review object names, namespaces, selectors, ports, references, and lifecycle behavior before applying it.

```yaml
apiVersion: batch/v1
kind: CronJob
metadata:
  name: minute-check
spec:
  schedule: "*/5 * * * *"
  timeZone: "Etc/UTC"
  concurrencyPolicy: Forbid
  startingDeadlineSeconds: 120
  successfulJobsHistoryLimit: 1
  failedJobsHistoryLimit: 1
  jobTemplate:
    spec:
      backoffLimit: 1
      template:
        spec:
          restartPolicy: Never
          containers:
            - name: check
              image: busybox:1.38.0
              command: ["sh", "-c", "date -u"]
```

The schedule is intentionally every five minutes for a short lab. Delete the CronJob after observing one run. CronJob execution is approximate and may be missed or duplicated; production work must be safe to retry.

## Inspect and verify

```sh
kubectl get cronjob,jobs; kubectl describe cronjob minute-check
```

Save the manifest as `cronjobs.yaml`. For a dry-run and schema check, run `kubectl apply --dry-run=server -f cronjobs.yaml` after confirming that the referenced API and dependencies exist.
