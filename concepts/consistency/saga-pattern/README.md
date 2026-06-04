# Saga Pattern

## What is it?

A pattern for managing distributed transactions as a sequence of local transactions, where each step has a compensating
action to undo its effects if a later step fails.

## Why do we need it?

- 2PC doesn't scale in microservices (blocking, availability issues)
- Need cross-service consistency without distributed locks
- Accept eventual consistency for better availability

## How does it work?

```
T1 → T2 → T3 → T4 (success: all committed locally)

T1 → T2 → T3 (fails) → C2 → C1 (compensate in reverse)
```

Each step: `Ti` = forward transaction, `Ci` = compensating transaction

### Coordination styles

| Style         | How                                                | Pros                            | Cons                               |
|---------------|----------------------------------------------------|---------------------------------|------------------------------------|
| Choreography  | Each service publishes events, next service reacts | Decoupled, simple for few steps | Hard to track, cyclic dependencies |
| Orchestration | Central orchestrator directs each step             | Clear flow, easy to monitor     | Single point of coordination       |

### Choreography

```
Order Service → "OrderCreated" → Payment Service → "PaymentCompleted" → Inventory Service
```

### Orchestration

```
Saga Orchestrator → Create Order → Charge Payment → Reserve Inventory → Confirm
                 ← Compensate ← Refund ← Release ← (on failure)
```

## Key decisions

| Decision                      | Options                                           | Trade-off                   |
|-------------------------------|---------------------------------------------------|-----------------------------|
| Choreography vs orchestration | Choreography = decoupled, Orchestration = visible | Simplicity vs observability |
| Compensation design           | Semantic undo vs flag-based                       | Correctness vs complexity   |
| Isolation                     | No isolation vs semantic locks                    | Performance vs anomalies    |
| Idempotency                   | Required for all steps                            | Complexity vs correctness   |

## Saga anomalies (no isolation)

| Anomaly              | Problem                    | Mitigation                |
|----------------------|----------------------------|---------------------------|
| Lost updates         | Concurrent saga overwrites | Semantic locks            |
| Dirty reads          | Read uncommitted saga data | Re-read before compensate |
| Non-repeatable reads | Data changes mid-saga      | Version checks            |

## How is it different from...

| vs              | Saga                                      | Other                         |
|-----------------|-------------------------------------------|-------------------------------|
| 2PC             | Eventual consistency, non-blocking        | Strong consistency, blocking  |
| Event sourcing  | Transaction coordination pattern          | Data storage pattern          |
| Workflow engine | Specifically for distributed transactions | General process orchestration |

## Popular choices

| Tool                          | Type                              |
|-------------------------------|-----------------------------------|
| Temporal                      | Orchestration (durable execution) |
| AWS Step Functions            | Orchestration (managed)           |
| Axon Framework                | Both (Java, event-sourced)        |
| MassTransit                   | Orchestration (.NET)              |
| Choreography via Kafka/events | Choreography (any language)       |

## When to use / when not to use

✅ Cross-service business transactions, microservices, when availability > strong consistency
❌ Single-database transactions (use ACID), when strong consistency is required (use 2PC), simple two-service
interactions (may be overkill)
