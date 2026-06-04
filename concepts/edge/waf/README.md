# WAF (Web Application Firewall)

## What is it?

A firewall that filters, monitors, and blocks HTTP/HTTPS traffic to/from a web application based on a set of rules.

## Why do we need it?

- Block OWASP Top 10 attacks (SQLi, XSS, CSRF)
- Virtual patching before code fixes
- Bot mitigation
- Compliance requirements (PCI-DSS)

## How does it work?

```
Client → WAF (inspect request) → Application
              ↓ rule match
         Block / Rate limit / Challenge
```

- **Negative model**: Block known-bad patterns (signatures)
- **Positive model**: Allow only known-good patterns (allowlist)
- **Anomaly scoring**: Accumulate risk score, block above threshold

## Key decisions

| Decision                | Options                                 | Trade-off                   |
|-------------------------|-----------------------------------------|-----------------------------|
| Managed vs custom rules | Managed = less effort, Custom = precise | False positives vs coverage |
| Inline vs out-of-band   | Inline = blocks, OOB = monitors         | Latency vs protection       |
| Placement               | Edge (CDN) vs origin                    | Coverage vs context         |

## How is it different from...

| vs               | WAF                      | Other                             |
|------------------|--------------------------|-----------------------------------|
| Network firewall | L7 (HTTP), content-aware | L3/L4, IP/port-based              |
| API gateway      | Security-focused rules   | Routing + auth + transforms       |
| IDS/IPS          | Prevents at HTTP layer   | Detects/prevents at network layer |

## Popular choices

| Provider       | Strengths                                 |
|----------------|-------------------------------------------|
| AWS WAF        | CloudFront/ALB integration, managed rules |
| Cloudflare WAF | Easy setup, bundled with CDN              |
| ModSecurity    | Open-source, OWASP CRS                    |
| Imperva        | Enterprise, bot management                |

## When to use / when not to use

✅ Public-facing web apps, APIs, compliance requirements
❌ Internal-only services (use network policies instead), non-HTTP protocols
