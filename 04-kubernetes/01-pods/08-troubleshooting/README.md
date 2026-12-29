# Troubleshooting Pods

Follow this sequence to distinguish scheduling, image, process, and readiness problems.

## 1. Confirm identity and placement

```bash
kubectl config current-context
kubectl get pod <pod-name> -o wide
kubectl describe pod <pod-name>
```

Confirm the namespace and node. In `describe`, look at Pod conditions and the Events at the bottom.

## 2. If the Pod is Pending

Check whether `PodScheduled` is false, a PVC is waiting, or the kubelet is still preparing the Pod. Events such as `FailedScheduling` often mention insufficient CPU or memory, an unmatched node selector, taints, or quota. Compare container requests with node allocatable capacity before reducing requests.

## 3. If the image will not start

Read the image reference and Events. Verify the registry is reachable and that the tag exists. For a private image, confirm the right `imagePullSecret` is present in the Pod's namespace and referenced by the Pod spec or ServiceAccount.

## 4. If the container exits

```bash
kubectl logs <pod-name> -c <container-name>
kubectl logs <pod-name> -c <container-name> --previous
kubectl describe pod <pod-name>
```

Check both application logs and `Last State`, exit code, and reason. A container may fail before it can write useful logs, so Events matter too.

## 5. If the Pod is not Ready

Readiness does not restart the container. Verify the probe's path, named or numeric port, and response. Confirm the app listens on the Pod interface expected by the probe and is not still initializing.

## 6. Verify recovery

After changing the source manifest, apply it again and wait for readiness. For a service, make the change through its Deployment or other controller. Capture the final condition, events, and application check before closing the incident.
