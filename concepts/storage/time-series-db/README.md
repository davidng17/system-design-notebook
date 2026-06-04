# Time-Series Database

## What is it?

A database optimized for storing and querying data points indexed by time — measurements, events, or observations that
arrive in chronological order.

## Why do we need it?

- Metrics/monitoring data is inherently time-ordered
- Write-heavy workloads (constant stream of data points)
- Time-based queries (last 5 min, daily aggregates)
- Efficient compression of time-ordered data
- Automatic data retention/downsampling

## How does it work?

```
Data point: {metric, tags, timestamp, value}
Example: {cpu_usage, host=web-1, 2024-01-01T00:00:00Z, 72.5}
```

### Optimizations

| Technique               | Purpose                                        |
|-------------------------|------------------------------------------------|
| Columnar storage        | Compress similar values together               |
| Time-based partitioning | Fast range queries, easy retention             |
| Downsampling            | Reduce granularity for old data (1s → 1m → 1h) |
| Append-only writes      | No random updates, sequential I/O              |

## Key decisions

| Decision         | Options                              | Trade-off                     |
|------------------|--------------------------------------|-------------------------------|
| Retention policy | Keep all vs downsample + delete      | Storage cost vs granularity   |
| Query language   | SQL-like vs custom (PromQL, Flux)    | Familiarity vs expressiveness |
| Push vs pull     | Agents push vs server scrapes        | Simplicity vs control         |
| Cardinality      | High (per-user) vs low (per-service) | Granularity vs performance    |

## How is it different from...

| vs             | Time-Series DB                        | Other                            |
|----------------|---------------------------------------|----------------------------------|
| Relational DB  | Optimized for time-range, append-only | General purpose, random access   |
| Log storage    | Numeric metrics, aggregation          | Text events, full-text search    |
| Data warehouse | Real-time ingestion, recent data      | Batch loads, historical analysis |

## Popular choices

| Tool            | Strengths                                   |
|-----------------|---------------------------------------------|
| Prometheus      | Pull-based, PromQL, K8s native, alerting    |
| InfluxDB        | Push-based, SQL-like (Flux), managed option |
| TimescaleDB     | PostgreSQL extension, full SQL              |
| VictoriaMetrics | Prometheus-compatible, better performance   |
| ClickHouse      | Columnar, analytics + time-series           |
| AWS Timestream  | Managed, serverless                         |

## When to use / when not to use

✅ Infrastructure metrics, IoT sensor data, financial tick data, application performance monitoring
❌ General-purpose CRUD, relational data, full-text search, infrequent writes
