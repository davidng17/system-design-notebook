# Solution 2: Transactional Outbox Pattern

## Overview

Write notifications and delivery tasks in a single transaction. A separate poller picks up pending delivery tasks,
ensuring exactly-once delivery semantics regardless of crashes.

## Architecture

```
Kafka → Processing Worker → BEGIN TX
                              INSERT INTO notifications
                              INSERT INTO notification_outbox
                            COMMIT
                                    ↓
                            Outbox Poller (100-500ms) → Deliver (WebSocket / Push / Email)
                                                     → UPDATE processed_at
```

## Implementation

### Schema

```sql
CREATE TABLE notification_outbox (
  id              BIGSERIAL PRIMARY KEY,
  notification_id UUID NOT NULL,
  recipient_id    BIGINT NOT NULL,
  channel         VARCHAR(16) NOT NULL, -- 'websocket', 'push', 'email'
  payload         JSONB NOT NULL,
  processed_at    TIMESTAMPTZ,
  created_at      TIMESTAMPTZ DEFAULT now()
);

CREATE INDEX idx_outbox_pending ON notification_outbox (created_at)
  WHERE processed_at IS NULL;
```

### Write Path (Transactional)

```go
tx, _ := db.Begin(ctx)

tx.Exec(ctx, `INSERT INTO notifications (id, recipient_id, type, actors, actor_count, preview_text, score)
              VALUES ($1, $2, $3, $4, $5, $6, $7)`,
    notifID, recipientID, eventType, actors, actorCount, preview, score)

tx.Exec(ctx, `INSERT INTO notification_outbox (notification_id, recipient_id, channel, payload)
              VALUES ($1, $2, $3, $4)`,
    notifID, recipientID, "websocket", payload)

tx.Commit(ctx)
```

### Poller (Scalable with SKIP LOCKED)

```go
func (p *Poller) poll(ctx context.Context) {
    rows, _ := p.db.Query(ctx, `
        UPDATE notification_outbox
        SET processed_at = now()
        WHERE id IN (
            SELECT id FROM notification_outbox
            WHERE processed_at IS NULL
            ORDER BY created_at
            LIMIT 100
            FOR UPDATE SKIP LOCKED
        )
        RETURNING notification_id, recipient_id, channel, payload
    `)
    for rows.Next() {
        var task OutboxTask
        rows.Scan(&task.NotificationID, &task.RecipientID, &task.Channel, &task.Payload)
        p.deliver(ctx, task)
    }
}
```

### Cleanup

```sql
-- Periodically delete processed entries older than 24h
DELETE FROM notification_outbox WHERE processed_at < now() - INTERVAL '24 hours';
```

## Trade-offs

| Pros                                                        | Cons                              |
|-------------------------------------------------------------|-----------------------------------|
| Exactly-once delivery semantics                             | Polling adds 100-500ms latency    |
| Survives crashes (unprocessed rows stay pending)            | Additional table to manage        |
| Horizontally scalable (multiple pollers with `SKIP LOCKED`) | Requires periodic cleanup job     |
| Works with any delivery channel                             | Slightly more write amplification |
| No external infrastructure beyond Postgres                  |                                   |

## When to Use

- Delivery guarantees are critical (push notifications, emails must not be lost)
- System must survive process crashes without message loss
- Need horizontal scaling of delivery workers
- Production systems with SLA requirements

## Scaling

- Multiple poller instances compete via `FOR UPDATE SKIP LOCKED` — no coordination needed
- Partition outbox by `recipient_id % N` for further throughput
- Tune batch size and poll interval based on latency vs. DB load tradeoff
