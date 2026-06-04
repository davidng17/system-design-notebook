# Horizontal vs Vertical Scaling

## What is it?

- **Vertical scaling (scale up)**: Add more resources (CPU, RAM, disk) to a single machine
- **Horizontal scaling (scale out)**: Add more machines to distribute the load

## Comparison

| Aspect     | Vertical                        | Horizontal                         |
|------------|---------------------------------|------------------------------------|
| How        | Bigger machine                  | More machines                      |
| Limit      | Hardware ceiling                | Virtually unlimited                |
| Downtime   | Often requires restart          | Zero-downtime (add instances)      |
| Complexity | Simple (no code changes)        | Complex (distributed systems)      |
| Cost curve | Exponential (high-end hardware) | Linear (commodity hardware)        |
| Failure    | Single point of failure         | Redundancy built-in                |
| State      | Works with stateful apps        | Requires stateless or shared state |

## When to scale which way

### Scale vertically when:

- Application is stateful and hard to distribute
- Database (before sharding)
- Simple/early-stage — buy time before adding complexity
- Single-threaded workloads (bigger CPU)

### Scale horizontally when:

- Stateless services (web servers, API servers)
- Need high availability (redundancy)
- Hit vertical limits (can't buy bigger machine)
- Traffic is variable (scale in/out dynamically)
- Cost-sensitive at scale

## Key decisions

| Decision              | Options                                                | Trade-off                      |
|-----------------------|--------------------------------------------------------|--------------------------------|
| Stateless vs stateful | Stateless = easy horizontal, Stateful = vertical first | Complexity vs scalability      |
| Session handling      | Sticky sessions vs external store (Redis)              | Simplicity vs true horizontal  |
| Data layer            | Replicas vs sharding vs bigger instance                | Complexity vs ceiling          |
| When to switch        | Vertical until painful, then horizontal                | Delay complexity vs plan ahead |

## Making services horizontally scalable

1. **Stateless**: No local state (sessions, cache) — use external stores
2. **Shared-nothing**: Each instance is independent
3. **Idempotent**: Safe to retry/duplicate requests
4. **External coordination**: Locks, queues, config in shared infrastructure

## How is it different from...

| vs             | Scaling              | Other                               |
|----------------|----------------------|-------------------------------------|
| Load balancing | Adding capacity      | Distributing existing capacity      |
| Caching        | More compute/storage | Reducing load on existing resources |
| Optimization   | More resources       | Better use of existing resources    |

## Real-world patterns

| Component         | Typical scaling                           |
|-------------------|-------------------------------------------|
| Web/API servers   | Horizontal (stateless)                    |
| Databases         | Vertical first → read replicas → sharding |
| Cache (Redis)     | Vertical (single-threaded) → cluster      |
| Message consumers | Horizontal (partition-based)              |
| Batch jobs        | Horizontal (split work)                   |

## When to use / when not to use

✅ Vertical: databases, early-stage, stateful workloads, quick wins
✅ Horizontal: web tier, microservices, high availability, variable traffic
❌ Don't scale horizontally if the bottleneck is a single shared resource (DB, lock)
