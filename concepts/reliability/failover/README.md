# Failover

## What is it?

The process of switching to a redundant or standby system when the primary system fails, ensuring continuity of service.

## Why do we need it?

- Minimize downtime during failures
- Meet SLA/uptime requirements
- Handle hardware failures, network partitions, regional outages

## How does it work?

### Strategies

| Strategy                     | How                                                    | RTO             | Cost                     |
|------------------------------|--------------------------------------------------------|-----------------|--------------------------|
| Active-Passive (hot standby) | Standby receives data, takes over on failure           | Seconds-minutes | 2x infra (idle standby)  |
| Active-Active                | Both serve traffic, redistribute on failure            | Near-zero       | 2x infra (both utilized) |
| Warm standby                 | Standby running but not serving, periodic sync         | Minutes         | Lower than hot           |
| Pilot light                  | Minimal standby (DB replica only), scale up on failure | 10-30 min       | Lowest                   |

### Detection + switchover

```
Monitor → Detect failure → Trigger failover → Redirect traffic → Verify
```

| Detection method     | Speed   | Risk            |
|----------------------|---------|-----------------|
| Health check failure | Seconds | False positives |
| Heartbeat timeout    | Seconds | Split-brain     |
| Manual trigger       | Minutes | Human delay     |

## Key decisions

| Decision                        | Options                                 | Trade-off                  |
|---------------------------------|-----------------------------------------|----------------------------|
| Active-active vs active-passive | Active-active = fast, Passive = simpler | Cost/complexity vs RTO     |
| Automatic vs manual failover    | Auto = fast, Manual = safe              | Speed vs control           |
| Failback strategy               | Automatic vs manual                     | Convenience vs data safety |
| Split-brain prevention          | Quorum, fencing, STONITH                | Complexity vs correctness  |

## Split-brain problem

When both nodes think they're primary:

- **Fencing**: Kill the old primary (STONITH - Shoot The Other Node In The Head)
- **Quorum**: Majority vote decides who's primary
- **Lease-based**: Primary holds a time-limited lease

## How is it different from...

| vs                | Failover                             | Other                                     |
|-------------------|--------------------------------------|-------------------------------------------|
| Load balancing    | Handles failure of entire component  | Distributes load across healthy instances |
| Retry             | Switches to different system         | Retries same system                       |
| Disaster recovery | Operational continuity (same region) | Regional/catastrophic recovery            |

## Popular choices

| Scenario     | Tools                                                     |
|--------------|-----------------------------------------------------------|
| Database     | RDS Multi-AZ, PostgreSQL Patroni, MySQL Group Replication |
| DNS failover | Route 53 health checks, Cloudflare load balancing         |
| Application  | K8s pod rescheduling, ECS task replacement                |
| Multi-region | Route 53 failover routing, Global Accelerator             |

## When to use / when not to use

✅ Production systems with SLA requirements, stateful services, databases, critical infrastructure
❌ Stateless services (just add instances), development environments, cost-constrained non-critical systems
