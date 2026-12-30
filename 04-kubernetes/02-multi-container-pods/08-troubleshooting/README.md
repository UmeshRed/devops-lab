# Troubleshooting multi-container Pods

## 1. Confirm the Pod and container states

Run `kubectl get pod <pod>` and `kubectl describe pod <pod>`. Note which container is waiting, terminated, or not ready; the Pod-level phase hides per-container detail.

## 2. Inspect each container separately

Run `kubectl logs <pod> -c <container>` for current output and add `--previous` after a restart. Check exit code, last state, image pull, and probe events.

## 3. Check shared contracts

- Do both containers mount the same declared volume name?
- Are the two mount paths correct for each process?
- Does the writer create the expected file and permissions?
- Are port numbers unique inside the shared Pod network namespace?
- Does readiness represent the service the Pod provides?

## 4. Verify recovery

Apply the corrected manifest, wait for all expected containers to be Ready, and request the application endpoint. Confirm that a helper failure has the intended effect on readiness and traffic.
