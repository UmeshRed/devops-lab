# Docker

Docker packages an application and its runtime dependencies into an image. A container is a running instance of that image with isolated processes, filesystem, and network settings.

## ELI5: a labeled lunch box

An image is a recipe and its packed ingredients. A container is one prepared serving. Teams can start many servings from the same recipe without rebuilding the application on each machine.

```mermaid
flowchart LR
  Source[Source and dependencies] --> Build[Dockerfile build]
  Build --> Image[Versioned image]
  Image --> C1[Container A]
  Image --> C2[Container B]
  Registry[Image registry] <--> Image
```

## Safe first run

```bash
docker version
docker run --rm hello-world
docker ps -a
```

`--rm` removes the stopped test container. `ps -a` includes stopped containers. The daemon must be running and the image must be available locally or pullable from its registry.

## Core pieces

A Dockerfile describes image construction; layers cache reusable build steps. A registry stores images. Runtime flags configure ports, environment, volumes, resources, and restart behavior. Container writable layers are disposable; mount a volume for data that must survive container replacement.

## Common errors

`Cannot connect to the Docker daemon` means the client cannot reach the engine. `port is already allocated` means another process owns the host port. `exec format error` often points to an architecture mismatch. Check `docker ps`, `docker logs`, and `docker inspect` before deleting evidence.

## Production practice

Use small trusted base images, pin release artifacts, scan images, run as a non-root user when supported, avoid secrets in build layers, and send logs to a managed destination. Containers share the host kernel; they are not virtual machines or a complete security boundary.

## Practice question

Why does data written only inside a container disappear when the container is replaced? The writable layer belongs to that container instance; use a volume or external data store for persistence.

## References

- [Docker documentation](https://docs.docker.com/)
- [Dockerfile reference](https://docs.docker.com/reference/dockerfile/)
- [Docker security](https://docs.docker.com/engine/security/)

## Numbered learning sections

| Section |
| --- |
| [Theory](01-theory/README.md) |
| [Labs](02-labs/README.md) |
| [Examples](03-examples/README.md) |
| [YAML](04-yaml/README.md) |
| [Commands](05-commands/README.md) |
| [Cheat sheets](06-cheatsheets/README.md) |
| [Common errors](07-common-errors/README.md) |
| [Troubleshooting](08-troubleshooting/README.md) |
| [Interview questions](09-interview-questions/README.md) |
| [Real-world](10-real-world/README.md) |
| [Best practices](11-best-practices/README.md) |
| [Production](12-production/README.md) |
| [Diagrams](13-diagrams/README.md) |
| [References](14-references/README.md) |
