# Jobs: YAML example

## A finite Job with one successful completion

The manifest uses a stable Kubernetes API where one exists. Review object names, namespaces, selectors, ports, references, and lifecycle behavior before applying it.

```yaml
apiVersion: batch/v1
kind: Job
metadata:
  name: report-once
spec:
  completions: 1
  parallelism: 1
  backoffLimit: 2
  activeDeadlineSeconds: 120
  template:
    spec:
      restartPolicy: Never
      containers:
        - name: report
          image: busybox:1.38.0
          command: ["sh", "-c", "echo report-finished"]
```

## Inspect and verify

```sh
kubectl get job,pods; kubectl logs job/report-once
```

Save the manifest as `jobs.yaml`. For a dry-run and schema check, run `kubectl apply --dry-run=server -f jobs.yaml` after confirming that the referenced API and dependencies exist.
