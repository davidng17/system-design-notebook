# Pub/Sub (Publish-Subscribe)

## What is it?

A messaging pattern where publishers send messages to a topic without knowing who will receive them, and subscribers
receive all messages from topics they subscribe to.

## Why do we need it?

- Fan-out: one event → many consumers
- Decouple publishers from subscribers
- Event-driven architectures
- Broadcast notifications

## How does it work?

```
Publisher → Topic → Subscriber A (gets all messages)
                 → Subscriber B (gets all messages)
                 → Subscriber C (gets all messages)
```

### vs Queue (point-to-point)

```
Queue:   Producer → Queue → ONE Consumer (competing consumers)
Pub/Sub: Publisher → Topic → ALL Subscribers (fan-out)
```

### Subscription types

| Type      | Behavior                                  |
|-----------|-------------------------------------------|
| Push      | Broker delivers to subscriber endpoint    |
| Pull      | Subscriber polls for new messages         |
| Streaming | Long-lived connection, real-time delivery |

## Key decisions

| Decision                      | Options                                 | Trade-off                 |
|-------------------------------|-----------------------------------------|---------------------------|
| Push vs pull                  | Push = low latency, Pull = backpressure | Complexity vs control     |
| Filtering                     | Topic-based vs content-based            | Simplicity vs flexibility |
| Ordering                      | Ordered vs unordered                    | Throughput vs correctness |
| Durability                    | Ephemeral vs persistent subscriptions   | Speed vs reliability      |
| At-least-once vs at-most-once | Retry vs fire-and-forget                | Reliability vs duplicates |

## How is it different from...

| vs               | Pub/Sub                            | Other                              |
|------------------|------------------------------------|------------------------------------|
| Message queue    | Fan-out (all subscribers get it)   | Competing consumers (one gets it)  |
| Event streaming  | Ephemeral delivery, no replay      | Persistent log, replay from offset |
| Webhooks         | Managed delivery, retry, filtering | Direct HTTP callback               |
| Observer pattern | Distributed, cross-service         | In-process, same application       |

## Popular choices

| Tool                       | Strengths                           |
|----------------------------|-------------------------------------|
| Google Cloud Pub/Sub       | Managed, global, exactly-once       |
| AWS SNS                    | Managed, fan-out to SQS/Lambda/HTTP |
| Redis Pub/Sub              | Simple, low latency, ephemeral      |
| NATS                       | Lightweight, high performance       |
| RabbitMQ (fanout exchange) | Flexible routing, durable           |

## Common patterns

- **SNS + SQS**: Fan-out + per-subscriber buffering
- **Topic → Filter → Queue**: Selective fan-out
- **Event bus**: Central pub/sub for domain events

## When to use / when not to use

✅ Event notifications, fan-out to multiple services, webhooks, real-time updates
❌ Need replay (use event streaming), need exactly-one-consumer (use queue), need ordering guarantees
