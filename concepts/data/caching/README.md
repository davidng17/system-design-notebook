# Caching

## What is it?

Storing copies of frequently accessed data in a faster storage layer to reduce latency and load on the primary data
source.

## Why do we need it?

- Reduce database load
- Lower latency (memory vs disk)
- Handle read-heavy workloads
- Absorb traffic spikes

## How does it work?

### Strategies

| Strategy                  | Flow                                               | Best for                             |
|---------------------------|----------------------------------------------------|--------------------------------------|
| Cache-aside (lazy)        | App checks cache → miss → read DB → populate cache | General purpose, read-heavy          |
| Read-through              | Cache itself fetches from DB on miss               | Simpler app code                     |
| Write-through             | Write to cache + DB synchronously                  | Strong consistency                   |
| Write-behind (write-back) | Write to cache, async flush to DB                  | Write-heavy, eventual consistency OK |
| Write-around              | Write to DB only, cache on read                    | Infrequently re-read data            |

### Eviction policies

| Policy                      | How                       | Use case             |
|-----------------------------|---------------------------|----------------------|
| LRU (Least Recently Used)   | Evict oldest access       | General purpose      |
| LFU (Least Frequently Used) | Evict lowest access count | Hot/cold data        |
| TTL (Time To Live)          | Expire after duration     | Time-sensitive data  |
| Random                      | Random eviction           | Simple, low overhead |

## Key decisions

| Decision                  | Options                             | Trade-off                     |
|---------------------------|-------------------------------------|-------------------------------|
| Cache location            | Client, CDN, app-level, distributed | Latency vs consistency        |
| Invalidation              | TTL, event-driven, manual purge     | Freshness vs complexity       |
| Serialization             | JSON, Protobuf, MessagePack         | Readability vs size/speed     |
| Cache stampede prevention | Locking, probabilistic early expiry | Complexity vs thundering herd |

## Cache invalidation patterns

- **TTL-based**: Simple but stale window exists
- **Event-driven**: Publish invalidation on write (CDC, pub/sub)
- **Versioned keys**: `user:123:v5` — never invalidate, just increment

## How is it different from...

| vs                   | Application Cache        | Other                    |
|----------------------|--------------------------|--------------------------|
| CDN                  | App-layer, dynamic data  | Edge, static/semi-static |
| Database buffer pool | Explicit, app-controlled | Implicit, DB-managed     |
| Memoization          | Distributed, shared      | In-process, per-instance |

## Popular choices

| Tool      | Strengths                                    |
|-----------|----------------------------------------------|
| Redis     | Rich data structures, pub/sub, Lua scripting |
| Memcached | Simple, multi-threaded, pure cache           |
| Hazelcast | JVM-native, distributed computing            |
| Caffeine  | In-process (Java), near-zero latency         |
| Ristretto | In-process (Go), admission policy            |

## When to use / when not to use

✅ Read-heavy workloads, expensive computations, session storage, rate limiting counters
❌ Write-heavy with strong consistency needs, data too large to fit in memory, low-read data
