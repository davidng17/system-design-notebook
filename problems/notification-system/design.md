# 002: Designing a Notification System (The Bell 🔔)

## 1. Context & Problem Statement

* **The Scenario:** A social media platform generates millions of events per minute (likes, comments, follows,
  mentions). Users expect a consolidated, ranked notification feed behind the bell icon — not 100 separate "X liked your
  post" entries.
* **The Problem:** Naive fan-out produces an unusable, spammy feed. A production system must deduplicate, group, rank,
  and route notifications across multiple channels (in-app, push, email) — all within seconds of the triggering event.
* **Constraints:** 100K+ events/sec write throughput (viral post scenario), < 100ms read latency for feed, < 2s
  end-to-end delivery for in-app, 90-day retention.

## 2. Definition of Done (DoD)

- [ ] Events are deduplicated — same action retried 3x produces exactly 1 notification.
- [ ] Grouping: 50 likes on a post within 5 minutes → single "Alice and 49 others liked your photo" entry.
- [ ] Ranking: feed ordered by relevance score, not just chronological.
- [ ] Unread count accurate within 2s of new event arrival.
- [ ] Multi-channel routing with per-channel rate limits (push: 5/hour, email: 1 digest/day).
- [ ] Feed read latency P99 < 100ms.

## 3. Proposed Architecture & Solutions

```mermaid
flowchart TD
    Sources([Event Sources\nlike / comment / follow / mention]) -->|Publish| Queue

    subgraph Notification System
        Queue[Kafka\nEvent Queue]
        Queue --> Pipeline[Processing Pipeline\nDedup → Group → Rank → Route]
        Pipeline <--> Redis[(Redis\nDedup keys + unread count)]
        Pipeline --> DB[(PostgreSQL\nNotification Store)]
    end

    subgraph Delivery Channels
        InApp[In-App Feed API\nREST / WebSocket]
        Push[Push Service\nAPNs / FCM]
        Email[Email Service\nSES / SMTP]
    end

    Pipeline --> InApp
    Pipeline --> Push
    Pipeline --> Email

    User([User 🔔]) -->|Read feed / mark read| InApp
```

### Option A: Fan-out on Write (Pre-compute Feed)

* **How it works:** When an event occurs, immediately compute and store the notification for each recipient. Feed reads
  are simple indexed lookups.
* **Pros:** Ultra-fast reads (pre-materialized), simple client API.
* **Cons:** Write amplification for popular content (celebrity posts), storage cost.

### Option B: Fan-out on Read (Compute at Query Time)

* **How it works:** Store raw events. When user opens bell, query and assemble their feed on the fly.
* **Pros:** No write amplification, always fresh.
* **Cons:** Slow reads (aggregation at query time), complex read path, hard to show unread count without
  pre-computation.

### Option C: Hybrid (Chosen)

* **How it works:** Fan-out on write for normal users (< 10K followers). Fan-out on read for celebrities (> 10K
  followers) with pre-computed "hot" notifications merged at read time.
* **Pros:** Balances write cost and read latency.
* **Cons:** Two code paths, more operational complexity.

### Key Sub-systems

**Deduplication:**

```
Idempotency key = hash(event_type + actor + target + object + time_bucket)
Store: Redis SETNX with 5-min TTL
```

**Grouping:**

```json
{
  "type": "like",
  "object": "post:456",
  "actors": ["alice", "bob", "..."],
  "actor_count": 43,
  "preview_text": "Alice and 42 others liked your photo"
}
```

Window: 5-min tumbling, re-open on new activity within 1 hour.

**Ranking (heuristic → ML):**

```
score = 0.30 * base_weight(event_type)        // DM > comment > like
      + 0.25 * recency_decay(time_since)      // exponential decay
      + 0.25 * relationship_score(actor, user) // interaction frequency
      + 0.10 * engagement_boost(object)        // viral content
      + 0.10 * user_ctr(similar_notifications) // personalization
```

**Delivery Routing:**

| Channel     | When                               | Rate Limit        |
|-------------|------------------------------------|-------------------|
| In-app feed | Always                             | None (pull-based) |
| Push        | High-priority + opted in           | 5/hour            |
| Email       | Digest or high-value (DM, mention) | 1 digest/day      |

## 4. Architectural Decision & Trade-offs

We chose **Option C (Hybrid fan-out) with heuristic ranking** because:

