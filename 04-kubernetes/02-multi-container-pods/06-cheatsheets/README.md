# Multi-container Pod cheat sheet

1. Confirm cluster context and namespace.
2. Check container count and readiness: `kubectl get pod <pod>`.
3. Inspect events and volume mounts: `kubectl describe pod <pod>`.
4. Read each container's logs with `kubectl logs <pod> -c <container>`.
5. Confirm both containers mount the same volume name when sharing files.
6. Check for port collisions in the shared Pod network namespace.
7. Verify application behavior, then remove lab resources.

Remember: containers share network identity, not a filesystem by default. A shared volume must be declared once at Pod level and mounted by each container.
