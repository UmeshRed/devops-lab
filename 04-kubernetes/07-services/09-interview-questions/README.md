# Services: interview questions

## What problem does this resource solve?

Give clients a stable virtual address for a changing set of Pods.

## How does Kubernetes implement the desired state?

A selector-based Service resolves matching Pods into EndpointSlices. ClusterIP is the usual in-cluster address; NodePort and LoadBalancer expose traffic through cluster and provider behavior.

## Which fields and commands would you inspect first?

Start with `spec.type; spec.selector; spec.ports.port; targetPort; status` and use: ` kubectl get svc,endpointslices -A; kubectl describe svc SERVICE; kubectl port-forward service/SERVICE 8080:80 `

## What is a common failure mode?

If the Service exists but has no ready endpoints, check labels, namespace, Pod readiness, and named or numeric targetPort values.

## Trade-off prompt

When would you choose a different resource or platform component? Explain how the alternative changes identity, lifecycle, security, or operational ownership.
