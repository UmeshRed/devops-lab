# CKA Labs: manifest and imperative practice

Use current stable APIs and confirm the target cluster’s version. An exam environment and local practice cluster can expose different APIs; verify with `kubectl api-resources` and `kubectl explain`.

## Build, inspect, and remove a workload

```sh
kubectl create namespace practice
kubectl create deployment web --image=nginx:1.31.11-alpine -n practice
kubectl expose deployment web --port=80 --target-port=80 -n practice
kubectl get deployment,pods,service -n practice -o wide
kubectl delete namespace practice
```

The final command deletes everything in the practice namespace. Run it only after verifying the namespace name and confirming it contains no other work. For repeatable tasks, use a reviewed manifest and `kubectl diff` before applying.
