# CDN (Content Delivery Network)

## What is it?

A geographically distributed network of proxy servers that cache content closer to end users.

## Why do we need it?

- Reduce latency (serve from nearest edge)
- Offload origin server traffic
- Handle traffic spikes
- DDoS absorption

## How does it work?

```
User → Edge PoP (cache hit?) → Origin Server
              ↓ yes
         Serve cached content
```

- **Pull-based (lazy)**: Edge fetches from origin on first request, caches with TTL
- **Push-based (proactive)**: Origin pushes content to edges ahead of time

## Key decisions

| Decision     | Options                                 | Trade-off                |
|--------------|-----------------------------------------|--------------------------|
| Pull vs Push | Pull = simpler, Push = faster first-hit | Storage cost vs latency  |
| TTL strategy | Short = fresh, Long = fast              | Freshness vs hit ratio   |
| Cache key    | URL, headers, cookies                   | Hit ratio vs correctness |
| Invalidation | TTL expiry, purge API, versioned URLs   | Complexity vs staleness  |

## How is it different from...

| vs                | CDN                 | Other             |
|-------------------|---------------------|-------------------|
| Reverse proxy     | Global, multi-PoP   | Single location   |
| Browser cache     | Shared across users | Per-user          |
| Application cache | Edge/network layer  | Application layer |

## Popular choices

| Provider   | Strengths                              |
|------------|----------------------------------------|
| CloudFront | AWS integration, Lambda@Edge           |
| Cloudflare | DDoS + CDN + DNS bundle, Workers       |
| Akamai     | Largest network, enterprise            |
| Fastly     | Real-time purge, VCL/Wasm edge compute |

## When to use / when not to use

✅ Static assets, media, public API responses, global audience
❌ Highly personalized content, real-time data, small/local user base
