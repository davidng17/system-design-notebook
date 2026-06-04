# Circuit Breaker

## What is it?

A stability pattern that prevents cascading failures by stopping calls to a failing downstream service, allowing it time
to recover.

## Why do we need it?

- Prevent cascade failures across services
- Fail fast instead of waiting for timeouts
- Give failing services time to recover
- Protect resources (threads, connections)

## How does it work?

```
         ┌─────────┐    failures > threshold    ┌──────┐
         │ CLOSED  │ ──────────────────────────→ │ OPEN │
         │(normal) │                             │(fail)│
         └─────────┘                             └──────┘
              ↑                                      │
              │ success                    timeout    │
              │                                      ↓
         ┌─────────────┐                      ┌───────────┐
         │   CLOSED    │ ←── success ──────── │ HALF-OPEN │
         └─────────────┘                      │ (probe)   │
                         ←── failure ────────→ └───────────┘
                                (back to OPEN)
```

### States

| State     | Behavior                                          |
|-----------|---------------------------------------------------|
| Closed    | Requests pass through, failures counted           |
| Open      | Requests fail immediately (no call to downstream) |
| Half-Open | Limited requests allowed to test recovery         |

## Key decisions

| Decision                | Options                                 | Trade-off                                    |
|-------------------------|-----------------------------------------|----------------------------------------------|
| Failure threshold       | Count vs percentage                     | Sensitivity vs false triggers                |
| Timeout (open duration) | Short vs long                           | Recovery speed vs load on recovering service |
| Half-open probes        | 1 request vs N requests                 | Safety vs recovery speed                     |
| Scope                   | Per-host vs per-service vs per-endpoint | Granularity vs complexity                    |
| Fallback                | Default value, cache, error             | UX vs correctness                            |

## How is it different from...

| vs            | Circuit Breaker                   | Other                                   |
|---------------|-----------------------------------|-----------------------------------------|
| Retry         | Stops calling entirely            | Keeps trying                            |
| Timeout       | Prevents calls proactively        | Waits then fails                        |
| Bulkhead      | Protects caller from downstream   | Isolates resources within caller        |
| Rate limiting | Protects downstream from overload | Protects caller from failing downstream |

## Popular choices

| Library/Tool      | Language   | Notes                                 |
|-------------------|------------|---------------------------------------|
| Resilience4j      | Java       | Modern, lightweight, functional       |
| Hystrix (Netflix) | Java       | Deprecated but influential            |
| Polly             | .NET       | Comprehensive resilience library      |
| gobreaker         | Go         | Simple, effective                     |
| Istio/Envoy       | Any (mesh) | Infrastructure-level, no code changes |

## When to use / when not to use

✅ Calls to external services, database connections, any remote dependency that can fail
❌ In-process calls, idempotent fire-and-forget operations, when failure is expected (use retry instead)
