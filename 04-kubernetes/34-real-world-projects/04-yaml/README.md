# Real-world Projects: YAML

Projects combine workloads, configuration, networking, storage, security, and operations into an application that can be deployed and recovered. Start with a small service and add constraints deliberately.

## What to learn here

Start from the smallest valid manifest and annotate the fields that control behavior. Render or validate the manifest, apply it, then compare the submitted spec with live status.

## Practice and verification

```sh
kubectl apply -k ./; kubectl rollout status deployment/NAME; kubectl get pods,svc,pvc -A
```

Use a disposable namespace for changes. Capture the resource status and recent events before and after the exercise; state what success looks like and how to return the lab to its starting state. For a failure exercise, change only one input at a time and use the event or status message to confirm the cause.

## Operational note

A project is complete when its owner can explain deployment, health signals, rollback, data recovery, and access boundaries—not only when Pods are Running.

## References

- [Kubernetes concepts](https://kubernetes.io/docs/concepts/)
- [Kubernetes API reference](https://kubernetes.io/docs/reference/kubernetes-api/)
