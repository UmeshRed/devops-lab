# Multi-container Pod diagrams

## Shared network and explicit shared files

```mermaid
flowchart LR
  subgraph Pod[One Pod and one network namespace]
    App[NGINX container] -->|HTTP port 80| Local[Pod network]
    Helper[Writer sidecar] --> Local
    App <-->|mount /usr/share/nginx/html| Data[(emptyDir)]
    Helper <-->|mount /work| Data
  end
  Client[Local lab client] -->|port-forward| Local
```

The containers share the network namespace automatically. They share `Data` only because both mount the same volume. Different mount paths can point to the same underlying files.
