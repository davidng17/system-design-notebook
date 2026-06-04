# 001: Designing a Rate Limiter

## 1. Context & Problem Statement

* **The Scenario:** An API gateway receives millions of requests per second from diverse clients. Without throttling, a
  single abusive client can exhaust resources and degrade service for everyone.
* **The Problem:** We need to make sub-millisecond allow/deny decisions per request while supporting multiple
  rate-limiting strategies (per-client, per-endpoint) and eventually scaling across multiple gateway instances.
* **Constraints:** < 1ms decision latency, 10K+ decisions/sec per instance, fail-open on limiter failure (availability
  over strictness).

## 2. Definition of Done (DoD)

- [ ] Token bucket algorithm correctly limits requests to configured rate.
- [ ] Sliding window counter algorithm implemented as alternative.
- [ ] Burst handling: allows short bursts up to bucket capacity without false denials.
- [ ] Thread-safe under concurrent access (mutex / CAS).
- [ ] Benchmark: > 10K ops/sec with P99 < 1ms on single instance.
- [ ] Unit tests cover: exact boundary, burst, refill timing, concurrent access.

## 3. Proposed Architecture & Solutions

```mermaid
flowchart LR
    Client([API Client]) -->|HTTP Request| Limiter

    subgraph Rate Limiter
        Limiter[Allow / Deny Decision]
        Store[(Token/Counter State\nIn-memory or Redis)]
        Limiter <-->|Check & update quota| Store
    end

    Limiter -->|Forward if allowed| API[Upstream API]
```

**API Contract:**

```
RateLimiter.Allow(clientID string) → (allowed bool, remaining int, resetAt time)
```

### Option A: Token Bucket

* **How it works:** Each client has a bucket with capacity `C` tokens. Tokens refill at rate `R/sec`. Each request
  consumes 1 token. If bucket is empty → deny.
* **Pros:** Allows controlled bursts (up to C), simple O(1) logic, memory-efficient.
* **Cons:** Doesn't give a precise count of requests in a time window — a burst at window boundary can exceed the "
  per-second" rate momentarily.

### Option B: Sliding Window Log

* **How it works:** Store timestamp of every request in a sorted set. On new request, remove entries older than the
  window, count remaining. If count ≥ limit → deny.
* **Pros:** Perfectly accurate — no boundary issues.
* **Cons:** O(n) memory per client (stores every timestamp), expensive cleanup at high throughput.

### Option C: Sliding Window Counter (Hybrid)

* **How it works:** Combine fixed window counts with a weighted overlap.
  `count = prev_window_count * overlap% + current_window_count`. If count ≥ limit → deny.
* **Pros:** O(1) time and space, smooths boundary spikes, nearly as accurate as log.
* **Cons:** Approximate — can under/over-count by a small margin at window edges.

## 4. Architectural Decision & Trade-offs

We chose **Option A (Token Bucket) as primary, Option C (Sliding Window Counter) as alternative** because:

| Decision                           | Alternative        | Why                                                               |
|------------------------------------|--------------------|-------------------------------------------------------------------|
| Token bucket as primary            | Leaky bucket       | Allows controlled bursts, simpler to reason about                 |
| In-memory storage first            | Redis from start   | Proves algorithm correctness before adding distributed complexity |
| Fail-open on errors                | Fail-closed        | Availability over strictness for most API use cases               |
| Sliding window counter as 2nd impl | Sliding window log | O(1) space vs O(n), acceptable accuracy trade-off                 |

**Scalability path:**

- Single instance: in-memory map with mutex
- Multi-instance: Redis with Lua scripts for atomicity
- Global rate limiting: consistent hashing to shard clients across limiter nodes

**Complexity:**

- Time: O(1) per request (both algorithms)
- Space: O(n) where n = number of active clients

## 5. Proof of Concept (PoC)

* [Go Implementation](poc/go) — Token bucket + sliding window counter with goroutine-safe access.
* [Java Implementation](poc/java) — Same algorithms using `AtomicLong` and `ConcurrentHashMap`.

## 6. Benchmarks & Verification

<!-- Paste results after implementation -->

```
# Example expected output:
# go test -bench=. -benchmem
# BenchmarkTokenBucket-8     5000000    230 ns/op    0 B/op    0 allocs/op
# BenchmarkSlidingWindow-8   3000000    380 ns/op   48 B/op    1 allocs/op
```
