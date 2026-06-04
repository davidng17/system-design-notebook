# Health Checks

## What is it?

Endpoints or probes that report whether a service is functioning correctly, used by load balancers, orchestrators, and
monitoring systems to make routing and restart decisions.

## Why do we need it?

- Route traffic away from unhealthy instances
- Auto-restart failed containers
- Prevent deploying broken versions (readiness)
- Enable zero-downtime deployments

## How does it work?

```
Load Balancer / K8s → GET /health → 200 OK (healthy) or 503 (unhealthy)
                                         ↓
                              Route traffic / restart pod
```

### Types (Kubernetes model)

| Probe     | Question it answers           | Action on failure             |
|-----------|-------------------------------|-------------------------------|
| Liveness  | Is the process alive?         | Restart container             |
| Readiness | Can it serve traffic?         | Remove from load balancer     |
| Startup   | Has it finished initializing? | Wait (don't kill prematurely) |

### Depth levels

| Level      | Checks                                | Use case         |
|------------|---------------------------------------|------------------|
| Shallow    | Process is up, returns 200            | Liveness         |
| Deep       | DB connection, cache, downstream deps | Readiness        |
| Dependency | Specific downstream service health    | Targeted routing |

## Key decisions

| Decision             | Options                                | Trade-off                             |
|----------------------|----------------------------------------|---------------------------------------|
| Shallow vs deep      | Shallow = fast/stable, Deep = accurate | False positives vs cascading failures |
| Check frequency      | 5s vs 30s                              | Detection speed vs load               |
| Failure threshold    | 1 vs 3 consecutive failures            | Sensitivity vs flap resistance        |
| Include dependencies | Yes vs no                              | Accuracy vs cascade risk              |

## Anti-patterns

- **Deep liveness check**: Including DB check in liveness → DB blip restarts all pods
- **No readiness check**: Traffic hits pods during startup → errors
- **Shared health for all deps**: One slow dep marks entire service unhealthy

## How is it different from...

| vs                 | Health Check                         | Other                               |
|--------------------|--------------------------------------|-------------------------------------|
| Monitoring/metrics | Binary up/down for routing decisions | Continuous measurement for alerting |
| Circuit breaker    | External probe                       | Internal failure tracking           |
| Heartbeat          | Pull-based (prober asks)             | Push-based (service reports)        |

## Popular choices

| Tool/Platform        | Health check mechanism                              |
|----------------------|-----------------------------------------------------|
| Kubernetes           | Liveness/readiness/startup probes (HTTP, TCP, exec) |
| AWS ALB/NLB          | Target group health checks                          |
| Consul               | HTTP, TCP, script, gRPC checks                      |
| Spring Boot Actuator | `/actuator/health` with auto-configured indicators  |

## When to use / when not to use

✅ Any service behind a load balancer, containerized services, rolling deployments
❌ Batch jobs (use exit codes), serverless functions (platform handles it)
