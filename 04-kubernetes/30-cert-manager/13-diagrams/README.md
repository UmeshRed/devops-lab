# cert-manager: diagram

```mermaid
flowchart LR
  Certificate[Certificate request] --> Controller[cert-manager controller]
  Controller --> Issuer[Issuer or ClusterIssuer]
  Issuer --> Challenge[Issuer-specific validation]
  Challenge --> Secret[Certificate Secret]
  Secret --> Workload[Ingress or application Pod]
  Controller --> Status[Conditions and events]
```

Follow the Certificate, CertificateRequest, and issuer-specific resources when issuance stalls. A ready Secret does not prove clients trust the chain or reach the intended endpoint.
