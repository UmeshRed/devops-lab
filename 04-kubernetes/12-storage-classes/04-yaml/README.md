# Storage Classes: YAML

A StorageClass describes dynamic volume provisioning, including the CSI provisioner and parameters. Claims can name a class explicitly or use the cluster default; the driver determines supported behavior.

## What to learn here

Start from the smallest valid manifest and annotate the fields that control behavior. Render or validate the manifest, apply it, then compare the submitted spec with live status.

## Practice and verification

```sh
kubectl get storageclass; kubectl describe storageclass CLASS; kubectl get pvc -A
```

Use a disposable namespace for changes. Capture the resource status and recent events before and after the exercise; state what success looks like and how to return the lab to its starting state. For a failure exercise, change only one input at a time and use the event or status message to confirm the cause.

## Operational note

A default class can silently select a backend with different performance, topology, or retention behavior. Make storage intent explicit for important workloads.

## References

- [Kubernetes concepts](https://kubernetes.io/docs/concepts/)
- [Kubernetes API reference](https://kubernetes.io/docs/reference/kubernetes-api/)
