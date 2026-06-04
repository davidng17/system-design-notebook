# Metrics

## What is it?

Numeric measurements collected over time that represent the health and performance of a system — counters, gauges,
histograms.

## Why do we need it?

- Real-time system health visibility
- Alerting on anomalies (latency spike, error rate increase)
- Capacity planning
- SLO/SLA tracking

## How does it work?

```
Application → Expose/push metrics → Collection → Storage (TSDB) → Dashboard + Alerts
```

### Metric types

| Type      | What it measures                             | Example                     |
|-----------|----------------------------------------------|-----------------------------|
| Counter   | Cumulative total (only goes up)              | Total requests, errors      |
| Gauge     | Current value (goes up and down)             | CPU usage, queue depth      |
| Histogram | Distribution of values (buckets)             | Request latency percentiles |
| Summary   | Similar to histogram (client-side quantiles) | Response time p50/p95/p99   |

### Frameworks

| Framework           | Focus                                                           |
|---------------------|-----------------------------------------------------------------|
| RED                 | Rate, Errors, Duration (request-driven services)                |
| USE                 | Utilization, Saturation, Errors (resources: CPU, disk, network) |
| Four Golden Signals | Latency, Traffic, Errors, Saturation (Google SRE)               |

## Key decisions

| Decision         | Options                                   | Trade-off                          |
|------------------|-------------------------------------------|------------------------------------|
| Push vs pull     | Push (StatsD) vs pull (Prometheus scrape) | Simplicity vs control              |
| Cardinality      | High (per-user) vs low (per-service)      | Granularity vs storage/performance |
| Aggregation      | Client-side vs server-side                | Accuracy vs network cost           |
| Percentiles      | p50, p95, p99, p99.9                      | Insight vs storage                 |
| Alert thresholds | Static vs dynamic (anomaly detection)     | Simplicity vs noise                |

## Cardinality warning

High-cardinality labels (user_id, request_id) explode time-series count:

- 1000 endpoints × 100 status codes × 10 instances = 1M series
- Keep labels bounded (HTTP method, status class, service name)

## How is it different from...

| vs      | Metrics                            | Other                                 |
|---------|------------------------------------|---------------------------------------|
| Logging | Aggregated numbers, cheap to store | Individual events, expensive at scale |
| Tracing | System-wide health                 | Individual request path               |
| APM     | Infrastructure/app metrics         | Code-level performance (profiling)    |

## Popular choices

| Tool               | Role                                  |
|--------------------|---------------------------------------|
| Prometheus         | Pull-based collection + alerting      |
| Grafana            | Visualization dashboards              |
| Datadog            | Managed metrics + APM + logs          |
| CloudWatch Metrics | AWS native                            |
| VictoriaMetrics    | Prometheus-compatible, better scaling |
| OpenTelemetry      | Vendor-neutral instrumentation SDK    |

## When to use / when not to use

✅ Every production service — metrics are the first line of observability
❌ Don't use metrics for debugging individual requests (use tracing/logs), don't track high-cardinality dimensions
