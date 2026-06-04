# System Design Concepts

Foundational building blocks referenced across problems. Each topic answers: what, why, how, comparisons, popular
choices, and when to use.

## Learning Order

Start with what a request touches first, then go deeper into system internals.

### Phase 1: The Request Path

| # | Topic                                   | Category |
|---|-----------------------------------------|----------|
| 1 | [DNS](edge/dns/)                        | Edge     |
| 2 | [CDN](edge/cdn/)                        | Edge     |
| 3 | [Load Balancer](routing/load-balancer/) | Routing  |
| 4 | [Reverse Proxy](routing/reverse-proxy/) | Routing  |
| 5 | [API Gateway](routing/api-gateway/)     | Routing  |

### Phase 2: Data Layer

| #  | Topic                                 | Category |
|----|---------------------------------------|----------|
| 6  | [SQL vs NoSQL](storage/sql-vs-nosql/) | Storage  |
| 7  | [Caching](data/caching/)              | Data     |
| 8  | [Replication](data/replication/)      | Data     |
| 9  | [Partitioning](data/partitioning/)    | Data     |
| 10 | [CAP Theorem](data/cap-theorem/)      | Data     |

### Phase 3: Service Communication

| #  | Topic                                         | Category   |
|----|-----------------------------------------------|------------|
| 11 | [gRPC vs REST](networking/grpc-vs-rest/)      | Networking |
| 12 | [Message Queues](messaging/message-queues/)   | Messaging  |
| 13 | [Pub/Sub](messaging/pub-sub/)                 | Messaging  |
| 14 | [Event Streaming](messaging/event-streaming/) | Messaging  |

### Phase 4: Reliability

| #  | Topic                                           | Category    |
|----|-------------------------------------------------|-------------|
| 15 | [Health Checks](reliability/health-checks/)     | Reliability |
| 16 | [Retry & Backoff](reliability/retry-backoff/)   | Reliability |
| 17 | [Circuit Breaker](reliability/circuit-breaker/) | Reliability |
| 18 | [Bulkhead](reliability/bulkhead/)               | Reliability |
| 19 | [Failover](reliability/failover/)               | Reliability |

### Phase 5: Consistency (the hard problems)

| #  | Topic                                                             | Category    |
|----|-------------------------------------------------------------------|-------------|
| 20 | [Eventual Consistency](consistency/eventual-consistency/)         | Consistency |
| 21 | [Distributed Transactions](consistency/distributed-transactions/) | Consistency |
| 22 | [Saga Pattern](consistency/saga-pattern/)                         | Consistency |
| 23 | [Consensus](consistency/consensus/)                               | Consistency |

### Phase 6: Operations & Scale

| #  | Topic                                                     | Category      |
|----|-----------------------------------------------------------|---------------|
| 24 | [Horizontal vs Vertical](scaling/horizontal-vs-vertical/) | Scaling       |
| 25 | [Auto-Scaling](scaling/auto-scaling/)                     | Scaling       |
| 26 | [Connection Pooling](scaling/connection-pooling/)         | Scaling       |
| 27 | [Logging](observability/logging/)                         | Observability |
| 28 | [Metrics](observability/metrics/)                         | Observability |
| 29 | [Distributed Tracing](observability/distributed-tracing/) | Observability |
| 30 | [Service Discovery](networking/service-discovery/)        | Networking    |
| 31 | [Service Mesh](networking/service-mesh/)                  | Networking    |

### Phase 7: Security & Edge Protection

| #  | Topic                                    | Category |
|----|------------------------------------------|----------|
| 32 | [AuthN & AuthZ](security/authn-authz/)   | Security |
| 33 | [OAuth & OIDC](security/oauth-oidc/)     | Security |
| 34 | [mTLS](security/mtls/)                   | Security |
| 35 | [Rate Limiting](security/rate-limiting/) | Security |
| 36 | [WAF](edge/waf/)                         | Edge     |
| 37 | [DDoS Protection](edge/ddos-protection/) | Edge     |

---

## By Category

### Edge

| Topic                                    | Key Questions                                    |
|------------------------------------------|--------------------------------------------------|
| [CDN](edge/cdn/)                         | Edge vs origin caching? Push vs pull?            |
| [WAF](edge/waf/)                         | What rules? Where to place?                      |
| [DDoS Protection](edge/ddos-protection/) | L3/L4 vs L7? Mitigation strategies?              |
| [DNS](edge/dns/)                         | Resolution flow? Record types? Routing policies? |

### Routing

