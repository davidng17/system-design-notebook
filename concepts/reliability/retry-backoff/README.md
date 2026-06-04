# Retry & Backoff

## What is it?

A resilience pattern where failed operations are retried with increasing delays between attempts, preventing thundering
herd problems on recovering services.

## Why do we need it?

- Transient failures are common (network blips, brief overloads)
- Many failures self-resolve within seconds
- Without backoff, retries can overwhelm a recovering service

## How does it work?

### Backoff strategies

| Strategy             | Delay pattern             | Use case                         |
|----------------------|---------------------------|----------------------------------|
| Fixed                | 1s, 1s, 1s                | Simple, predictable              |
| Linear               | 1s, 2s, 3s                | Gradual increase                 |
| Exponential          | 1s, 2s, 4s, 8s            | Standard for distributed systems |
| Exponential + jitter | 1s±rand, 2s±rand, 4s±rand | Prevents thundering herd         |

### Jitter

```
Without jitter: All clients retry at exactly 1s, 2s, 4s → spike
With jitter:    Clients retry at random times within window → spread load
```

- **Full jitter**: `delay = random(0, base * 2^attempt)`
- **Equal jitter**: `delay = base * 2^attempt / 2 + random(0, base * 2^attempt / 2)`
- **Decorrelated jitter**: `delay = random(base, previous_delay * 3)`

## Key decisions

| Decision         | Options                          | Trade-off                          |
|------------------|----------------------------------|------------------------------------|
| Max retries      | 3-5 typical                      | Reliability vs latency budget      |
| Max delay cap    | 30s, 60s                         | Prevent absurd waits               |
| Retryable errors | 5xx, timeout, connection refused | Avoid retrying non-transient (4xx) |
| Idempotency      | Required for safe retries        | Complexity vs correctness          |
| Budget           | Per-request vs per-second        | Fairness vs simplicity             |

## Idempotency requirement

Retries are only safe if the operation is idempotent (same result regardless of how many times called).

| Safe to retry       | Not safe without idempotency key     |
|---------------------|--------------------------------------|
| GET, DELETE (by ID) | POST (create), non-idempotent writes |
| PUT (full replace)  | Increment operations                 |

## How is it different from...

| vs              | Retry                  | Other                   |
|-----------------|------------------------|-------------------------|
| Circuit breaker | Keeps trying (bounded) | Stops trying entirely   |
| Timeout         | Retries after failure  | Gives up after duration |
| Failover        | Same target, try again | Different target        |

## Popular choices

| Library/Tool       | Language |
|--------------------|----------|
| Resilience4j       | Java     |
| Polly              | .NET     |
| Tenacity           | Python   |
| backoff            | Python   |
| retry-go           | Go       |
| AWS SDK (built-in) | All      |

## When to use / when not to use

✅ Network calls, transient errors (503, timeout), idempotent operations
❌ Non-transient errors (400, 401, 404), non-idempotent operations without idempotency keys, user-facing
latency-sensitive paths (fail fast instead)