| Decision                       | Alternative             | Why                                                  |
|--------------------------------|-------------------------|------------------------------------------------------|
| Hybrid fan-out                 | Pure write or pure read | Balances celebrity problem with read latency         |
| Time-window grouping           | Streaming aggregation   | Simpler, predictable, good enough for notifications  |
| Heuristic ranking first        | ML from day 1           | Ship fast, collect engagement data, then train model |
| Redis for dedup + unread count | DB-only                 | Sub-ms latency for hot-path operations               |
| Kafka for ingestion            | Direct RPC              | Decouples producers, handles burst, enables replay   |

**Data Model:**

```sql
notifications (
  id            UUID,
  recipient_id  BIGINT,
  type          VARCHAR,       -- like, comment, follow, mention
  object_type   VARCHAR,       -- post, comment, story
  object_id     BIGINT,
  actors        JSONB,
  actor_count   INT,
  preview_text  TEXT,
  score         FLOAT,
  is_read       BOOLEAN,
  created_at    TIMESTAMP,
  updated_at    TIMESTAMP,
  INDEX idx_feed (recipient_id, is_read, score DESC)
)
```

**Complexity:**

- Write: O(1) dedup + O(1) group upsert + O(1) score
- Read: O(k) where k = page size, indexed
- Unread count: O(1) from Redis cache

**Scalability:**

- Viral post: Kafka partitioned by recipient_id absorbs burst
- Celebrity: hybrid fan-out avoids 10M write amplification
- Storage: partition by recipient_id, TTL to cold storage after 90 days

## 5. AWS Deployment Architecture

```mermaid
flowchart TD
    Sources([Event Sources]) -->|Publish| EB[EventBridge / SQS]

    subgraph Notification Pipeline
        EB --> Lambda[Lambda\nDedup → Group → Rank → Route]
        Lambda --> DDB[(DynamoDB\nNotification Store)]
    end

    subgraph Server - ECS Fargate
        API[Server API\nCRUD notifications in DynamoDB]
    end

    User([User 🔔]) -->|First login / pull feed| API
    User -->|Alternative| APIGW[API Gateway + Lambda]
    APIGW --> DDB

    API --> DDB
```

**Component Mapping:**

| Component           | AWS Service          | Responsibility                                                              |
|---------------------|----------------------|-----------------------------------------------------------------------------|
| Event ingestion     | EventBridge / SQS    | Buffer events, trigger processing                                           |
| Processing pipeline | Lambda               | Dedup, grouping, ranking, write to DynamoDB                                 |
| Notification store  | DynamoDB             | Store notifications (partition key: `recipient_id`, sort key: `created_at`) |
| Server API          | ECS Fargate          | CRUD notifications directly in DynamoDB, serve feed to clients              |
| Read path (alt)     | API Gateway + Lambda | Lightweight read endpoint for feed retrieval                                |

**DynamoDB Table Design:**

```
Table: notifications
  PK: recipient_id (String)
  SK: created_at#notification_id (String)

GSI: unread-index
  PK: recipient_id
  SK: is_read#score

Attributes: type, object_id, actors, actor_count, preview_text, score, is_read, ttl
TTL: 90 days (auto-expire)
```

**Read Path — Two Options:**

1. **ECS Fargate API** (primary) — Server already handles auth, session, user context. On first login, fetches
   notifications from DynamoDB with query on `recipient_id`, sorted by `created_at` DESC. Supports pagination via
   `LastEvaluatedKey`.

2. **API Gateway + Lambda** (lightweight/alternative) — Stateless read-only endpoint. Useful for mobile clients or when
   server is under load. Lower cold-start cost since it's a simple DynamoDB query.

**Why this split works:**

- Lambda handles bursty write workload (viral posts) without provisioning capacity
- ECS Fargate server owns the CRUD lifecycle — mark-as-read, delete, preferences
- DynamoDB scales reads/writes independently, TTL handles retention
- No need for Redis unread count — use DynamoDB query with `is_read = false` filter (or maintain a counter item updated
  atomically by Lambda)

## 6. Proof of Concept (PoC)

* [Go Implementation](./go) — In-memory notification service with dedup, grouping, and ranking pipeline.
* [Java Implementation](./java) — Same pipeline with Spring-style event-driven architecture.

## 7. Benchmarks & Verification

<!-- Paste results after implementation -->

```
# Expected verification:
# - Send 100 duplicate events → assert 1 notification created
# - Send 50 likes on same post within 5min → assert 1 grouped notification
# - Load feed for user with 1000 notifications → assert < 100ms
# - Verify ranking: DM from close friend ranks above like from stranger
```
