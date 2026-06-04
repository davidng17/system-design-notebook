# Distributed Tracing

## What is it?

Tracking a request's journey across multiple services, capturing timing, dependencies, and context at each hop to
understand end-to-end latency and failure points.

## Why do we need it?

- Understand where latency comes from in microservices
- Identify which service caused a failure
- Visualize request flow and dependencies
- Find bottlenecks and optimize critical paths

## How does it work?

```
Request → Service A (span 1) → Service B (span 2) → Service C (span 3)
              └── Trace ID: abc-123 propagated through all services
```

### Core concepts

| Concept             | Description                                                |
|---------------------|------------------------------------------------------------|
| Trace               | End-to-end journey of a request (collection of spans)      |
| Span                | Single operation within a trace (service call, DB query)   |
| Trace ID            | Unique ID for the entire request flow                      |
| Span ID             | Unique ID for each operation                               |
| Parent Span ID      | Links child span to parent                                 |
| Context propagation | Passing trace/span IDs across service boundaries (headers) |

### Propagation headers

```
traceparent: 00-<trace-id>-<span-id>-<flags>   (W3C standard)
X-B3-TraceId / X-B3-SpanId                      (Zipkin/B3)
```

### Sampling strategies

| Strategy   | How                                              | Trade-off                |
|------------|--------------------------------------------------|--------------------------|
| Head-based | Decide at entry point (sample 1%)                | Simple, may miss errors  |
| Tail-based | Decide after trace completes (keep errors, slow) | Accurate, resource-heavy |
| Adaptive   | Adjust rate based on traffic                     | Balanced                 |

## Key decisions

| Decision           | Options                      | Trade-off                  |
|--------------------|------------------------------|----------------------------|
| Sampling rate      | 1%, 10%, 100%                | Cost vs visibility         |
| Instrumentation    | Auto (agent) vs manual (SDK) | Effort vs control          |
| Propagation format | W3C TraceContext vs B3       | Standard vs legacy         |
| Storage            | Self-hosted vs managed       | Cost vs operational burden |

## How is it different from...

| vs      | Distributed Tracing            | Other                               |
|---------|--------------------------------|-------------------------------------|
| Logging | Cross-service request flow     | Single-service events               |
| Metrics | Individual request analysis    | Aggregated system health            |
| APM     | Open standard, focused on flow | Vendor-specific, includes profiling |

## Popular choices

| Tool          | Role                                       |
|---------------|--------------------------------------------|
| Jaeger        | Open-source trace storage + UI             |
| Zipkin        | Open-source, mature                        |
| OpenTelemetry | Vendor-neutral SDK (instrumentation)       |
| AWS X-Ray     | Managed, AWS-integrated                    |
| Datadog APM   | Managed, correlated with logs/metrics      |
| Grafana Tempo | Trace storage backend (pairs with Grafana) |

## OpenTelemetry (OTel)

The emerging standard — provides SDKs for traces, metrics, and logs:

- Language SDKs (auto-instrumentation for popular frameworks)
- Collector (receive, process, export telemetry)
- OTLP protocol (standard export format)

## When to use / when not to use

✅ Microservices, debugging latency issues, understanding dependencies, SLO tracking
❌ Monolith (use profiling instead), very high-throughput paths without sampling, simple two-service architectures
