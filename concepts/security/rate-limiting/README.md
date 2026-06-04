# Rate Limiting

## What is it?

Controlling the number of requests a client can make to a service within a time window, protecting against abuse and
ensuring fair resource usage.

## Why do we need it?

- Prevent abuse and DDoS
- Protect backend resources
- Fair usage across clients
- Cost control (expensive operations)
- API monetization (tier-based limits)

## How does it work?

### Algorithms

| Algorithm              | How                                                | Pros                       | Cons                               |
|------------------------|----------------------------------------------------|----------------------------|------------------------------------|
| Token Bucket           | Tokens added at fixed rate, request consumes token | Allows bursts, smooth      | Memory per client                  |
| Leaky Bucket           | Requests queue, processed at fixed rate            | Smooth output              | No burst tolerance                 |
| Fixed Window           | Count requests per time window                     | Simple                     | Boundary burst (2x at window edge) |
| Sliding Window Log     | Track each request timestamp                       | Accurate                   | Memory-heavy                       |
| Sliding Window Counter | Weighted average of current + previous window      | Accurate, memory-efficient | Approximate                        |

### Dimensions

| Dimension        | Example                             |
|------------------|-------------------------------------|
| Per-user/API key | 100 req/min per user                |
| Per-IP           | 1000 req/min per IP                 |
| Per-endpoint     | 10 req/min for /expensive-operation |
| Global           | 10,000 req/min total                |

## Key decisions

| Decision             | Options                               | Trade-off                     |
|----------------------|---------------------------------------|-------------------------------|
| Where to enforce     | API gateway vs application vs both    | Centralization vs granularity |
| Distributed counting | Redis vs local + sync                 | Accuracy vs latency           |
| Response on limit    | 429 + Retry-After vs queue vs degrade | UX vs protection              |
| Limit granularity    | Per-user, per-IP, per-endpoint        | Fairness vs complexity        |

## Response headers (standard)

```
X-RateLimit-Limit: 100
X-RateLimit-Remaining: 42
X-RateLimit-Reset: 1672531200
Retry-After: 30
```

## How is it different from...

| vs              | Rate Limiting                 | Other                                |
|-----------------|-------------------------------|--------------------------------------|
| Throttling      | Rejects excess requests       | Slows down (queues/delays)           |
| Circuit breaker | Protects backend from clients | Protects caller from failing backend |
| Bulkhead        | Limits request rate           | Limits concurrent resource usage     |
| DDoS protection | Application-layer, per-client | Network-layer, volumetric            |

## Popular choices

| Tool                       | Type                              |
|----------------------------|-----------------------------------|
| Redis + Lua scripts        | Distributed counter (most common) |
| Kong / API Gateway plugins | Gateway-level                     |
| Envoy rate limit service   | Mesh-level                        |
| AWS API Gateway            | Managed (usage plans)             |
| Cloudflare Rate Limiting   | Edge-level                        |

## When to use / when not to use

✅ Public APIs, expensive operations, multi-tenant systems, authentication endpoints

❌ Internal trusted services (usually), batch processing systems, when backpressure is more appropriate
