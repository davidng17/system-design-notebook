# Auto-Scaling

## What is it?

Automatically adjusting the number of compute instances based on demand — scaling out when load increases and scaling in
when it decreases.

## Why do we need it?

- Handle traffic spikes without over-provisioning
- Reduce cost during low-traffic periods
- Maintain performance SLOs automatically
- Remove human intervention from scaling decisions

## How does it work?

```
Metrics (CPU, requests, queue depth) → Scaling policy → Add/remove instances → Cooldown
```

### Scaling strategies

| Strategy                | How                                       | Best for               |
|-------------------------|-------------------------------------------|------------------------|
| Reactive (metric-based) | Scale when threshold breached             | General purpose        |
| Predictive (scheduled)  | Scale based on time patterns              | Known traffic patterns |
| Target tracking         | Maintain metric at target value           | Simple, effective      |
| Step scaling            | Different actions at different thresholds | Graduated response     |

### Scaling directions

| Direction | Trigger   | Risk                             |
|-----------|-----------|----------------------------------|
| Scale out | High load | Cost (if too aggressive)         |
| Scale in  | Low load  | Availability (if too aggressive) |

## Key decisions

| Decision          | Options                                 | Trade-off                   |
|-------------------|-----------------------------------------|-----------------------------|
| Metric choice     | CPU, request count, queue depth, custom | Relevance vs simplicity     |
| Cooldown period   | 60s, 300s                               | Stability vs responsiveness |
| Min/max instances | Conservative vs aggressive              | Cost vs availability        |
| Scale-in policy   | Aggressive vs conservative              | Cost savings vs stability   |
| Warm-up time      | Instance boot + app startup             | Speed vs readiness          |

## Common metrics for scaling

| Metric                   | Good for                                     |
|--------------------------|----------------------------------------------|
| CPU utilization          | Compute-bound workloads                      |
| Request count / RPS      | Web servers, APIs                            |
| Queue depth              | Worker/consumer services                     |
| Response latency         | User-facing services                         |
| Custom (business metric) | Domain-specific (active users, jobs pending) |

## Challenges

| Challenge                        | Mitigation                                         |
|----------------------------------|----------------------------------------------------|
| Cold start                       | Pre-warming, minimum instances, predictive scaling |
| Flapping (scale up/down rapidly) | Cooldown periods, hysteresis                       |
| Downstream overload              | Scale dependencies too, circuit breakers           |
| Stateful services                | Drain connections before termination               |

## How is it different from...

| vs             | Auto-Scaling               | Other                                |
|----------------|----------------------------|--------------------------------------|
| Load balancing | Adjusts capacity           | Distributes across existing capacity |
| Serverless     | Instance-level granularity | Request-level granularity            |
| Manual scaling | Automatic, reactive        | Human decision, proactive            |

## Popular choices

| Platform             | Auto-scaling mechanism                          |
|----------------------|-------------------------------------------------|
| AWS EC2 Auto Scaling | ASG + scaling policies                          |
| Kubernetes HPA       | Horizontal Pod Autoscaler (CPU, custom metrics) |
| Kubernetes VPA       | Vertical Pod Autoscaler (resize pods)           |
| KEDA                 | Event-driven autoscaling (queue depth, etc.)    |
| AWS ECS              | Service auto-scaling                            |
| GCP MIG              | Managed Instance Groups                         |

## When to use / when not to use

✅ Variable traffic patterns, cost optimization, stateless services, cloud-native apps
❌ Stateful services without proper drain handling, when cold start time > acceptable latency, fixed-capacity licensing
