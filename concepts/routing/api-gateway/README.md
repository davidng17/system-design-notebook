# API Gateway

## What is it?

A single entry point for API consumers that handles cross-cutting concerns (auth, rate limiting, routing,
transformation) before forwarding to backend services.

## Why do we need it?

- Single entry point for microservices
- Centralize cross-cutting concerns
- API versioning and deprecation
- Protocol translation (REST → gRPC, WebSocket)
- Request/response transformation

## How does it work?

```
Client → API Gateway → Service A
         (auth, rate   → Service B
          limit, route → Service C
          transform)
```

### Typical pipeline

```
Request → Auth → Rate Limit → Route Match → Transform → Backend → Response Transform → Client
```

## Key decisions

| Decision              | Options                                  | Trade-off               |
|-----------------------|------------------------------------------|-------------------------|
| Scope                 | Edge gateway vs internal gateway         | Blast radius vs reuse   |
| Logic in gateway      | Thin (route only) vs fat (orchestration) | Simplicity vs coupling  |
| Config approach       | Declarative (YAML) vs code (plugins)     | Ease vs flexibility     |
| Per-service vs shared | One gateway vs gateway per team          | Autonomy vs consistency |

## What belongs in an API gateway?

✅ Authentication/authorization, rate limiting, request routing, SSL termination, logging, CORS, request ID injection

❌ Business logic, data transformation beyond simple mapping, orchestration (use BFF or service)

## How is it different from...

| vs                         | API Gateway                             | Other                         |
|----------------------------|-----------------------------------------|-------------------------------|
| Load balancer              | API-aware (auth, transform, versioning) | Connection distribution only  |
| Reverse proxy              | API lifecycle management                | Generic proxying              |
| Service mesh               | North-south (client → service)          | East-west (service → service) |
| BFF (Backend for Frontend) | Generic, shared                         | Client-specific aggregation   |

## Popular choices

| Tool                  | Type           | Strengths                        |
|-----------------------|----------------|----------------------------------|
| Kong                  | OSS/Enterprise | Plugin ecosystem, Lua/Go plugins |
| AWS API Gateway       | Managed        | Lambda integration, usage plans  |
| Envoy + control plane | OSS            | High performance, gRPC-native    |
| Traefik               | OSS            | K8s-native, auto-discovery       |
| Apigee                | Managed        | Enterprise API management        |
| APISIX                | OSS            | High performance, dynamic        |

## When to use / when not to use

✅ Microservices with external clients, need centralized auth/rate-limiting, API versioning
❌ Monolith with single API, internal service-to-service (use service mesh), simple static sites
