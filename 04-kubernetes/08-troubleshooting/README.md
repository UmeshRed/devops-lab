# Kubernetes troubleshooting

Use a layered path. Start broad, then follow evidence to the failing component.

## 1. Confirm the target

Check `kubectl config current-context`, namespace, and object name. A correct command against the wrong cluster is still a dangerous command.

## 2. Compare desired and observed state

Use `kubectl get` for the workload, ReplicaSets, Pods, Services, EndpointSlices, or PVCs involved. Compare desired replicas with ready/available Pods and selected endpoints.

## 3. Read conditions and events

Run `kubectl describe <kind> <name>` and inspect conditions and Events. Scheduling, image, mount, admission, and probe errors often appear here.

## 4. Inspect the container

Read current logs and, after a restart, `kubectl logs <pod> -c <container> --previous`. Check exit code, termination reason, probes, resource pressure, and configuration references.

## 5. Follow the request path

For traffic issues, verify client DNS, Service ports, Service selector, EndpointSlice readiness, Pod listener, NetworkPolicy, and application response in that order.

## 6. Mitigate and verify

Choose a scoped reversible action. Confirm recovery with user-visible latency/error signals and object status, then capture what failed and why. A green Pod phase alone does not prove recovery.
