# Message Queues

## What is it?

An asynchronous communication mechanism where producers send messages to a queue and consumers pull messages for
processing. Messages are stored until consumed.

## Why do we need it?

- Decouple producers from consumers
- Buffer traffic spikes (absorb bursts)
- Guarantee delivery (at-least-once)
- Enable async processing (offload slow work)

## How does it work?

```
Producer → Queue → Consumer
              ↓
         (persisted until ACK'd)
```

### Delivery semantics

| Semantic      | Behavior                           | Complexity                               |
|---------------|------------------------------------|------------------------------------------|
| At-most-once  | Fire and forget, may lose messages | Low                                      |
| At-least-once | Retry until ACK, may duplicate     | Medium                                   |
| Exactly-once  | No loss, no duplicates             | High (often at-least-once + idempotency) |

### Visibility timeout / ACK

1. Consumer receives message → message becomes invisible
2. Consumer processes → sends ACK → message deleted
3. If no ACK within timeout → message reappears for retry

## Key decisions

| Decision                | Options                     | Trade-off                   |
|-------------------------|-----------------------------|-----------------------------|
| Ordering                | FIFO vs best-effort         | Throughput vs correctness   |
| DLQ (Dead Letter Queue) | Yes vs no                   | Debuggability vs complexity |
| Batch size              | Single vs batch consume     | Latency vs throughput       |
| Retention               | Delete on ACK vs time-based | Storage vs replay ability   |

## How is it different from...

| vs                      | Message Queue                         | Other                                |
|-------------------------|---------------------------------------|--------------------------------------|
| Event streaming (Kafka) | Point-to-point, message consumed once | Log-based, multiple consumers replay |
| Pub/Sub                 | One consumer per message              | Fan-out to many subscribers          |
| RPC/HTTP                | Async, buffered                       | Sync, immediate response             |
| Database as queue       | Purpose-built, efficient              | Polling, locking, poor at scale      |

## Popular choices

| Tool                  | Strengths                                     |
|-----------------------|-----------------------------------------------|
| SQS                   | Managed, scales to infinity, DLQ, FIFO option |
| RabbitMQ              | Flexible routing, exchanges, AMQP protocol    |
| Redis (lists/streams) | Low latency, simple, in-memory                |
| ActiveMQ              | JMS standard, enterprise                      |
| Celery (+ broker)     | Python task queue abstraction                 |

## When to use / when not to use

✅ Async task processing, work distribution, traffic buffering, decoupling services
❌ Need real-time response, need message replay, need fan-out to many consumers (use pub/sub or streaming)
