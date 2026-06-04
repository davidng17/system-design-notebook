# DNS (Domain Name System)

## What is it?

A hierarchical distributed naming system that translates human-readable domain names to IP addresses.

## Why do we need it?

- Human-friendly addressing
- Load distribution (multiple IPs, geo-routing)
- Service abstraction (change IPs without client changes)
- Failover via health-checked records

## How does it work?

```
Client → Recursive Resolver → Root NS → TLD NS → Authoritative NS → IP
              ↓ cached?
         Return cached record
```

### Record types

| Type  | Purpose                        | Example                     |
|-------|--------------------------------|-----------------------------|
| A     | Domain → IPv4                  | `api.example.com → 1.2.3.4` |
| AAAA  | Domain → IPv6                  |                             |
| CNAME | Alias → another domain         | `www → example.com`         |
| MX    | Mail routing                   |                             |
| TXT   | Verification, SPF, DKIM        |                             |
| SRV   | Service location (port + host) |                             |
| NS    | Delegate to nameserver         |                             |

## Key decisions

| Decision              | Options                                  | Trade-off                    |
|-----------------------|------------------------------------------|------------------------------|
| TTL                   | Low (30s) vs High (86400s)               | Flexibility vs resolver load |
| Routing policy        | Simple, weighted, latency, geo, failover | Complexity vs optimization   |
| Private vs public DNS | Split-horizon                            | Security vs simplicity       |

## How is it different from...

| vs                | DNS                                      | Other                         |
|-------------------|------------------------------------------|-------------------------------|
| Service discovery | Static, TTL-cached                       | Dynamic, real-time health     |
| Load balancer     | Client-side, no health awareness (basic) | Server-side, connection-aware |

## Popular choices

| Provider         | Strengths                                     |
|------------------|-----------------------------------------------|
| Route 53         | AWS integration, health checks, alias records |
| Cloudflare DNS   | Fast resolution, free tier, DDoS protection   |
| Google Cloud DNS | Low latency, anycast                          |
| NS1              | Advanced traffic steering, filter chains      |

## When to use / when not to use

✅ Every public service (it's mandatory), geo-routing, failover
❌ Not a replacement for proper load balancing or service discovery
