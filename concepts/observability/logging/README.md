# Logging

## What is it?

Recording discrete events (with context) that happen in a system for debugging, auditing, and operational visibility.

## Why do we need it?

- Debug production issues (what happened and when)
- Audit trail (who did what)
- Alerting on error patterns
- Compliance requirements

## How does it work?

```
Application → Log event → Collector/Agent → Aggregation → Storage → Query/Alert
```

### Structured vs unstructured

```
Unstructured: "User 123 failed to login from 1.2.3.4"
Structured:   {"event": "login_failed", "user_id": 123, "ip": "1.2.3.4", "timestamp": "..."}
```

Always use structured logging — it's searchable, parseable, and filterable.

### Log levels

| Level | Use for                                                     |
|-------|-------------------------------------------------------------|
| ERROR | Something failed, needs attention                           |
| WARN  | Unexpected but handled, potential issue                     |
| INFO  | Significant business events (request served, job completed) |
| DEBUG | Detailed diagnostic (disabled in production)                |

## Key decisions

| Decision    | Options                              | Trade-off                   |
|-------------|--------------------------------------|-----------------------------|
| Format      | JSON vs logfmt vs plain text         | Parseability vs readability |
| Transport   | File → agent vs direct ship          | Reliability vs latency      |
| Retention   | Days vs months vs years              | Cost vs compliance          |
| Sampling    | Log everything vs sample high-volume | Completeness vs cost        |
| Correlation | Request ID, trace ID                 | Debuggability vs overhead   |

## Best practices

- Include **correlation IDs** (request ID, trace ID) in every log
- Log at service boundaries (incoming request, outgoing call)
- Don't log sensitive data (PII, tokens, passwords)
- Use consistent field names across services
- Set appropriate log levels (don't INFO-log every DB query)

## How is it different from...

| vs       | Logging                           | Other                               |
|----------|-----------------------------------|-------------------------------------|
| Metrics  | Discrete events, high cardinality | Aggregated numbers, low cardinality |
| Tracing  | Single event in one service       | Request flow across services        |
| Auditing | Operational debugging             | Compliance, who-did-what            |

## Popular choices

| Tool                                    | Role                                           |
|-----------------------------------------|------------------------------------------------|
| ELK (Elasticsearch + Logstash + Kibana) | Full stack (store + ingest + visualize)        |
| Loki + Grafana                          | Log aggregation (label-indexed, not full-text) |
| Fluentd / Fluent Bit                    | Log collection and forwarding                  |
| CloudWatch Logs                         | AWS managed                                    |
| Datadog Logs                            | Managed, correlated with metrics/traces        |

## When to use / when not to use

✅ Every service needs logging — it's non-negotiable
❌ Don't use logs for metrics (use counters instead), don't log high-frequency events without sampling
