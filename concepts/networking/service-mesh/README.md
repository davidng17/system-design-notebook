# Service Mesh

## What is it?

A dedicated infrastructure layer for managing service-to-service (east-west) communication, typically implemented as
sidecar proxies alongside each service instance.

## Why do we need it?

- Consistent observability across all services
- mTLS without application code changes
- Traffic management (canary, retries, circuit breaking)
- Decouple networking concerns from application code

## How does it work?

```
Service A → Sidecar Proxy A → Sidecar Proxy B → Service B
                    ↕                    ↕
              Control Plane (config, certs, policies)
```

### Components

| Component             | Role                                         |
|-----------------------|----------------------------------------------|
| Data plane (sidecars) | Intercept all traffic, enforce policies      |
| Control plane         | Push config, manage certs, collect telemetry |

## Key decisions

| Decision             | Options                                        | Trade-off                   |
|----------------------|------------------------------------------------|-----------------------------|
| Sidecar vs proxyless | Sidecar = universal, Proxyless = less overhead | Latency vs language support |
| Full mesh vs partial | All services vs critical paths only            | Consistency vs complexity   |
| mTLS mode            | Strict vs permissive                           | Security vs migration ease  |
| When to adopt        | Day 1 vs retrofit                              | Overhead vs need            |

## How is it different from...

| vs                       | Service Mesh                          | Other                          |
|--------------------------|---------------------------------------|--------------------------------|
| API gateway              | East-west (internal)                  | North-south (external clients) |
| Library-based (Hystrix)  | Language-agnostic, no code changes    | Per-language, code dependency  |
| Kubernetes NetworkPolicy | L7 traffic management + observability | L3/L4 allow/deny only          |

## Popular choices

| Tool                | Strengths                                  |
|---------------------|--------------------------------------------|
| Istio               | Feature-rich, Envoy-based, large community |
| Linkerd             | Lightweight, Rust proxy, simpler           |
| Consul Connect      | HashiCorp ecosystem, multi-platform        |
| AWS App Mesh        | Managed, ECS/EKS integration               |
| Cilium Service Mesh | eBPF-based, no sidecar option              |

## When to use / when not to use

✅ Many microservices, need consistent mTLS/observability, polyglot services, complex traffic routing
❌ Few services, monolith, team can't absorb operational complexity, latency-critical paths where sidecar overhead
matters
