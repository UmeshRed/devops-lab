# Cert Manager: YAML example

## A self-signed lab issuer and certificate; use a trusted issuer for real clients

The manifest uses a stable Kubernetes API where one exists. Review object names, namespaces, selectors, ports, references, and lifecycle behavior before applying it.

```yaml
apiVersion: cert-manager.io/v1
kind: ClusterIssuer
metadata:
  name: lab-selfsigned
spec:
  selfSigned: {}
---
apiVersion: cert-manager.io/v1
kind: Certificate
metadata:
  name: web-lab
  namespace: default
spec:
  secretName: web-lab-tls
  dnsNames:
    - web.example.test
  issuerRef:
    name: lab-selfsigned
    kind: ClusterIssuer
    group: cert-manager.io
```

This requires cert-manager CRDs and controllers. A self-signed certificate is useful for a local lab but is not trusted by ordinary clients; use an approved Issuer for real TLS.

## Inspect and verify

```sh
kubectl describe certificate web-lab; kubectl get certificaterequest -n default; kubectl get secret web-lab-tls -n default
```

Save the manifest as `cert-manager.yaml`. For a dry-run and schema check, run `kubectl apply --dry-run=server -f cert-manager.yaml` after confirming that the referenced API and dependencies exist.
