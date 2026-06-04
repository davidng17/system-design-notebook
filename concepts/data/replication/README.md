# Replication

## What is it?

Maintaining copies of the same data on multiple nodes to improve availability, fault tolerance, and read throughput.

## Why do we need it?

- High availability (survive node failures)
- Read scaling (distribute reads across replicas)
- Geographic locality (replicas near users)
- Disaster recovery

## How does it work?

### Topologies

| Topology                          | Flow                                          | Use case                         |
|-----------------------------------|-----------------------------------------------|----------------------------------|
| Leader-follower (primary-replica) | Writes → leader, reads → followers            | Most common, simple              |
| Multi-leader                      | Writes → any leader, sync between leaders     | Multi-DC, offline clients        |
| Leaderless (quorum)               | Writes/reads → multiple nodes, quorum decides | High availability (Dynamo-style) |

### Sync modes

| Mode             | Behavior                      | Trade-off                   |
|------------------|-------------------------------|-----------------------------|
| Synchronous      | Leader waits for follower ACK | Consistency ↑, Latency ↑    |
| Asynchronous     | Leader doesn't wait           | Latency ↓, Data loss risk ↑ |
| Semi-synchronous | Wait for 1 of N followers     | Balance                     |

## Key decisions

| Decision            | Options                           | Trade-off                  |
|---------------------|-----------------------------------|----------------------------|
| Sync vs async       | Sync = durable, Async = fast      | Consistency vs performance |
| Replication factor  | 2, 3, 5                           | Durability vs storage cost |
| Read-from-replica   | Always vs only for stale-OK reads | Throughput vs consistency  |
| Conflict resolution | Last-write-wins, merge, custom    | Simplicity vs correctness  |

## Replication lag problems

| Problem          | Cause                               | Solution                            |
|------------------|-------------------------------------|-------------------------------------|
| Read-your-writes | Read hits stale replica             | Read from leader after write        |
| Monotonic reads  | Different replicas at different lag | Sticky sessions                     |
| Causal ordering  | Events arrive out of order          | Version vectors, causal consistency |

## How is it different from...

| vs                    | Replication                | Other                              |
|-----------------------|----------------------------|------------------------------------|
| Partitioning/Sharding | Same data, multiple copies | Different data, split across nodes |
| Backup                | Real-time, online          | Point-in-time, offline             |
| Caching               | Source of truth, durable   | Derived, ephemeral                 |

## Popular choices

| System      | Replication model                                 |
|-------------|---------------------------------------------------|
| PostgreSQL  | Leader-follower (streaming replication)           |
| MySQL       | Leader-follower (binlog), Group Replication       |
| MongoDB     | Replica sets (leader-follower with auto-failover) |
| Cassandra   | Leaderless (quorum-based)                         |
| CockroachDB | Raft-based consensus per range                    |

## When to use / when not to use

✅ High availability requirements, read-heavy workloads, multi-region deployments
❌ Single-node sufficient, write-heavy with strong consistency (adds latency), cost-sensitive with low traffic
