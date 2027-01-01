# Ingress: interview questions

## What problem does this resource solve?

Route HTTP and HTTPS through an Ingress controller; the Ingress API is stable but frozen while Gateway API evolves.

## How does Kubernetes implement the desired state?

An Ingress object describes host and path routing. A controller must implement the rules and provide an address. DNS, TLS, class selection, backend Service, and controller behavior all matter. For new advanced traffic features, evaluate Gateway API.

## Which fields and commands would you inspect first?

Start with `spec.ingressClassName; rules; pathType; backend.service; tls` and use: ` kubectl get ingress,ingressclass -A; kubectl describe ingress NAME -n NAMESPACE; kubectl get endpointslices -n NAMESPACE `

## What is a common failure mode?

Creating an Ingress without a controller does not expose a route. A route with no endpoints often points to a Service selector or readiness issue.

## Trade-off prompt

When would you choose a different resource or platform component? Explain how the alternative changes identity, lifecycle, security, or operational ownership.
