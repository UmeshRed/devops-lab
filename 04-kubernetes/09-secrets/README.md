# Secrets

## What a Secret is for

A Kubernetes Secret stores a small amount of sensitive configuration such as a password, token, or TLS key. Pods can consume Secret keys as environment variables or mounted files. Secrets are namespace-scoped, and access should be limited to the identities and workloads that need them.

Base64 is an encoding, not encryption. Secret data is stored unencrypted in etcd by default unless the cluster administrator configures encryption at rest. Restrict RBAC and protect etcd and its backups.

## Explain it simply

A ConfigMap is a public settings card. A Secret is a sealed envelope. The envelope still needs a locked cabinet and a short list of people with keys; its label alone does not protect what is inside.

```mermaid
flowchart LR
  Secret[Secret object in namespace] -->|authorized reference| Pod[Pod]
  Pod --> Env[Environment variable]
  Pod --> File[Read-only mounted file]
  RBAC[RBAC and admission controls] --> Secret
  Encryption[Encryption at rest] --> Store[(etcd and backups)]
```

## Create and consume a Secret

For a safe lab, use only fake values. Save this as `secret-demo.yaml`:

```yaml
apiVersion: v1
kind: Secret
metadata:
  name: demo-credentials
type: Opaque
stringData:
  username: demo-user
  password: not-a-real-password
---
apiVersion: v1
kind: Pod
metadata:
  name: secret-consumer
spec:
  containers:
    - name: app
      image: busybox:1.36.1
      command: ["sh", "-c", "sleep 3600"]
      env:
        - name: DB_USER
          valueFrom:
            secretKeyRef:
              name: demo-credentials
              key: username
```

`stringData` lets the API server accept ordinary text and populate the Secret's `data` field. It does not make a committed manifest safe: never put real secret values in source control.

## Hands-on lab

Prerequisites: disposable cluster and permission to create Pods and Secrets in a test namespace. Apply and inspect only the fake Secret:

```bash
kubectl apply -f secret-demo.yaml
kubectl wait --for=condition=Ready pod/secret-consumer --timeout=120s
kubectl exec pod/secret-consumer -- sh -c 'test "$DB_USER" = demo-user && echo fake-secret-reference-works'
```

Expected output: `fake-secret-reference-works`. The command does not print the value. Cleanup: `kubectl delete -f secret-demo.yaml`.

## Common errors and troubleshooting

`CreateContainerConfigError` can mean a Secret or key is missing from the Pod's namespace. Check `kubectl describe pod secret-consumer` and verify the referenced name and key. `Forbidden` may mean the user or ServiceAccount lacks permission. Avoid dumping decoded Secret values into terminal logs or tickets.

## Production safeguards

- Enable encryption at rest for Secret data and protect etcd backups.
- Grant least-privilege `get`, `list`, and `watch` access; `list` can reveal every Secret in a namespace.
- Avoid broad Pod-creation permissions: a user able to create a Pod may be able to mount namespace Secrets.
- Prefer short-lived credentials or a managed external secret system where appropriate.
- Avoid passing secrets in command-line arguments or writing them to logs.
- Rotate credentials and verify applications reload or restart safely.

Mounted Secret volumes are generally preferable to environment variables when avoiding accidental exposure through process diagnostics, though applications must be designed to read the file and handle updates. Secret updates do not automatically restart workloads; define a reload or rollout mechanism.

## Interview questions

1. Is base64 encryption? No, it is reversible encoding.
2. Why protect Pod creation permissions? A Pod creator may be able to reference Secrets in that namespace.
3. Does updating a Secret restart a Pod? No; the workload needs an explicit reload or rollout mechanism.

## References

- [Kubernetes Secrets](https://kubernetes.io/docs/concepts/configuration/secret/)
- [Good practices for Kubernetes Secrets](https://kubernetes.io/docs/concepts/security/secrets-good-practices/)
- [Encrypt Secret data at rest](https://kubernetes.io/docs/tasks/administer-cluster/encrypt-data/)

## Numbered learning sections

| Section |
| --- |
| [Theory](01-theory/README.md) |
| [Labs](02-labs/README.md) |
| [Examples](03-examples/README.md) |
| [YAML](04-yaml/README.md) |
| [Commands](05-commands/README.md) |
| [Cheat sheets](06-cheatsheets/README.md) |
| [Common errors](07-common-errors/README.md) |
| [Troubleshooting](08-troubleshooting/README.md) |
| [Interview questions](09-interview-questions/README.md) |
| [Real-world](10-real-world/README.md) |
| [Best practices](11-best-practices/README.md) |
| [Production](12-production/README.md) |
| [Diagrams](13-diagrams/README.md) |
| [References](14-references/README.md) |
