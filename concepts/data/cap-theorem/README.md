# CAP Theorem

## What is it?

A distributed system can provide at most **two of three** guarantees simultaneously:

- **Consistency**: Every read receives the most recent write
- **Availability**: Every request receives a response (not error)
- **Partition tolerance**: System continues operating despite network partitions

Since network partitions are inevitable in distributed systems, the real choice is **CP vs AP** during a partition.

## Why do we need to understand it?

- Guides database/system selection
- Sets expectations for behavior during failures
- Informs trade-off discussions in design reviews

## How does it work?

### During a network partition:

| Choice | Behavior                                   | Sacrifice                           |
|--------|--------------------------------------------|-------------------------------------|
| CP     | Reject requests to maintain consistency    | Availability (some requests fail)   |
| AP     | Serve requests with potentially stale data | Consistency (reads may be outdated) |

### In practice (no partition):

When the network is healthy, you can have all three. The theorem only forces a choice during partitions.

```
Normal operation: C + A + P (all fine)
Network partition: Choose C or A
```

## Real-world examples

| System              | Choice       | Behavior during partition              |
|---------------------|--------------|----------------------------------------|
| ZooKeeper           | CP           | Minority partition becomes unavailable |
| etcd                | CP           | Raft requires majority quorum          |
| Cassandra           | AP (tunable) | Serves stale reads, reconciles later   |
| DynamoDB            | AP (default) | Eventually consistent reads            |
| MongoDB             | CP           | Primary election, brief unavailability |
| PostgreSQL (single) | CA           | No partition tolerance (single node)   |

## Key nuances

- **CAP is about partitions**, not normal operation
- **PACELC** extends CAP: during Partition choose A or C; Else (normal) choose Latency or Consistency
- **Tunable consistency**: Many systems let you choose per-request (e.g., Cassandra quorum reads)
- **Consistency spectrum**: Linearizable → Sequential → Causal → Eventual

## PACELC extension

| System      | Partition (PA/PC) | Else (EL/EC)    |
|-------------|-------------------|-----------------|
| Cassandra   | PA                | EL              |
| DynamoDB    | PA                | EL              |
| MongoDB     | PC                | EC              |
| CockroachDB | PC                | EC              |
| Cosmos DB   | PA/PC (tunable)   | EL/EC (tunable) |

## How is it different from...

| vs   | CAP                            | Other                                                                      |
|------|--------------------------------|----------------------------------------------------------------------------|
| ACID | Distributed system constraints | Single-node transaction guarantees                                         |
| BASE | Theorem (constraint)           | Design philosophy (Basically Available, Soft state, Eventually consistent) |

## When it matters in design

- Choosing between databases for a use case
- Deciding read consistency level for an API
- Designing multi-region architectures
- Handling split-brain scenarios
