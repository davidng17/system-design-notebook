# Rate Limiter

## Problem Statement

Design a rate limiter that controls the number of requests a client can send within a time window. Used in APIs, web
servers, and distributed systems to prevent abuse and ensure fair resource usage.

## Constraints & Requirements

### Functional

- Limit requests per client (by IP or API key)
- Support multiple algorithms: token bucket, sliding window log, sliding window counter
- Return appropriate response (allow/deny) with remaining quota info

### Non-functional

- Throughput: handle 10K+ decisions/sec per instance
- Latency: < 1ms per decision
- Availability: fail-open (allow traffic if limiter is down)

## Definition of Done

- [ ] Core algorithm implemented in Go and Java
- [ ] Unit tests with edge cases (burst, boundary, reset)
- [ ] Benchmark results documented
- [ ] Design doc completed with trade-off analysis
- [ ] At least 2 algorithm variants implemented
