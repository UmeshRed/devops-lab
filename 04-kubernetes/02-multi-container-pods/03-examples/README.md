# Multi-container Pod examples

## Shared-file sidecar

The chapter's writer container updates a file in `emptyDir`; NGINX reads it from the same volume mounted at a different path. This is useful when one process produces files and another serves them, but the helper and application now share a failure and rollout boundary.

## Local proxy sidecar

A proxy can run beside an application and listen on the Pod's loopback interface. The application calls `localhost:<proxy-port>`. Check that the proxy and application do not both bind the same port; choose distinct ports and make the connection explicit in application configuration.

## Logging helper

A helper can read application files from a shared volume and forward them. Prefer writing logs to stdout/stderr and collecting them with the platform when possible; a file-tail sidecar adds storage, rotation, and failure considerations.

## Split the Pod when

- One component needs different replicas or resource scaling.
- One component can be deployed or restarted independently.
- A failure in the helper should not block the main application.
- Security policy requires a separate identity or network boundary.
