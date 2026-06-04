# OAuth 2.0 & OpenID Connect (OIDC)

## What is it?

- **OAuth 2.0**: Authorization framework — grants third-party apps limited access to resources without sharing
  credentials
- **OIDC**: Identity layer on top of OAuth 2.0 — adds authentication (who is the user)

## Why do we need it?

- "Login with Google/GitHub" without handling passwords
- Grant third-party apps limited access (scopes)
- Standardized token-based auth across services
- Single Sign-On (SSO)

## How does it work?

### OAuth 2.0 roles

| Role                 | Description                           |
|----------------------|---------------------------------------|
| Resource Owner       | User who owns the data                |
| Client               | App requesting access                 |
| Authorization Server | Issues tokens (e.g., Keycloak, Auth0) |
| Resource Server      | API that accepts tokens               |

### Authorization Code Flow (most common)

```
User → Client → Auth Server (/authorize) → User login → Auth code → Client
Client → Auth Server (/token) + code + client_secret → Access token + Refresh token
Client → Resource Server + Access token → Protected resource
```

### Grant types

| Grant                     | Use case                     | Security                   |
|---------------------------|------------------------------|----------------------------|
| Authorization Code + PKCE | Web apps, mobile, SPA        | High (recommended for all) |
| Client Credentials        | Service-to-service (no user) | High                       |
| Device Code               | TV, CLI, IoT (no browser)    | Medium                     |
| ~~Implicit~~              | Deprecated (was for SPA)     | Low                        |
| ~~Password~~              | Deprecated                   | Low                        |

### OIDC adds

| Concept           | Purpose                            |
|-------------------|------------------------------------|
| ID Token (JWT)    | Contains user identity claims      |
| UserInfo endpoint | Fetch additional user profile      |
| Standard scopes   | `openid`, `profile`, `email`       |
| Discovery         | `.well-known/openid-configuration` |

## Key decisions

| Decision            | Options                        | Trade-off                     |
|---------------------|--------------------------------|-------------------------------|
| Token format        | JWT (self-contained) vs opaque | Stateless vs revocable        |
| Token storage (SPA) | HttpOnly cookie vs memory      | Security vs complexity        |
| Refresh strategy    | Refresh token vs silent auth   | UX vs security                |
| Scope granularity   | Broad vs fine-grained          | Simplicity vs least-privilege |

## How is it different from...

| vs              | OAuth/OIDC                         | Other                       |
|-----------------|------------------------------------|-----------------------------|
| SAML            | Modern, JSON/REST, mobile-friendly | XML, enterprise SSO, legacy |
| API keys        | Delegated, scoped, expiring        | Static, all-or-nothing      |
| Session cookies | Stateless, cross-domain            | Stateful, same-domain       |
| mTLS            | User-facing identity               | Machine identity            |

## Popular choices

| Provider               | Type                   |
|------------------------|------------------------|
| Keycloak               | Open-source IdP        |
| Auth0                  | Managed                |
| Okta                   | Enterprise managed     |
| AWS Cognito            | AWS-managed            |
| Google/GitHub/Azure AD | Social/enterprise IdPs |

## When to use / when not to use

✅ User-facing apps, third-party integrations, SSO, mobile apps, SPAs
❌ Pure service-to-service (mTLS or API keys may suffice), internal tools with simple needs
