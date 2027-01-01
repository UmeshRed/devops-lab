# Istio: YAML example

## A weighted route to two service subsets; requires matching Pods and installed Istio CRDs

The manifest uses a stable Kubernetes API where one exists. Review object names, namespaces, selectors, ports, references, and lifecycle behavior before applying it.

```yaml
apiVersion: networking.istio.io/v1
kind: DestinationRule
metadata:
  name: web
spec:
  host: web
  subsets:
    - name: stable
      labels:
        version: stable
    - name: canary
      labels:
        version: canary
---
apiVersion: networking.istio.io/v1
kind: VirtualService
metadata:
  name: web
spec:
  hosts:
    - web
  http:
    - route:
        - destination: {host: web, subset: stable, port: {number: 80}}
          weight: 90
        - destination: {host: web, subset: canary, port: {number: 80}}
          weight: 10
```

This example uses the stable `networking.istio.io/v1` API and requires a Kubernetes Service named `web`, Pods labelled `version: stable` and `version: canary`, and matching installed Istio CRDs. Istio APIs and behavior must match the installed release and data-plane mode.

## Inspect and verify

```sh
istioctl analyze -n default; istioctl proxy-status
```

Save the manifest as `istio.yaml`. For a dry-run and schema check, run `kubectl apply --dry-run=server -f istio.yaml` after confirming that the referenced API and dependencies exist.
