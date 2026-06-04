# Partitioning (Sharding)

## What is it?

Splitting a large dataset across multiple nodes so each node holds a subset of the data. Each piece is called a
partition (or shard).

## Why do we need it?

- Dataset too large for single node
- Write throughput exceeds single node capacity
- Distribute load across machines
- Isolate tenants or workloads

## How does it work?

### Partitioning strategies

| Strategy           | How                               | Pros               | Cons                               |
|--------------------|-----------------------------------|--------------------|------------------------------------|
| Hash-based         | Hash(key) mod N → partition       | Even distribution  | No range queries                   |
| Range-based        | Key ranges → partitions           | Range queries work | Hot spots if access skewed         |
| Directory-based    | Lookup table maps key → partition | Flexible           | Lookup table = bottleneck          |
| Consistent hashing | Hash ring, minimal redistribution | Good rebalancing   | Uneven with few nodes (use vnodes) |

### Partition key selection

The most critical decision. A good partition key:

- Has high cardinality (many distinct values)
- Distributes writes evenly
- Aligns with query patterns (avoid cross-partition queries)

## Key decisions

| Decision                | Options                       | Trade-off                         |
|-------------------------|-------------------------------|-----------------------------------|
| Partition key           | Single field vs composite     | Query flexibility vs distribution |
| Number of partitions    | Fixed vs dynamic              | Simplicity vs elasticity          |
| Rebalancing             | Manual vs automatic           | Control vs operational ease       |
| Cross-partition queries | Scatter-gather vs denormalize | Consistency vs performance        |

## Common problems

| Problem                  | Cause                          | Mitigation                                    |
|--------------------------|--------------------------------|-----------------------------------------------|
| Hot spots                | Skewed key (celebrity problem) | Add random suffix, split hot partitions       |
| Cross-partition joins    | Data split across shards       | Denormalize, application-level joins          |
| Rebalancing storms       | Adding/removing nodes          | Consistent hashing, gradual migration         |
| Global secondary indexes | Index spans partitions         | Local index (scatter) vs global index (async) |

## How is it different from...

| vs                      | Partitioning              | Other                              |
|-------------------------|---------------------------|------------------------------------|
| Replication             | Different data per node   | Same data, multiple copies         |
| Table partitioning (DB) | Across machines           | Within single DB instance          |
| Federation              | Split by function/service | Split by data within same function |

## Popular choices

| System      | Partitioning model                         |
|-------------|--------------------------------------------|
| Cassandra   | Consistent hashing (partition key → token) |
| MongoDB     | Range or hash sharding                     |
| DynamoDB    | Hash-based (partition key)                 |
| Vitess      | Application-level sharding for MySQL       |
| CockroachDB | Automatic range-based splits               |

## When to use / when not to use

✅ Data exceeds single node, need write scaling, multi-tenant isolation
❌ Data fits on one node, heavy cross-partition queries, can scale vertically instead
