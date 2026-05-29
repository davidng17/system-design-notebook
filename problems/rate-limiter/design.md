# Design: Rate Limiter

## Approach

```
Client Request → Rate Limiter → Allow/Deny
                     │
                     ▼
              Storage (in-memory / Redis)
```

Implement multiple algorithms to compare trade-offs:
1. **Token Bucket** — smooth bursts, simple implementation
2. **Sliding Window Counter** — accurate, memory-efficient hybrid

## Key Decisions & Trade-offs

| Decision | Alternative | Why |
|----------|-------------|-----|
| Token bucket as primary | Leaky bucket | Allows controlled bursts, simpler to reason about |
| In-memory storage first | Redis from start | Proves algorithm correctness before adding distributed complexity |
| Fail-open on errors | Fail-closed | Availability over strictness for most API use cases |

## API Contract

```
RateLimiter.Allow(clientID string) → (allowed bool, remaining int, resetAt time)
```

## Complexity Analysis

### Token Bucket
- Time: O(1) per request
- Space: O(n) where n = number of clients

### Sliding Window Counter
- Time: O(1) per request
- Space: O(n) where n = number of clients

## Scalability Considerations

- Single instance: in-memory map with mutex
- Multi-instance: Redis with Lua scripts for atomicity
- Global rate limiting: consistent hashing to shard clients across limiter nodes

## What I Learned

<!-- Fill in after implementation -->
