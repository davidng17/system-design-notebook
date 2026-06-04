# Connection Pooling

## What is it?

Maintaining a pool of reusable connections (to databases, HTTP services, etc.) instead of creating a new connection for
each request.

## Why do we need it?

- Connection creation is expensive (TCP handshake, TLS, auth)
- Databases have limited connection capacity
- Reduce latency (reuse warm connections)
- Prevent connection exhaustion under load

## How does it work?

```
Request → Get connection from pool → Use → Return to pool
              ↓ pool empty
         Wait (bounded) or create new (up to max)
              ↓ wait timeout
         Reject request
```

### Pool lifecycle

```
Initialize (min connections) → Borrow → Use → Return → Validate → Idle timeout → Close
```

## Key decisions

| Decision      | Options                      | Trade-off                    |
|---------------|------------------------------|------------------------------|
| Pool size     | Small (10) vs large (100)    | Resource usage vs throughput |
| Min idle      | 0 vs N pre-warmed            | Cold start vs resource waste |
| Max wait time | Short (1s) vs long (30s)     | Fail-fast vs throughput      |
| Validation    | On borrow vs background      | Correctness vs latency       |
| Eviction      | Idle timeout vs max lifetime | Freshness vs churn           |

## Pool sizing

**Rule of thumb** (for databases):

```
Pool size = (core_count * 2) + effective_spindle_count
```

For most OLTP: **10-20 connections per service instance** is often enough.

**Total connections** = pool_size × number_of_instances

- 20 pool × 10 instances = 200 DB connections
- PostgreSQL default max: 100 (increase or use PgBouncer)

## Common problems

| Problem               | Cause                           | Fix                                                 |
|-----------------------|---------------------------------|-----------------------------------------------------|
| Pool exhaustion       | Connections not returned (leak) | Timeout + monitoring, ensure close in finally/defer |
| Too many connections  | Many instances × large pools    | Connection proxy (PgBouncer), reduce pool size      |
| Stale connections     | Network timeout, DB restart     | Validation on borrow, max lifetime                  |
| Slow pool acquisition | Pool too small for load         | Increase size, optimize query time                  |

## How is it different from...

| vs                           | Connection Pooling     | Other                                   |
|------------------------------|------------------------|-----------------------------------------|
| Connection proxy (PgBouncer) | Application-level pool | External multiplexer between app and DB |
| Keep-alive (HTTP)            | Reuse within pool      | TCP-level connection reuse              |
| Thread pool                  | Manages connections    | Manages threads                         |

## Popular choices

| Tool              | Type                        |
|-------------------|-----------------------------|
| HikariCP          | Java DB pool (fastest)      |
| PgBouncer         | PostgreSQL connection proxy |
| ProxySQL          | MySQL connection proxy      |
| database/sql (Go) | Built-in pool               |
| urllib3 / httpx   | Python HTTP connection pool |
| Apache HttpClient | Java HTTP connection pool   |

## When to use / when not to use

✅ Any service connecting to databases, HTTP clients calling other services, any expensive-to-create resource
❌ Serverless functions (short-lived, use external proxy instead), single-use connections, very low traffic
