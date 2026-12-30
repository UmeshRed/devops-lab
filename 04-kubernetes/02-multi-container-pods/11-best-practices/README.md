# Multi-container Pod best practices

- Keep one primary responsibility per container and document the helper's purpose.
- Share files through named volumes, not assumptions about container paths.
- Coordinate ports because all containers share one Pod network namespace.
- Set resource requests and limits for every container.
- Give containers distinct least-privilege security contexts where practical.
- Decide whether sidecar failure should make the Pod unready.
- Keep helper shutdown and startup behavior compatible with the application.
- Prefer stdout/stderr logging unless file sharing is necessary.
- Split components when they need independent scaling or rollout.
