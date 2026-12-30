# Services

## The problem a Service solves

Pod IPs can change when Pods are recreated. A Service gives a stable virtual IP and DNS name for a selected set of backend Pods. The Service controller tracks matching endpoints, represented by EndpointSlices, so clients do not need to know individual Pod addresses.

## Explain it simply

Imagine a restaurant with several cooks. A receptionist keeps the public phone number and connects each caller to an available cook. A Service is the stable number; ready Pods are the cooks.

```mermaid
flowchart LR
  Client[Client uses web.default.svc] --> Service[ClusterIP Service]
  Service --> Slice[EndpointSlice]
  Slice --> P1[Ready Pod 1]
  Slice --> P2[Ready Pod 2]
```

The Service selector matches Pod labels. The Service's `port` is the port clients use; `targetPort` is the port on each selected Pod. A named `targetPort` avoids coupling the Service to a numeric container port.

## Service types

| Type | Purpose | Important trade-off |
| --- | --- | --- |
| `ClusterIP` | Cluster-internal address; default type. | Not directly reachable from outside the cluster. |
| `NodePort` | Opens a port on each node and forwards to the Service. | Exposes node ports; manage firewall and access deliberately. |
| `LoadBalancer` | Requests an external load balancer from a supported provider. | May incur cost and depends on cloud or load-balancer integration. |
| `ExternalName` | Returns a DNS CNAME for an external hostname. | DNS alias only; Kubernetes does not proxy traffic. |
| Headless (`clusterIP: None`) | Publishes endpoint addresses through DNS without a virtual IP. | Clients see individual endpoints and may need their own balancing behavior. |

## Hands-on lab: Service in front of a Deployment

Save this as `service-demo.yaml`:

```yaml
apiVersion: apps/v1
kind: Deployment
metadata:
  name: web-service-demo
  labels:
    app: web-service-demo
spec:
  replicas: 2
  selector:
    matchLabels:
      app: web-service-demo
  template:
    metadata:
      labels:
        app: web-service-demo
    spec:
      containers:
        - name: web
          image: nginx:1.31.11-alpine
          ports:
            - name: http
              containerPort: 80
          readinessProbe:
            httpGet:
              path: /
              port: http
---
apiVersion: v1
kind: Service
metadata:
  name: web-service-demo
spec:
  type: ClusterIP
  selector:
    app: web-service-demo
  ports:
    - name: http
      port: 80
      targetPort: http
```

Prerequisites: a development cluster, `kubectl` permission to create Deployments and Services, and capacity for two small Pods. Apply and inspect:

```bash
kubectl apply -f service-demo.yaml
kubectl rollout status deployment/web-service-demo --timeout=120s
kubectl get service web-service-demo
kubectl get endpointslices -l kubernetes.io/service-name=web-service-demo
kubectl port-forward service/web-service-demo 8084:80
```

In another terminal, run `curl -I http://127.0.0.1:8084/`. Expected: HTTP `200 OK` and EndpointSlice entries for ready Pod addresses. Stop forwarding with `Ctrl+C`.

Cleanup: `kubectl delete -f service-demo.yaml`.

## Common errors

- **Service has no endpoints:** selector labels do not match, Pods are not Ready, or the target port is wrong.
- **DNS name resolves but request fails:** check target port, Pod listener, network policy, and application logs.
- **LoadBalancer remains pending:** the cluster may lack a cloud or load-balancer controller, or provisioning is still in progress.
- **Traffic reaches an old port:** Service `targetPort` and container listener disagree.

Inspect `kubectl describe service`, `kubectl get endpointslices`, Pod labels, readiness, and events.

## Production guidance

Use `ClusterIP` for internal traffic and an explicit ingress, Gateway, or load-balancer design for external access. Keep selectors narrow. Use readiness probes so unhealthy Pods are removed from normal endpoints. NetworkPolicies govern allowed traffic; a Service does not provide authorization. Observe endpoint count, error rate, latency, and load-balancer health.

## Interview questions

1. Why use a Service instead of a Pod IP? Pod IPs change; the Service name and virtual IP remain stable.
2. What is the difference between `port` and `targetPort`? Client-facing Service port versus backend Pod port.
3. What happens when a selected Pod is not Ready? It is normally excluded from ready Service endpoints.

## References

- [Kubernetes Services](https://kubernetes.io/docs/concepts/services-networking/service/)
- [EndpointSlices](https://kubernetes.io/docs/concepts/services-networking/endpoint-slices/)
- [Expose an application with a Service](https://kubernetes.io/docs/tutorials/kubernetes-basics/expose/expose-intro/)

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
