# Multi-container Pod interview questions

## Beginner

1. **What do containers in a Pod share?** Network namespace and Pod IP; they can also share explicitly mounted volumes.
2. **Do they share a filesystem automatically?** No. Each container has its own filesystem view unless a volume is mounted into both.

## Intermediate

1. **Why use a sidecar?** To run a tightly coupled helper that benefits from co-location, shared files, or local communication.
2. **Why must ports be coordinated?** All Pod containers share the Pod network namespace and port space.

## Advanced and SRE

1. **What does a failing sidecar do to Pod readiness?** It depends on its readiness and the Pod's conditions; design probes so essential helpers block traffic and optional helpers do not create accidental outages.
2. **When do you split a sidecar into another workload?** When it needs independent scaling, release, security, resource, or failure boundaries.
3. **How do you debug a shared-file failure?** Inspect both containers' logs, volume names, mount paths, permissions, and file contents.