| Topic                                   | Key Questions                        |
|-----------------------------------------|--------------------------------------|
| [Load Balancer](routing/load-balancer/) | L4 vs L7? Algorithms? Health checks? |
| [Reverse Proxy](routing/reverse-proxy/) | vs LB? vs API gateway?               |
| [API Gateway](routing/api-gateway/)     | What belongs here? vs service mesh?  |

### Networking

| Topic                                              | Key Questions                               |
|----------------------------------------------------|---------------------------------------------|
| [Service Mesh](networking/service-mesh/)           | When worth the complexity? Sidecar pattern? |
| [Service Discovery](networking/service-discovery/) | Client-side vs server-side? Registry?       |
| [gRPC vs REST](networking/grpc-vs-rest/)           | When to pick which? Streaming?              |

### Data

| Topic                              | Key Questions                                         |
|------------------------------------|-------------------------------------------------------|
| [Caching](data/caching/)           | Cache-aside vs write-through? Eviction? Invalidation? |
| [Replication](data/replication/)   | Leader-follower vs multi-leader? Sync vs async?       |
| [Partitioning](data/partitioning/) | Hash vs range? Rebalancing? Hot spots?                |
| [CAP Theorem](data/cap-theorem/)   | CP vs AP? Real-world trade-offs?                      |

### Storage

| Topic                                     | Key Questions                               |
|-------------------------------------------|---------------------------------------------|
| [SQL vs NoSQL](storage/sql-vs-nosql/)     | When to pick which? Data modeling?          |
| [Object Storage](storage/object-storage/) | S3-like? When vs block/file storage?        |
| [Time-Series DB](storage/time-series-db/) | Write patterns? Retention? Downsampling?    |
| [Search Engines](storage/search-engines/) | Inverted index? Relevance? vs DB full-text? |

### Messaging

| Topic                                         | Key Questions                       |
|-----------------------------------------------|-------------------------------------|
| [Message Queues](messaging/message-queues/)   | At-least-once vs exactly-once? DLQ? |
| [Event Streaming](messaging/event-streaming/) | Kafka? Partitions? Consumer groups? |
| [Pub/Sub](messaging/pub-sub/)                 | vs queues? Fan-out? Ordering?       |

### Reliability

| Topic                                           | Key Questions                                  |
|-------------------------------------------------|------------------------------------------------|
| [Circuit Breaker](reliability/circuit-breaker/) | States? Thresholds? Half-open?                 |
| [Retry & Backoff](reliability/retry-backoff/)   | Exponential? Jitter? Idempotency?              |
| [Bulkhead](reliability/bulkhead/)               | Thread pool isolation? Semaphore?              |
| [Health Checks](reliability/health-checks/)     | Liveness vs readiness? Deep vs shallow?        |
| [Failover](reliability/failover/)               | Active-passive vs active-active? DNS failover? |

### Consistency

| Topic                                                             | Key Questions                                 |
|-------------------------------------------------------------------|-----------------------------------------------|
| [Distributed Transactions](consistency/distributed-transactions/) | 2PC? 3PC? Limitations?                        |
| [Saga Pattern](consistency/saga-pattern/)                         | Choreography vs orchestration? Compensation?  |
| [Eventual Consistency](consistency/eventual-consistency/)         | Conflict resolution? CRDTs? Read-your-writes? |
| [Consensus](consistency/consensus/)                               | Raft vs Paxos? Leader election?               |

### Security

| Topic                                    | Key Questions                                  |
|------------------------------------------|------------------------------------------------|
| [AuthN & AuthZ](security/authn-authz/)   | Authentication vs authorization? RBAC vs ABAC? |
| [OAuth & OIDC](security/oauth-oidc/)     | Flows? Tokens? When to use which?              |
| [mTLS](security/mtls/)                   | Certificate management? Rotation?              |
| [Rate Limiting](security/rate-limiting/) | Algorithms? Distributed? Per-user vs global?   |

### Observability

| Topic                                                     | Key Questions                         |
|-----------------------------------------------------------|---------------------------------------|
| [Logging](observability/logging/)                         | Structured? Aggregation? Levels?      |
| [Metrics](observability/metrics/)                         | RED/USE methods? Cardinality?         |
| [Distributed Tracing](observability/distributed-tracing/) | Spans? Context propagation? Sampling? |

### Scaling

| Topic                                                     | Key Questions                         |
|-----------------------------------------------------------|---------------------------------------|
| [Horizontal vs Vertical](scaling/horizontal-vs-vertical/) | When to scale which way? Stateless?   |
| [Auto-Scaling](scaling/auto-scaling/)                     | Metrics-based? Predictive? Cool-down? |
| [Connection Pooling](scaling/connection-pooling/)         | Pool sizing? Exhaustion? Per-service? |
