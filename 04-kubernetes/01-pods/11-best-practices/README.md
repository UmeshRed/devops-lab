# Pod best practices

- **Use a controller for durable workloads.** Standalone Pods are useful for exercises and debugging, but do not maintain replicas or replace the Pod object.
- **Keep one main responsibility per Pod.** Add sidecars only when shared network, storage, and lifecycle are useful.
- **Set realistic resource requests.** The scheduler uses requests when selecting a node; requests that are too high can prevent scheduling.
- **Set and measure limits thoughtfully.** Memory limits can cause OOM kills; low CPU limits can throttle an application.
- **Define probes that answer a real question.** Readiness gates traffic, liveness restarts stuck containers, and startup protects slow initialization.
- **Use immutable image references for release artifacts.** Prefer an approved digest for production reproducibility.
- **Run with least privilege.** Choose a non-root user, restricted capabilities, and a read-only filesystem when the image supports them.
- **Make termination graceful.** Handle SIGTERM and allow enough time for in-flight work to finish.
- **Store durable data outside the container writable layer.** Use a suitable volume or external data service.
- **Inspect before deleting.** Events and previous container logs help preserve the cause of a failure.
