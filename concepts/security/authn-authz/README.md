# Authentication & Authorization (AuthN & AuthZ)

## What is it?

- **Authentication (AuthN)**: Verifying *who* you are (identity)
- **Authorization (AuthZ)**: Determining *what* you can do (permissions)

## Why do we need it?

- Protect resources from unauthorized access
- Audit who did what
- Enforce least-privilege access
- Compliance requirements

## How does it work?

```
Request → AuthN (who are you?) → AuthZ (can you do this?) → Resource
              ↓ fail                    ↓ fail
           401 Unauthorized          403 Forbidden
```

### Authentication methods

| Method             | How                         | Use case                    |
|--------------------|-----------------------------|-----------------------------|
| API key            | Static token in header      | Service-to-service, simple  |
| JWT (Bearer token) | Signed token with claims    | Stateless, microservices    |
| Session cookie     | Server-side session ID      | Traditional web apps        |
| mTLS               | Client certificate          | Service mesh, high security |
| OAuth 2.0          | Delegated access via tokens | Third-party access          |

### Authorization models

| Model                      | How                                                | Best for                   |
|----------------------------|----------------------------------------------------|----------------------------|
| RBAC (Role-Based)          | User → Role → Permissions                          | Most applications          |
| ABAC (Attribute-Based)     | Policies based on attributes (user, resource, env) | Complex, dynamic rules     |
| ReBAC (Relationship-Based) | Permissions based on relationships (owner, member) | Social, collaborative apps |
| ACL (Access Control List)  | Per-resource permission list                       | File systems, simple cases |

## Key decisions

| Decision               | Options                                    | Trade-off                     |
|------------------------|--------------------------------------------|-------------------------------|
| Token type             | JWT (stateless) vs opaque (stateful)       | Scalability vs revocation     |
| AuthZ location         | Gateway vs service vs sidecar              | Centralization vs granularity |
| Permission granularity | Coarse (admin/user) vs fine (per-resource) | Simplicity vs precision       |
| Token lifetime         | Short (15min) vs long (days)               | Security vs UX                |

## How is it different from...

| vs            | AuthN/AuthZ                | Other                           |
|---------------|----------------------------|---------------------------------|
| Rate limiting | Identity + permissions     | Traffic control                 |
| Encryption    | Access control             | Data protection in transit/rest |
| WAF           | Application-level identity | Network-level threat blocking   |

## Popular choices

| Tool                    | Type                             |
|-------------------------|----------------------------------|
| Keycloak                | Open-source IdP (AuthN + AuthZ)  |
| Auth0 / Okta            | Managed identity platform        |
| AWS Cognito             | Managed, AWS-integrated          |
| OPA (Open Policy Agent) | Policy engine (AuthZ)            |
| Casbin                  | Library-based AuthZ (RBAC/ABAC)  |
| SpiceDB                 | Google Zanzibar-inspired (ReBAC) |

## When to use / when not to use

✅ Every production system needs both AuthN and AuthZ
❌ Internal dev tools behind VPN (may simplify AuthZ), public read-only APIs (may skip AuthN)
