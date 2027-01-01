# Resource Management: interview questions

## What problem does this resource solve?

Set scheduling requests and runtime limits, then use quotas and observed behavior to manage capacity.

## How does Kubernetes implement the desired state?

The scheduler places Pods using requests. CPU limits can throttle; memory above a limit can lead to an OOM kill. Namespace quotas and limit ranges constrain aggregate or per-object declarations.

## Which fields and commands would you inspect first?

Start with `resources.requests; resources.limits; ResourceQuota; LimitRange; QoS class` and use: ` kubectl describe pod POD; kubectl top pods -n NAMESPACE; kubectl get resourcequota,limitrange -A `

## What is a common failure mode?

A Pod can be Pending when requests do not fit; a container can restart after OOM; CPU throttling may increase latency. Use events and metrics to distinguish them.

## Trade-off prompt

When would you choose a different resource or platform component? Explain how the alternative changes identity, lifecycle, security, or operational ownership.
