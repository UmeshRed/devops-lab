# Persistent Volumes: Troubleshooting

PersistentVolumes represent provisioned storage resources; PersistentVolumeClaims request storage for workloads. The binding process matches capacity, access modes, volume mode, and storage class.

## What to learn here

Follow evidence from the resource status to events and dependent resources. Form one hypothesis, test it with a read-only command, then make the smallest reversible correction.

## Practice and verification

```sh
kubectl get pv,pvc -A; kubectl describe pvc CLAIM; kubectl get events --sort-by=.lastTimestamp
```

Use a disposable namespace for changes. Capture the resource status and recent events before and after the exercise; state what success looks like and how to return the lab to its starting state. For a failure exercise, change only one input at a time and use the event or status message to confirm the cause.

## Operational note

A Pending claim is a scheduling and provisioning signal. Inspect its events and storage class before changing application Pods.

## References

- [Kubernetes concepts](https://kubernetes.io/docs/concepts/)
- [Kubernetes API reference](https://kubernetes.io/docs/reference/kubernetes-api/)
