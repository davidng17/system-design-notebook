# Bulkhead

## What is it?

A pattern that isolates resources (threads, connections, memory) into separate pools so that a failure in one component
doesn't exhaust resources needed by others.

Named after ship bulkheads — compartments that prevent a hull breach from sinking the entire ship.

## Why do we need it?

- Prevent one slow dependency from consuming all threads
- Isolate failures to affected components only
- Maintain partial functionality during degradation

## How does it work?

```
Without bulkhead:
  All requests → Shared thread pool (100 threads)
  Slow Service X uses 95 threads → Service Y starved

With bulkhead:
  Service X requests → Pool A (30 threads) ← can only exhaust its own pool
  Service Y requests → Pool B (30 threads) ← unaffected
  Service Z requests → Pool C (30 threads) ← unaffected
```

### Implementation types

| Type        | Mechanism                                    | Pros                            | Cons                  |
|-------------|----------------------------------------------|---------------------------------|-----------------------|
| Thread pool | Separate thread pool per dependency          | Full isolation, timeout support | Thread overhead       |
| Semaphore   | Limit concurrent calls (no separate threads) | Lightweight                     | No timeout on waiting |
| Process     | Separate process per component               | Strongest isolation             | Resource heavy        |

## Key decisions

| Decision         | Options                     | Trade-off                     |
|------------------|-----------------------------|-------------------------------|
| Pool size        | Fixed vs dynamic            | Predictability vs utilization |
| Rejection policy | Fail fast vs queue          | Latency vs throughput         |
| Granularity      | Per-service vs per-endpoint | Isolation vs resource waste   |
| Monitoring       | Queue depth, rejection rate | Observability vs overhead     |

## How is it different from...

| vs              | Bulkhead                     | Other                           |
|-----------------|------------------------------|---------------------------------|
| Circuit breaker | Limits concurrent access     | Stops all access after failures |
| Rate limiting   | Isolates resource pools      | Limits request rate             |
| Timeout         | Prevents resource exhaustion | Limits wait time per request    |

## Popular choices

| Library/Tool                              | Language          |
|-------------------------------------------|-------------------|
| Resilience4j (Bulkhead)                   | Java              |
| Hystrix (thread pool isolation)           | Java (deprecated) |
| Polly (Bulkhead)                          | .NET              |
| Envoy (circuit breaking: max_connections) | Any (mesh)        |
| K8s resource limits                       | Any (container)   |

## When to use / when not to use

✅ Multiple downstream dependencies, shared thread/connection pools, critical paths that must stay available
❌ Single dependency, already using separate services/processes, low-traffic systems
