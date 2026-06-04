# Load Balancer

## What is it?

A component that distributes incoming network traffic across multiple backend servers to ensure no single server is
overwhelmed.

## Why do we need it?

- Horizontal scaling (add more servers)
- High availability (route around failures)
- Efficient resource utilization
- SSL termination offloading

## How does it work?

```
Clients → Load Balancer → Server 1
                        → Server 2
                        → Server 3
```

### L4 vs L7

| Layer            | Operates on         | Can see                     | Use case                           |
|------------------|---------------------|-----------------------------|------------------------------------|
| L4 (Transport)   | TCP/UDP connections | IP, port                    | Raw throughput, non-HTTP           |
| L7 (Application) | HTTP requests       | URL, headers, cookies, body | Content-based routing, A/B testing |

### Algorithms

| Algorithm            | How it works                         | Best for                       |
|----------------------|--------------------------------------|--------------------------------|
| Round Robin          | Rotate sequentially                  | Equal-capacity servers         |
| Weighted Round Robin | Rotate with weights                  | Mixed-capacity servers         |
| Least Connections    | Pick server with fewest active conns | Varying request durations      |
| IP Hash              | Hash client IP → consistent server   | Session affinity (stateful)    |
| Random               | Random pick                          | Simple, surprisingly effective |

## Key decisions

| Decision            | Options                              | Trade-off                   |
|---------------------|--------------------------------------|-----------------------------|
| L4 vs L7            | L4 = fast/simple, L7 = smart routing | Performance vs flexibility  |
| Health check type   | TCP, HTTP, gRPC                      | Accuracy vs overhead        |
| Session persistence | None, cookie, IP                     | Scalability vs statefulness |
| Placement           | Edge, internal, per-service          | Blast radius vs complexity  |

## How is it different from...

| vs                 | Load Balancer                    | Other                                        |
|--------------------|----------------------------------|----------------------------------------------|
| Reverse proxy      | Focuses on distribution + health | Focuses on proxying + transforms             |
| API gateway        | Transport/routing layer          | Business logic (auth, rate limit, transform) |
| DNS load balancing | Connection-aware, real-time      | TTL-cached, no connection awareness          |

## Popular choices

| Tool         | Type           | Strengths                            |
|--------------|----------------|--------------------------------------|
| AWS ALB/NLB  | Managed L7/L4  | Auto-scaling, native AWS integration |
| NGINX        | Software L7    | Versatile, high performance          |
| HAProxy      | Software L4/L7 | Battle-tested, low latency           |
| Envoy        | Software L7    | Modern, gRPC-native, observability   |
| GCP Cloud LB | Managed        | Global anycast, auto-scaling         |

## When to use / when not to use

✅ Multiple instances of a service, high availability requirements, SSL termination
❌ Single instance, client-side load balancing sufficient (service mesh)
