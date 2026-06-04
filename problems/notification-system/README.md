Notification System
---

**Table of Contents**
<!-- TOC -->

* [Problem Statement](#problem-statement)
* [Real-World Complexity](#real-world-complexity)
* [Constraints & Requirements](#constraints--requirements)
    * [Functional](#functional)
    * [Non-functional](#non-functional)
* [Definition of Done](#definition-of-done)

<!-- TOC -->

# Problem Statement

Design the notification bell system for a social media platform (think Instagram/Facebook). When a user gets likes,
comments, follows, mentions, or friend activity — they see a consolidated, ranked feed behind the bell icon with an
unread count badge.

This is NOT just "send a push notification." It's a full notification feed with storage, ranking, grouping, and
real-time delivery.

# Real-World Complexity

Beyond basic fan-out and delivery, production notification systems must handle:

| Concern                  | Why It Matters                                                        | Example                                                               |
|--------------------------|-----------------------------------------------------------------------|-----------------------------------------------------------------------|
| **Ranking**              | Users get 100s of notifications/day — show the most relevant first    | A comment from a close friend ranks above a like from a stranger      |
| **Grouping/Aggregation** | Avoid flooding the feed with repetitive items                         | "Alice and 42 others liked your photo" instead of 43 separate entries |
| **Deduplication**        | Same event can be triggered multiple times (retries, race conditions) | User unlikes then relikes — don't show two notifications              |
| **ML Scoring**           | Predict which notifications the user will actually engage with        | Score based on sender relationship, content type, time decay          |
| **Recommendation**       | Surface notifications the user didn't explicitly subscribe to         | "Your friend just posted for the first time in a while"               |
| **Rate Limiting**        | Protect users from notification spam                                  | Max 5 push notifications per hour per user                            |
| **User Preferences**     | Per-channel, per-type opt-in/out                                      | "Email me for comments, push for DMs, mute group activity"            |
| **Read/Unread State**    | Track what's been seen vs. acted upon                                 | Unread count badge, mark-all-as-read                                  |

# Constraints & Requirements

## Functional

- Generate notifications from events (like, comment, follow, mention, share)
- Group related notifications (N people liked your post)
- Rank notification feed by relevance, not just recency
- Deduplicate within a time window
- Support unread count and mark-as-read
- Multi-channel delivery: in-app feed, push, email (with different rules per channel)

## Non-functional

- Write throughput: 100K+ events/sec (viral post scenario)
- Read latency: < 100ms to load notification feed
- Real-time: in-app bell updates within 2s of event
- Storage: retain 90 days of notifications per user

# Definition of Done

- [ ] Core fan-out and notification generation implemented
- [ ] Grouping/aggregation logic (N people liked X)
- [ ] Deduplication with idempotency keys
- [ ] Ranking model (even a simple heuristic-based one)
- [ ] Unread count with mark-as-read
- [ ] Unit tests covering edge cases
- [ ] Design doc with trade-off analysis
