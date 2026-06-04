# Event Streaming

## What is it?

A log-based messaging system where events are appended to an ordered, immutable log. Consumers read from the log at
their own pace and can replay from any position.

## Why do we need it?

- Event replay (reprocess from any point in time)
- Multiple consumers read same events independently
- High throughput (sequential I/O, batching)
- Event sourcing and CQRS patterns
- Real-time data pipelines

## How does it work?

```
Producer → Topic (partitioned log) → Consumer Group A (offset 150)
                                   → Consumer Group B (offset 80)
```

### Core concepts

| Concept        | Description                                                         |
|----------------|---------------------------------------------------------------------|
| Topic          | Named log/stream of events                                          |
| Partition      | Ordered subset of a topic (parallelism unit)                        |
| Offset         | Position in a partition (consumer tracks this)                      |
| Consumer group | Set of consumers sharing partitions (each partition → one consumer) |
| Retention      | How long events are kept (time or size based)                       |

### Ordering guarantees

- **Within a partition**: Strict ordering
- **Across partitions**: No ordering guarantee
- **Partition key**: Same key → same partition → ordered

## Key decisions

| Decision             | Options                                      | Trade-off                     |
|----------------------|----------------------------------------------|-------------------------------|
| Partitions per topic | Few vs many                                  | Ordering vs parallelism       |
| Retention            | Hours vs days vs infinite                    | Storage cost vs replay window |
| Partition key        | Entity ID, tenant, random                    | Ordering vs hot partitions    |
| Exactly-once         | Idempotent producer + transactional consumer | Complexity vs correctness     |

## How is it different from...

| vs            | Event Streaming                   | Other                            |
|---------------|-----------------------------------|----------------------------------|
| Message queue | Log-based, replay, multi-consumer | Point-to-point, consumed once    |
| Pub/Sub       | Persistent, ordered, replay       | Ephemeral, fan-out               |
| Database CDC  | General event bus                 | Captures DB changes specifically |

## Popular choices

| Tool             | Strengths                                       |
|------------------|-------------------------------------------------|
| Apache Kafka     | De facto standard, ecosystem (Connect, Streams) |
| AWS Kinesis      | Managed, AWS integration                        |
| Redpanda         | Kafka-compatible, no JVM, faster                |
| Apache Pulsar    | Multi-tenancy, tiered storage                   |
| Azure Event Hubs | Kafka-compatible, managed                       |

## When to use / when not to use

✅ Event-driven architecture, data pipelines, CDC, audit logs, high-throughput ingestion, event sourcing
❌ Simple task queues, request-reply patterns, low-volume messaging (overkill)
