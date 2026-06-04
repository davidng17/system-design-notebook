# SQL vs NoSQL

## What are they?

- **SQL (Relational)**: Structured data in tables with rows/columns, enforced schema, ACID transactions, SQL query
  language
- **NoSQL**: Umbrella term for non-relational databases — document, key-value, wide-column, graph

## Comparison

| Aspect         | SQL                  | NoSQL                                |
|----------------|----------------------|--------------------------------------|
| Schema         | Fixed, enforced      | Flexible, schema-on-read             |
| Scaling        | Vertical (primarily) | Horizontal (designed for it)         |
| Transactions   | ACID, multi-row      | Varies (single-doc atomic, eventual) |
| Query language | SQL (standardized)   | Varies per DB                        |
| Joins          | Native, efficient    | Application-level or denormalized    |
| Data model     | Normalized tables    | Denormalized documents/KV            |
| Consistency    | Strong (default)     | Tunable (often eventual)             |

## NoSQL categories

| Type        | Model                     | Best for                           | Examples         |
|-------------|---------------------------|------------------------------------|------------------|
| Document    | JSON/BSON documents       | Flexible schemas, nested data      | MongoDB, CouchDB |
| Key-Value   | Simple key → value        | Caching, sessions, simple lookups  | Redis, DynamoDB  |
| Wide-Column | Row key → column families | Time-series, analytics, high write | Cassandra, HBase |
| Graph       | Nodes + edges             | Relationships, social networks     | Neo4j, Neptune   |

## When to pick which

### Use SQL when:

- Complex queries with joins
- ACID transactions across multiple entities
- Well-defined, stable schema
- Reporting and analytics
- Referential integrity matters

### Use NoSQL when:

- Flexible/evolving schema
- Horizontal scale needed
- High write throughput
- Denormalized access patterns (read by key)
- Hierarchical/nested data

## Key decisions

| Decision          | Options                                       | Trade-off                            |
|-------------------|-----------------------------------------------|--------------------------------------|
| Consistency model | Strong (SQL) vs eventual (NoSQL)              | Correctness vs availability/latency  |
| Data modeling     | Normalize vs denormalize                      | Write simplicity vs read performance |
| Scaling strategy  | Vertical vs horizontal                        | Cost ceiling vs complexity           |
| Query flexibility | Ad-hoc (SQL) vs access-pattern-driven (NoSQL) | Flexibility vs performance           |

## Popular choices

| Database    | Type               | Strengths                             |
|-------------|--------------------|---------------------------------------|
| PostgreSQL  | SQL                | Extensions, JSON support, reliable    |
| MySQL       | SQL                | Widely deployed, replication          |
| DynamoDB    | Key-Value/Document | Managed, predictable performance      |
| MongoDB     | Document           | Flexible schema, aggregation pipeline |
| Cassandra   | Wide-Column        | Write-heavy, multi-DC                 |
| CockroachDB | NewSQL             | SQL + horizontal scaling              |

## Common misconception

"NoSQL is faster than SQL" — not inherently. Performance depends on access patterns, indexing, and data modeling. A
well-indexed SQL query can outperform a poorly-modeled NoSQL query.
