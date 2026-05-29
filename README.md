# System Design Notebook

Hands-on system design solutions with problem breakdowns, design decisions, and working implementations in Go and Java.

## Problems

| # | Problem | Key Concepts | Status |
|---|---------|-------------|--------|
| 1 | [Rate Limiter](problems/rate-limiter/) | Token bucket, sliding window | 🚧 |
| 2 | URL Shortener | Hashing, base62, DB design | ⬚ |
| 3 | Message Queue | Pub/sub, ordering, persistence | ⬚ |
| 4 | Distributed Cache | Consistent hashing, eviction | ⬚ |
| 5 | Search Autocomplete | Trie, ranking, prefix matching | ⬚ |
| 6 | Notification System | Fan-out, delivery guarantees | ⬚ |

## Structure

Each problem follows a consistent format:

```
problems/<name>/
├── README.md      # Problem statement, constraints, DoD
├── design.md      # Solution approach, trade-offs, diagrams
├── go/            # Go implementation
└── java/          # Java implementation
```

## How to Use

1. Read the problem README for context and constraints
2. Review design.md for architecture decisions
3. Run implementations with tests and benchmarks

```bash
# Go
cd problems/rate-limiter/go && go test -v -bench=.

# Java
cd problems/rate-limiter/java && mvn test
```
