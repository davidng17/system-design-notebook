# mTLS (Mutual TLS)

## What is it?

A TLS extension where both client and server authenticate each other using certificates, not just the server (as in
standard TLS).

## Why do we need it?

- Zero-trust networking (verify both sides)
- Service-to-service authentication without tokens
- Encrypted communication + identity in one step
- Compliance (PCI-DSS, SOC2)

## How does it work?

### Standard TLS vs mTLS

```
Standard TLS: Client verifies server cert only
mTLS:         Client verifies server cert + Server verifies client cert
```

### Handshake

```
Client → ClientHello → Server
Client ← ServerHello + Server Cert + CertificateRequest ← Server
Client → Client Cert + CertificateVerify → Server
         (both verify each other's certs)
Client ↔ Encrypted communication ↔ Server
```

### Certificate chain

```
Root CA → Intermediate CA → Service Certificate
```

## Key decisions

| Decision            | Options                                                             | Trade-off                      |
|---------------------|---------------------------------------------------------------------|--------------------------------|
| CA management       | Self-managed vs managed (Vault, mesh)                               | Control vs operational burden  |
| Cert rotation       | Short-lived (hours) vs long-lived (years)                           | Security vs complexity         |
| Enforcement         | Strict (reject without cert) vs permissive (allow during migration) | Security vs rollout ease       |
| Identity extraction | CN, SAN, SPIFFE ID                                                  | Flexibility vs standardization |

## SPIFFE (Secure Production Identity Framework for Everyone)

Standard for service identity:

- **SPIFFE ID**: `spiffe://trust-domain/workload-identifier`
- **SVID**: X.509 cert or JWT containing SPIFFE ID
- **SPIRE**: Reference implementation

## How is it different from...

| vs           | mTLS                                 | Other                      |
|--------------|--------------------------------------|----------------------------|
| Standard TLS | Both sides authenticated             | Only server authenticated  |
| API keys     | Certificate-based, no shared secrets | Shared secret in header    |
| OAuth/JWT    | Transport-layer identity             | Application-layer identity |
| VPN          | Per-connection, fine-grained         | Network-level, coarse      |

## Popular choices

| Tool            | Approach                          |
|-----------------|-----------------------------------|
| Istio/Envoy     | Automatic mTLS in service mesh    |
| Linkerd         | Automatic mTLS (on by default)    |
| HashiCorp Vault | PKI secrets engine, cert issuance |
| cert-manager    | K8s certificate management        |
| AWS ACM PCA     | Managed private CA                |
| SPIRE           | SPIFFE implementation             |

## When to use / when not to use

✅ Service-to-service in zero-trust, service mesh, regulated environments, replacing VPN
❌ Browser-to-server (use OAuth/OIDC), public APIs, environments where cert management is too complex
