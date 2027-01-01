# Network Policies: YAML example

## Only frontend Pods may connect to API Pods on port 8080

The manifest uses a stable Kubernetes API where one exists. Review object names, namespaces, selectors, ports, references, and lifecycle behavior before applying it.

```yaml
apiVersion: networking.k8s.io/v1
kind: NetworkPolicy
metadata:
  name: allow-frontend-to-api
spec:
  podSelector:
    matchLabels:
      app: api
  policyTypes:
    - Ingress
  ingress:
    - from:
        - podSelector:
            matchLabels:
              app: frontend
      ports:
        - protocol: TCP
          port: 8080
```

NetworkPolicy enforcement depends on the CNI. Use separate frontend and API Pods to test both allow and deny cases; creating this object alone does not prove traffic is blocked.

## Inspect and verify

```sh
kubectl describe networkpolicy allow-frontend-to-api; kubectl get pods --show-labels
```

Save the manifest as `network-policies.yaml`. For a dry-run and schema check, run `kubectl apply --dry-run=server -f network-policies.yaml` after confirming that the referenced API and dependencies exist.
