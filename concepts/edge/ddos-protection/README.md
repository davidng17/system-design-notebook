# DDoS Protection

## What is it?

Mechanisms to detect and mitigate Distributed Denial of Service attacks that aim to overwhelm your infrastructure with
traffic.

## Why do we need it?

- Maintain availability during attacks
- Protect revenue and reputation
- Attacks are cheap to launch, expensive to absorb

## How does it work?

```
Attack traffic → Scrubbing center / Edge PoP → Clean traffic → Origin
```

### Attack layers

| Layer            | Examples                     | Mitigation                                    |
|------------------|------------------------------|-----------------------------------------------|
| L3/L4 (Network)  | SYN flood, UDP amplification | Traffic scrubbing, blackholing, rate limiting |
| L7 (Application) | HTTP flood, slowloris        | WAF rules, rate limiting, CAPTCHA             |

## Key decisions

| Decision                  | Options                                     | Trade-off                |
|---------------------------|---------------------------------------------|--------------------------|
| Always-on vs on-demand    | Always-on = no ramp-up, On-demand = cheaper | Cost vs response time    |
| Scrubbing center vs edge  | Scrubbing = dedicated, Edge = distributed   | Capacity vs latency      |
| Auto vs manual mitigation | Auto = fast, Manual = precise               | False positives vs speed |

## How is it different from...

| vs            | DDoS Protection               | Other                        |
|---------------|-------------------------------|------------------------------|
| WAF           | Volumetric + protocol attacks | Application-layer rules      |
| Rate limiting | Absorbs massive volume        | Per-client throttling        |
| CDN           | Purpose-built for attacks     | Caching with some absorption |

## Popular choices

| Provider                       | Strengths                                   |
|--------------------------------|---------------------------------------------|
| AWS Shield (Standard/Advanced) | Free L3/L4 with AWS, Advanced adds L7 + DRT |
| Cloudflare                     | Unmetered mitigation, global anycast        |
| Akamai Prolexic                | Dedicated scrubbing, SLA-backed             |
| GCP Cloud Armor                | GCP integration, adaptive protection        |

## When to use / when not to use

✅ Any public-facing service, high-value targets, SLA requirements
❌ Internal-only services behind VPN/private network
