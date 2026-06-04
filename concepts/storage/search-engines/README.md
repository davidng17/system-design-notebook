# Search Engines

## What is it?

A system optimized for full-text search, relevance ranking, and complex queries over large volumes of text/structured
data using inverted indexes.

## Why do we need it?

- Full-text search with relevance scoring
- Fuzzy matching, typo tolerance
- Faceted search and aggregations
- Sub-second queries over billions of documents
- Features databases can't do well: autocomplete, "did you mean", synonyms

## How does it work?

### Inverted index

```
Document 1: "the quick brown fox"
Document 2: "the lazy brown dog"

Index:
  "brown" → [doc1, doc2]
  "quick" → [doc1]
  "lazy"  → [doc2]
  "fox"   → [doc1]
```

### Pipeline

```
Ingest → Analyze (tokenize, stem, lowercase) → Index → Query → Score → Return
```

### Scoring

- **TF-IDF**: Term frequency × inverse document frequency
- **BM25**: Improved TF-IDF (Elasticsearch default)
- **Vector search**: Embedding similarity (semantic search)

## Key decisions

| Decision         | Options                           | Trade-off                     |
|------------------|-----------------------------------|-------------------------------|
| Source of truth  | Search engine vs DB + sync        | Simplicity vs consistency     |
| Sync strategy    | Dual-write vs CDC vs batch        | Freshness vs complexity       |
| Index design     | One big index vs index-per-tenant | Query simplicity vs isolation |
| Relevance tuning | Default vs custom scoring         | Effort vs quality             |

## How is it different from...

| vs                  | Search Engine                     | Other                                           |
|---------------------|-----------------------------------|-------------------------------------------------|
| DB full-text search | Dedicated, feature-rich, scalable | Built-in, limited, good enough for simple cases |
| Data warehouse      | Real-time queries, relevance      | Batch analytics, aggregation                    |
| Cache               | Complex queries, fuzzy matching   | Exact key lookup                                |

## Popular choices

| Tool          | Strengths                                  |
|---------------|--------------------------------------------|
| Elasticsearch | Most popular, rich ecosystem, aggregations |
| OpenSearch    | AWS fork of Elasticsearch, managed option  |
| Meilisearch   | Simple, fast, typo-tolerant, good DX       |
| Typesense     | Easy to use, low latency                   |
| Solr          | Mature, Apache ecosystem                   |
| Algolia       | Managed, instant search, great UX          |

## When to use / when not to use

✅ Product search, log analysis, autocomplete, faceted navigation, analytics dashboards
❌ Primary data store, simple key lookups, transactional data, small datasets (DB LIKE is fine)
