# Distributed Transactions

## What is it?

A transaction that spans multiple services or databases, ensuring all participants either commit or rollback together (
atomicity across boundaries).

## Why do we need it?

- Operations that touch multiple services must be consistent
- Example: transfer money (debit account A + credit account B)
- Without coordination, partial failures leave inconsistent state

## How does it work?

### Two-Phase Commit (2PC)

```
Coordinator → Prepare → All participants
                         ↓ all vote YES
Coordinator → Commit  → All participants

                         ↓ any votes NO
Coordinator → Abort   → All participants
```

| Phase        | Action                                                                        |
|--------------|-------------------------------------------------------------------------------|
| Prepare      | Coordinator asks "can you commit?" — participants lock resources, vote yes/no |
| Commit/Abort | Coordinator decides based on votes, tells all to commit or rollback           |

### Problems with 2PC

| Problem                 | Description                                                                |
|-------------------------|----------------------------------------------------------------------------|
| Blocking                | If coordinator crashes after prepare, participants hold locks indefinitely |
| Single point of failure | Coordinator crash = stuck transactions                                     |
| Latency                 | Two round-trips + lock duration                                            |
| Availability            | Any participant down = transaction fails                                   |

### Three-Phase Commit (3PC)

Adds a "pre-commit" phase to reduce blocking, but still not partition-tolerant. Rarely used in practice.

## Key decisions

| Decision         | Options                                       | Trade-off                           |
|------------------|-----------------------------------------------|-------------------------------------|
| 2PC vs Saga      | 2PC = strong consistency, Saga = availability | Latency/availability vs consistency |
| Coordinator      | Dedicated vs embedded                         | Fault tolerance vs simplicity       |
| Timeout handling | Abort on timeout vs retry                     | Safety vs liveness                  |

## How is it different from...

| vs                   | Distributed Transaction      | Other                              |
|----------------------|------------------------------|------------------------------------|
| Saga                 | Strong consistency, blocking | Eventual consistency, non-blocking |
| Local transaction    | Spans multiple services/DBs  | Single DB, ACID built-in           |
| Eventual consistency | Immediate consistency        | Converges over time                |

## Popular choices

| Tool        | Approach                                      |
|-------------|-----------------------------------------------|
| XA protocol | Standard 2PC (supported by most DBs)          |
| Seata       | Open-source distributed transaction framework |
| Atomikos    | JTA/XA transaction manager                    |
| Narayana    | JBoss transaction manager                     |

## When to use / when not to use

✅ Financial transactions requiring strong consistency, small number of participants, low-latency networks
❌ Microservices across network boundaries (use Saga), high-throughput systems, when availability > consistency
