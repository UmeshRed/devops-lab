# ReplicaSets: interview questions

## What problem does this resource solve?

Maintain a target count of matching Pods; normally use a Deployment to manage ReplicaSet revisions.

## How does Kubernetes implement the desired state?

The ReplicaSet controller compares desired replicas with selected Pods and creates or deletes Pods to close the gap. A Deployment owns ReplicaSets during rollout and rollback.

## Which fields and commands would you inspect first?

Start with `spec.replicas; spec.selector; spec.template; status.readyReplicas` and use: ` kubectl get rs; kubectl describe rs NAME; kubectl get pods -l app=web -o wide `

## What is a common failure mode?

Manually changing a Deployment-owned ReplicaSet is temporary because the Deployment may reconcile from its Pod template. Change the Deployment instead.

## Trade-off prompt

When would you choose a different resource or platform component? Explain how the alternative changes identity, lifecycle, security, or operational ownership.
