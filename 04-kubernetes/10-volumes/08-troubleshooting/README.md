# Volumes: Troubleshooting

Volumes give containers in a Pod access to files and storage. A volume can be ephemeral and share Pod lifetime, or backed by a PersistentVolumeClaim for data that must outlive a Pod.

## What to learn here

Follow evidence from the resource status to events and dependent resources. Form one hypothesis, test it with a read-only command, then make the smallest reversible correction.

## Practice and verification

```sh
kubectl describe pod POD; kubectl exec POD -- df -h; kubectl get pvc,pv
```

Use a disposable namespace for changes. Capture the resource status and recent events before and after the exercise; state what success looks like and how to return the lab to its starting state. For a failure exercise, change only one input at a time and use the event or status message to confirm the cause.

## Operational note

A container restart keeps the Pod volume, but deleting the Pod can remove ephemeral data. Use a claim for data that must survive Pod replacement.

## References

- [Kubernetes concepts](https://kubernetes.io/docs/concepts/)
- [Kubernetes API reference](https://kubernetes.io/docs/reference/kubernetes-api/)
