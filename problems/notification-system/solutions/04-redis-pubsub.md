# Solution 4: Redis Pub/Sub (Real-time Delivery Bridge)

## Overview

Use Redis Pub/Sub as the real-time push layer between the processing pipeline and connected WebSocket clients.
PostgreSQL remains the durable store; Redis handles the ephemeral "user is online right now" delivery.

## Architecture

```
Kafka → Processing Worker → PostgreSQL (persist)
                          → Redis INCR (unread count)
                          → Redis PUBLISH (real-time push)
                                  ↓
                          WebSocket Server (SUBSCRIBE per user) → User sees bell update

User returns after offline → GET /notifications → PostgreSQL (source of truth)
                           → GET /unread-count  → Redis
```

## Implementation

### Write Path (Worker)

```go
func (w *Worker) deliver(ctx context.Context, n Notification) error {
    // 1. Persist to PostgreSQL
    w.db.Exec(ctx, `INSERT INTO notifications (...) VALUES (...)`, ...)

    // 2. Increment unread count
    w.redis.Incr(ctx, fmt.Sprintf("unread:%d", n.RecipientID))

    // 3. Publish to connected clients
    payload, _ := json.Marshal(n)
    w.redis.Publish(ctx, fmt.Sprintf("user:%d:notifications", n.RecipientID), payload)

    return nil
}
```

### WebSocket Server (Subscriber)

```go
func (s *Server) handleWS(userID int64, conn *websocket.Conn) {
    sub := s.redis.Subscribe(ctx, fmt.Sprintf("user:%d:notifications", userID))
    defer sub.Close()

    ch := sub.Channel()
    for msg := range ch {
        conn.WriteMessage(websocket.TextMessage, []byte(msg.Payload))
    }
}
```

### Mark as Read

```go
func (s *Server) markRead(ctx context.Context, userID int64, notifIDs []string) {
    s.db.Exec(ctx, `UPDATE notifications SET is_read = true WHERE id = ANY($1)`, notifIDs)
    s.redis.Set(ctx, fmt.Sprintf("unread:%d", userID), 0, 0) // or DECRBY
}
```

## Flow Summary

| User State | Flow                                                              |
|------------|-------------------------------------------------------------------|
| Online     | Worker → PUBLISH → WebSocket server → User sees real-time update  |
| Offline    | Worker → PostgreSQL + Redis INCR (message dropped, no subscriber) |
| Returns    | Client fetches from PostgreSQL, unread count from Redis           |

## Trade-offs

| Pros                                                  | Cons                                                       |
|-------------------------------------------------------|------------------------------------------------------------|
| Sub-millisecond fan-out to connected clients          | Fire-and-forget — lost if no subscriber listening          |
| Scales WebSocket servers horizontally (all subscribe) | Not a durable delivery mechanism                           |
| Decouples WebSocket layer from processing pipeline    | Redis Pub/Sub has no message persistence or replay         |
| Simple — no consumer groups, no offsets to manage     | Channel-per-user can strain Redis at very high user counts |
| Works across multiple WebSocket server instances      |                                                            |

## When to Use

- Real-time in-app bell updates are a hard requirement (< 2s delivery)
- You already have Redis for unread counts / dedup keys
- WebSocket servers are stateless and horizontally scaled
- Acceptable that offline users don't receive real-time push (they pull on reconnect)

## Why Not Redis Pub/Sub Alone

Redis Pub/Sub is **not durable**. It cannot replace PostgreSQL or the outbox pattern for:

- Guaranteed delivery (push notifications, emails)
- Feed retrieval after reconnect
- Audit trail

**Best used as a complement** — the real-time layer on top of a durable store.

## Combined Architecture (Recommended)

```
Kafka → Worker → PostgreSQL (durable store — outbox pattern for push/email)
              → Redis INCR (unread count)
              → Redis PUBLISH (real-time WebSocket push only)
```

This gives you:

- **Guaranteed delivery** for push/email via outbox pattern
- **Real-time in-app delivery** via Redis Pub/Sub
- **Fast unread count** via Redis
- **Full feed on reconnect** via PostgreSQL
