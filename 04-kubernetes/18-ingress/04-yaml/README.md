# Ingress: YAML example

## A host and path route to an existing Service through a named controller class

The manifest uses a stable Kubernetes API where one exists. Review object names, namespaces, selectors, ports, references, and lifecycle behavior before applying it.

```yaml
apiVersion: networking.k8s.io/v1
kind: Ingress
metadata:
  name: web
spec:
  ingressClassName: nginx
  rules:
    - host: web.example.test
      http:
        paths:
          - path: /
            pathType: Prefix
            backend:
              service:
                name: web
                port:
                  number: 80
```

The `nginx` IngressClass and external address are controller-specific. This manifest requires an installed controller, a Service named `web`, and an address reachable from the test client. The Kubernetes project now recommends Gateway API for new development; Ingress is stable but frozen.

## Inspect and verify

```sh
kubectl get ingressclass
kubectl describe ingress web
kubectl get ingress web -o wide
```

Use the address shown by the installed Ingress controller and follow that controller’s client-testing instructions. The reserved `web.example.test` name must resolve to the controller address in the test environment before an HTTP request can work.

Save the manifest as `ingress.yaml`. For a dry-run and schema check, run `kubectl apply --dry-run=server -f ingress.yaml` after confirming that the referenced API and dependencies exist.
