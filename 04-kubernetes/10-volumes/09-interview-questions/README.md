# Volumes: interview questions

## What problem does this resource solve?

Share files among containers and connect a Pod to temporary or persistent storage.

## How does Kubernetes implement the desired state?

The Pod declares a volume source, then each container selects a mount path. emptyDir survives container restarts but is removed when the Pod is removed from its node; a PVC requests storage with a separate lifecycle.

## Which fields and commands would you inspect first?

Start with `spec.volumes; volumeMounts; emptyDir; persistentVolumeClaim` and use: ` kubectl describe pod POD; kubectl exec POD -c CONTAINER -- df -h; kubectl get pvc -n NAMESPACE `

## What is a common failure mode?

A mount failure appears in Pod events; a permission failure may be caused by container UID, fsGroup, or storage-driver behavior.

## Trade-off prompt

When would you choose a different resource or platform component? Explain how the alternative changes identity, lifecycle, security, or operational ownership.
