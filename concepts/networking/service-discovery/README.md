# Service Discovery

## What is it?

A mechanism for services to find the network locations (IP + port) of other services dynamically, without hardcoding
addresses.

## Why do we need it?

- Containers/instances are ephemeral (IPs change)
- Auto-scaling adds/removes instances
- Deployments shift traffic
- Avoid config file sprawl

## How does it work?

### Client-side discovery

```
Service A → Registry (lookup Service B) → Pick instance → Call directly
```

### Server-side discovery

```
Service A → Load Balancer/Router → Registry (lookup) → Route to instance
```

### Registration

| Method                   | How                                             |
|--------------------------|-------------------------------------------------|
| Self-registration        | Service registers itself on startup, heartbeats |
| Third-party registration | Platform (K8s, ECS) registers automatically     |

## Key decisions

| Decision                   | Options                                       | Trade-off                   |
|----------------------------|-----------------------------------------------|-----------------------------|
| Client-side vs server-side | Client = fewer hops, Server = simpler clients | Complexity location         |
| Consistency model          | CP (strong) vs AP (eventual)                  | Availability vs correctness |
| Health checking            | Service-reported vs external prober           | Accuracy vs overhead        |
| DNS-based vs API-based     | DNS = universal, API = richer metadata        | Simplicity vs features      |

## How is it different from...

| vs            | Service Discovery         | Other                        |
|---------------|---------------------------|------------------------------|
| DNS           | Dynamic, real-time health | TTL-cached, slow propagation |
| Load balancer | Registry of all instances | Routes to healthy subset     |
| Config files  | Dynamic, auto-updated     | Static, manual updates       |

## Popular choices

| Tool                    | Type                  | Strengths                         |
|-------------------------|-----------------------|-----------------------------------|
| Kubernetes DNS/Services | Platform-native       | Automatic, no extra infra         |
| Consul                  | Dedicated registry    | Multi-DC, health checks, KV store |
| etcd                    | KV store + watch      | Strong consistency (Raft)         |
| Eureka                  | Client-side (Netflix) | AP model, Java ecosystem          |
| AWS Cloud Map           | Managed               | ECS/EKS integration, DNS + API    |

## When to use / when not to use

✅ Microservices, dynamic scaling, container orchestration, multi-environment
❌ Static infrastructure, few services with fixed IPs, monolith
