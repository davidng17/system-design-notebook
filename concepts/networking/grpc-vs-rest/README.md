# gRPC vs REST

## What are they?

- **REST**: Architectural style using HTTP/1.1 (or HTTP/2) with JSON, resource-oriented URLs
- **gRPC**: RPC framework using HTTP/2 with Protocol Buffers (binary), service/method-oriented

## Comparison

| Aspect          | REST                                  | gRPC                           |
|-----------------|---------------------------------------|--------------------------------|
| Protocol        | HTTP/1.1 or HTTP/2                    | HTTP/2 (required)              |
| Payload         | JSON (text)                           | Protobuf (binary)              |
| Contract        | OpenAPI/Swagger (optional)            | .proto file (required)         |
| Streaming       | Limited (SSE, WebSocket separate)     | Native bidirectional streaming |
| Code generation | Optional                              | Built-in (multi-language)      |
| Browser support | Native                                | Needs gRPC-Web proxy           |
| Human readable  | Yes (JSON)                            | No (binary)                    |
| Performance     | Slower (text parsing, larger payload) | Faster (binary, multiplexing)  |
| Caching         | HTTP caching built-in                 | No native HTTP caching         |

## When to pick which

### Use REST when:

- Public-facing APIs (browser clients)
- Simple CRUD operations
- Need HTTP caching
- Team familiarity / ecosystem tooling
- Loose coupling between teams/orgs

### Use gRPC when:

- Internal service-to-service communication
- Low latency / high throughput required
- Streaming (real-time data, long-lived connections)
- Polyglot services (strong code generation)
- Strict contract enforcement needed

## Key decisions

| Decision        | Options                       | Trade-off                     |
|-----------------|-------------------------------|-------------------------------|
| External API    | REST (or GraphQL)             | Browser compatibility         |
| Internal API    | gRPC                          | Performance + contracts       |
| Mixed           | REST external + gRPC internal | Complexity vs optimization    |
| Streaming needs | gRPC or WebSocket             | Native support vs workarounds |

## How they work together

```
Browser → REST (API Gateway) → gRPC (internal services)
Mobile  → REST or gRPC-Web  ↗
```

Common pattern: API gateway translates REST ↔ gRPC at the boundary.

## Popular choices

| Tool           | Ecosystem                                     |
|----------------|-----------------------------------------------|
| gRPC (Google)  | Go, Java, Python, C++ — official libraries    |
| Connect (Buf)  | gRPC-compatible, better HTTP support          |
| Twirp (Twitch) | Simpler gRPC alternative, HTTP/1.1 compatible |
| REST + OpenAPI | Express, Spring, Gin — any HTTP framework     |

## Hybrid considerations

- Use **buf** for proto management and linting
- **gRPC-Gateway** generates REST endpoints from proto definitions
- **Connect** protocol supports both gRPC and HTTP/JSON from same definition
