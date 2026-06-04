# Solution 1: PostgreSQL LISTEN/NOTIFY

## Overview

Use PostgreSQL's built-in pub/sub mechanism to push real-time notifications to delivery services immediately after a
notification is persisted.

## Architecture

```
Kafka → Processing Worker → INSERT into PostgreSQL
                                    ↓ (trigger)
                            pg_notify('new_notification', payload)
                                    ↓
                            Delivery Service (LISTEN) → WebSocket → User
```

## Implementation

### Trigger on Insert

```sql
CREATE
OR REPLACE FUNCTION notify_new_notification()
RETURNS TRIGGER AS $$
BEGIN
  PERFORM
pg_notify(
    'new_notification',
    json_build_object(
      'id', NEW.id,
      'recipient_id', NEW.recipient_id,
      'type', NEW.type,
      'preview_text', NEW.preview_text
    )::text
  );
RETURN NEW;
END;
$$
LANGUAGE plpgsql;

CREATE TRIGGER trg_notify_new
    AFTER INSERT
    ON notifications
    FOR EACH ROW EXECUTE FUNCTION notify_new_notification();
```

### Listener (Go)

```go
conn, _ := pgx.Connect(ctx, connString)
conn.Exec(ctx, "LISTEN new_notification")

for {
msg, _ := conn.WaitForNotification(ctx)
var n NotificationEvent
json.Unmarshal([]byte(msg.Payload), &n)
// Push to WebSocket, update unread count, trigger push/email
deliver(n)
}
```

## Trade-offs

| Pros                                               | Cons                                                        |
|----------------------------------------------------|-------------------------------------------------------------|
| Zero infrastructure overhead — built into Postgres | At-most-once delivery (lost if listener is down)            |
| Sub-second latency                                 | Payload limit: 8KB per notification                         |
| No additional dependencies                         | Doesn't scale horizontally (single connection per listener) |
| Simple to implement and debug                      | No replay/backfill capability                               |

## When to Use

- Small-to-medium scale (< 10K notifications/sec)
- Team wants minimal infrastructure
- Acceptable to lose real-time push occasionally (user will see on next feed pull)
- Prototype or early-stage product

## Failure Mode

If the listener process crashes, notifications fired during downtime are **lost**. Mitigation: combine with a polling
fallback that checks `created_at > last_seen` on reconnect.
