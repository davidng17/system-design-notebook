# Eventual Consistency

## What is it?

A consistency model where, given no new updates, all replicas will eventually converge to the same value. Reads may
return stale data temporarily, but the system will become consistent.

## Why do we need it?

- Strong consistency requires coordination (latency, availability cost)
- Many use cases tolerate brief staleness
- Enables high availability and partition tolerance (AP in CAP)
- Better performance for geo-distributed systems

## How does it work?

```
Write to Node A → Async replicate → Node B (stale briefly) → Eventually consistent
                                   → Node C (stale briefly) → Eventually consistent
```

### Consistency spectrum

```
Strong (linearizable) → Sequential → Causal → Read-your-writes → Monotonic → Eventual
     ← stronger                                                        weaker →
     ← slower/less available                              faster/more available →
```

### Conflict resolution (when concurrent writes happen)

| Strategy                | How                                 | Trade-off                           |
|-------------------------|-------------------------------------|-------------------------------------|
| Last-write-wins (LWW)   | Timestamp decides                   | Simple but loses data               |
| Version vectors         | Track causal history                | Correct but complex                 |
| CRDTs                   | Mathematically mergeable data types | No conflicts but limited operations |
| Application-level merge | Custom logic                        | Flexible but complex                |

## Key decisions

| Decision            | Options                                | Trade-off                     |
|---------------------|----------------------------------------|-------------------------------|
| Conflict resolution | LWW vs CRDTs vs custom merge           | Simplicity vs correctness     |
| Read consistency    | Eventual vs read-your-writes vs quorum | Performance vs UX             |
| Anti-entropy        | Gossip vs read-repair vs merkle trees  | Convergence speed vs overhead |
| Staleness tolerance | Seconds vs minutes                     | UX vs performance             |

## Common patterns to improve UX

| Pattern            | How                                                      |
|--------------------|----------------------------------------------------------|
| Read-your-writes   | After write, read from same node or wait for replication |
| Monotonic reads    | Stick to same replica (session affinity)                 |
| Causal consistency | Track dependencies, ensure causal order                  |
| Optimistic UI      | Show write immediately, reconcile later                  |

## How is it different from...

| vs                 | Eventual Consistency   | Other                                                                      |
|--------------------|------------------------|----------------------------------------------------------------------------|
| Strong consistency | May return stale data  | Always returns latest write                                                |
| Causal consistency | No ordering guarantees | Preserves cause-effect order                                               |
| BASE               | Consistency model      | Design philosophy (Basically Available, Soft state, Eventually consistent) |

## Popular choices

| System    | Consistency model                                                     |
|-----------|-----------------------------------------------------------------------|
| DynamoDB  | Eventually consistent reads (default), strongly consistent (optional) |
| Cassandra | Tunable (ONE, QUORUM, ALL)                                            |
| S3        | Strong read-after-write (since 2020)                                  |
| DNS       | Eventually consistent (TTL-based)                                     |
| CouchDB   | Eventual with MVCC conflict detection                                 |

## When to use / when not to use

✅ Social media feeds, product catalogs, analytics, caching layers, DNS, CDN
❌ Financial transactions, inventory counts (oversell risk), anything where stale reads cause business harm
