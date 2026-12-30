# Multi-container Pod theory

## What the Pod boundary means

A Pod is scheduled as one unit on one node. Its containers share one network namespace and Pod IP, so they can call each other through `localhost`. They share a port space: two processes in different containers cannot bind the same Pod IP and port at the same time. Filesystem sharing is explicit; containers must mount the same Pod volume to exchange files.

## When to add a second container

Add a helper when it has a tight lifecycle relationship with the main application and benefits from local network or file sharing. Examples include a proxy, a log shipper reading a shared file, or a content helper updating a shared directory.

Do not place two independent services in one Pod just because they belong to one product. Independent scaling, release, security, resource, or failure needs usually mean separate Pods and a Service.

## Sidecar lifecycle

A sidecar is a helper container that runs alongside an application container. Both are started as part of the same Pod and are terminated with it. Native sidecar containers use the init-container API with `restartPolicy: Always`; ordinary sidecars are regular entries in `containers`. Use the form supported by the cluster version and workload design.

## Resource accounting

The scheduler considers resource requests across the Pod's containers. A sidecar consumes node capacity even if it performs small background work. Set requests and limits per container based on measurements, and include all helpers when planning capacity.
