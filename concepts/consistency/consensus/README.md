# Consensus (Raft / Paxos)

## What is it?

Algorithms that allow a group of distributed nodes to agree on a single value (or sequence of values) even when some
nodes fail. The foundation for replicated state machines.

## Why do we need it?

- Leader election (who's the primary?)
- Replicated logs (same order of operations across nodes)
- Distributed coordination (locks, config, membership)
- Strong consistency in distributed systems

## How does it work?

### Raft (most common today)

```
Leader → AppendEntries (log replication) → Followers
         ↓ majority ACK
      Commit entry
         ↓ leader fails
Followers → Election timeout → RequestVote → New leader elected
```

| Component | Role                                        |
|-----------|---------------------------------------------|
| Leader    | Accepts writes, replicates to followers     |
| Follower  | Replicates leader's log, votes in elections |
| Candidate | Follower that starts an election            |

### Key properties

| Property            | Guarantee                                                                      |
|---------------------|--------------------------------------------------------------------------------|
| Election safety     | At most one leader per term                                                    |
| Log matching        | If two logs have same entry at same index, all preceding entries are identical |
| Leader completeness | Committed entries appear in all future leaders' logs                           |

### Raft vs Paxos

| Aspect            | Raft                                     | Paxos                                |
|-------------------|------------------------------------------|--------------------------------------|
| Understandability | Designed for clarity                     | Notoriously hard to understand       |
| Leader            | Strong leader required                   | Leaderless (Multi-Paxos adds leader) |
| Implementation    | Straightforward                          | Many variants, subtle bugs           |
| Performance       | Good (single round-trip for replication) | Similar (with Multi-Paxos)           |

## Key decisions

| Decision           | Options                                  | Trade-off                                    |
|--------------------|------------------------------------------|----------------------------------------------|
| Cluster size       | 3, 5, 7 nodes                            | Fault tolerance vs latency (majority needed) |
| Read consistency   | Leader reads vs follower reads           | Consistency vs throughput                    |
| Membership changes | Joint consensus vs single-server changes | Safety vs simplicity                         |

### Fault tolerance by cluster size

| Nodes | Tolerates failures | Majority |
|-------|--------------------|----------|
| 3     | 1                  | 2        |
| 5     | 2                  | 3        |
| 7     | 3                  | 4        |

## How is it different from...

| vs              | Consensus                                          | Other                                          |
|-----------------|----------------------------------------------------|------------------------------------------------|
| 2PC             | Fault-tolerant, progress despite minority failures | Blocks if coordinator or any participant fails |
| Gossip          | Strong agreement, ordered                          | Eventual, unordered, probabilistic             |
| Leader election | Consensus is the mechanism                         | Leader election is one use case                |

## Popular choices

| System      | Algorithm        | Use case                         |
|-------------|------------------|----------------------------------|
| etcd        | Raft             | Kubernetes state, distributed KV |
| ZooKeeper   | ZAB (Paxos-like) | Coordination, config, locks      |
| Consul      | Raft             | Service discovery, KV            |
| CockroachDB | Raft (per-range) | Distributed SQL                  |
| TiKV        | Raft             | Distributed KV (TiDB storage)    |

## When to use / when not to use

✅ Metadata storage, leader election, distributed locks, configuration management, replicated state machines
❌ High-throughput data path (consensus adds latency), large cluster sizes (>7 impractical), when eventual consistency is
acceptable
