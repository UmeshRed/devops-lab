# Kubernetes labs

Run cluster exercises only in a development cluster or namespace you are authorized to change.

## Preflight

```bash
kubectl config current-context
kubectl get nodes
kubectl get namespaces
```

The context must identify the intended cluster. Nodes should be `Ready`. Do not proceed if the target is unclear.

## Lab: observe one Deployment

Use the [Deployment lab](../06-deployments/02-labs/README.md) to create a small NGINX Deployment. After its rollout succeeds, inspect the chain:

```bash
kubectl get deployment web
kubectl get replicasets -l app=web
kubectl get pods -l app=web -o wide
```

Expected: the Deployment requests three replicas; its ReplicaSet owns matching Pods; each Pod has a node assignment and Ready status. The age and Pod IP vary by cluster.

## Cleanup and isolation

Follow the lab's cleanup command: `kubectl delete -f deployment.yaml`. Confirm the named Deployment is gone. The command removes resources created by that manifest; do not apply it to a shared manifest you did not create.

## Next exercises

Continue with [labels](../04-labels-selectors/README.md), [Services](../07-services/README.md), and [volumes](../10-volumes/README.md). Each lab states its own resource and cleanup boundary.
