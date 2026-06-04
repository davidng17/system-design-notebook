# System Design Notebook

Hands-on system design solutions with problem breakdowns, design decisions, and working implementations in Go and Java.

## Problems

| # | Problem                                              | Key Concepts                      | Status |
|---|------------------------------------------------------|-----------------------------------|--------|
| 1 | [Rate Limiter](problems/rate-limiter/)               | Token bucket, sliding window      | 🚧     |
| 2 | URL Shortener                                        | Hashing, base62, DB design        | ⬚      |
| 3 | Message Queue                                        | Pub/sub, ordering, persistence    | ⬚      |
| 4 | Distributed Cache                                    | Consistent hashing, eviction      | ⬚      |
| 5 | Search Autocomplete                                  | Trie, ranking, prefix matching    | ⬚      |
| 6 | [Notification System](problems/notification-system/) | Fan-out, ranking, grouping, dedup | 🚧     |

## Concepts

Foundational building blocks referenced across problems → [concepts/](concepts/)

| Category      | Topics                                                                  |
|---------------|-------------------------------------------------------------------------|
| Edge          | CDN, WAF, DDoS Protection, DNS                                          |
| Routing       | Load Balancer, Reverse Proxy, API Gateway                               |
| Networking    | Service Mesh, Service Discovery, gRPC vs REST                           |
| Data          | Caching, Replication, Partitioning, CAP Theorem                         |
| Storage       | SQL vs NoSQL, Object Storage, Time-Series DB, Search Engines            |
| Messaging     | Message Queues, Event Streaming, Pub/Sub                                |
| Reliability   | Circuit Breaker, Retry & Backoff, Bulkhead, Health Checks, Failover     |
| Consistency   | Distributed Transactions, Saga Pattern, Eventual Consistency, Consensus |
| Security      | AuthN/AuthZ, OAuth/OIDC, mTLS, Rate Limiting                            |
| Observability | Logging, Metrics, Distributed Tracing                                   |
| Scaling       | Horizontal vs Vertical, Auto-Scaling, Connection Pooling                |

## Structure

Each problem follows a consistent format:

```
problems/<name>/
├── README.md      # Problem statement, constraints, DoD
├── design.md      # Solution approach, trade-offs, diagrams
├── go/            # Go implementation
└── java/          # Java implementation
```

## How to Use

1. Read the problem README for context and constraints
2. Review design.md for architecture decisions
3. Run implementations with tests and benchmarks

```bash
# Go
cd problems/rate-limiter/go && go test -v -bench=.

# Java
cd problems/rate-limiter/java && mvn test
```
