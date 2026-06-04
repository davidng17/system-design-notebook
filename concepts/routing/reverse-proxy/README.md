# Reverse Proxy

## What is it?

A server that sits in front of backend servers, forwarding client requests to them and returning responses. Clients only
see the proxy, not the backends.

## Why do we need it?

- Hide backend topology from clients
- SSL termination at a single point
- Caching, compression, static file serving
- Request/response manipulation

## How does it work?

```
Client → Reverse Proxy → Backend Server(s)
         (single IP)     (hidden from client)
```

The proxy:

1. Accepts client connection
2. Applies transformations (headers, compression, auth)
3. Forwards to appropriate backend
4. Returns response to client

## Key decisions

| Decision            | Options                              | Trade-off                           |
|---------------------|--------------------------------------|-------------------------------------|
| Termination         | SSL at proxy vs passthrough          | Simplicity vs end-to-end encryption |
| Caching             | Proxy-level cache vs none            | Speed vs freshness                  |
| Header manipulation | Add X-Forwarded-For, strip internals | Observability vs info leakage       |

## How is it different from...

| vs            | Reverse Proxy                                   | Other                                       |
|---------------|-------------------------------------------------|---------------------------------------------|
| Forward proxy | Sits in front of servers (server-side)          | Sits in front of clients (client-side)      |
| Load balancer | May route to one backend, focuses on transforms | Distributes across many backends            |
| API gateway   | General proxying                                | API-specific (auth, rate limit, versioning) |
| CDN           | Single location                                 | Globally distributed edge caches            |

## Popular choices

| Tool         | Strengths                           |
|--------------|-------------------------------------|
| NGINX        | Most popular, fast, flexible config |
| Caddy        | Auto HTTPS, simple config           |
| Traefik      | Docker/K8s native, auto-discovery   |
| Envoy        | Modern, programmable, gRPC support  |
| Apache httpd | Legacy, mod_proxy                   |

## When to use / when not to use

✅ SSL termination, hiding backends, compression, header manipulation, simple routing
❌ When you need API-specific logic (use API gateway), when latency overhead matters for internal calls
