# Solution 3: Debezium CDC (Change Data Capture)

## Overview

Use PostgreSQL's Write-Ahead Log (WAL) with Debezium to stream all notification table changes into Kafka — the closest
equivalent to DynamoDB Streams.

## Architecture

```
Kafka → Processing Worker → INSERT/UPDATE into PostgreSQL
                                      ↓ (WAL)
                            Debezium (Kafka Connect) → Kafka topic: db.notifications
                                                              ↓
                                                    Delivery Consumer → WebSocket / Push / Email
```

## Implementation

### PostgreSQL Configuration

```ini
# postgresql.conf
wal_level = logical
max_replication_slots = 4
max_wal_senders = 4
```

### Debezium Connector Config

```json
{
  "name": "notifications-connector",
  "config": {
    "connector.class": "io.debezium.connector.postgresql.PostgresConnector",
    "database.hostname": "postgres",
    "database.port": "5432",
    "database.user": "debezium",
    "database.password": "secret",
    "database.dbname": "notifications_db",
    "table.include.list": "public.notifications",
    "topic.prefix": "db",
    "plugin.name": "pgoutput",
    "slot.name": "notifications_slot",
    "publication.name": "notifications_pub"
  }
}
```

### Kafka Consumer (Delivery Worker)

```go
consumer.Subscribe("db.public.notifications", nil)

for {
    msg, _ := consumer.ReadMessage(-1)
    var event DebeziumEvent
    json.Unmarshal(msg.Value, &event)

    if event.Op == "c" || event.Op == "u" { // create or update
        n := event.After
        deliver(n.RecipientID, n)
    }
}
```

### Debezium Event Shape

```json
{
  "op": "c",
  "before": null,
  "after": {
    "id": "uuid-123",
    "recipient_id": 42,
    "type": "like",
    "actors": ["alice", "bob"],
    "actor_count": 2,
    "preview_text": "Alice and 1 other liked your photo",
    "score": 0.85,
    "is_read": false
  },
  "source": {
    "ts_ms": 1717500000000,
    "table": "notifications",
    "lsn": 123456
  }
}
```

## Trade-offs

| Pros                                                          | Cons                                                 |
|---------------------------------------------------------------|------------------------------------------------------|
| True CDC — captures all changes without app code modification | Operational complexity (Debezium + Kafka Connect)    |
| Captures UPDATEs (group count changes, re-ranking)            | Additional infrastructure to maintain                |
| At-least-once delivery with offset tracking                   | Latency: seconds (WAL → Debezium → Kafka → consumer) |
| Full audit trail of all changes                               | Requires `wal_level = logical` (higher disk I/O)     |
| Decouples write path from delivery path entirely              | Overkill for simple use cases                        |

## When to Use

- Already running Kafka + Kafka Connect in production
- Need to react to UPDATEs (grouping count changes, score recalculations)
- Want zero application-level coupling between write and delivery
- Need audit trail or event sourcing of all notification state changes
- Migrating from DynamoDB Streams — closest conceptual equivalent

## Comparison to DynamoDB Streams

| DynamoDB Streams          | Debezium + PostgreSQL                   |
|---------------------------|-----------------------------------------|
| Built-in, zero config     | Requires Debezium + Kafka Connect setup |
| Per-shard Lambda trigger  | Kafka consumer group                    |
| 24h retention             | Kafka retention (configurable)          |
| Ordered per partition key | Ordered per Kafka partition             |
| NEW_IMAGE / OLD_IMAGE     | `before` / `after` fields               |
