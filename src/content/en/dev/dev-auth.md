---
title: Dev Auth
subtitle: Identity and authentication, across backend and frontend
group: Universal Library
order: 16
summary: "How to give several apps a single login and decide what each user can do?"
---

## 1. Identity Provider (IdP)

SSO is a _goal_ (one login grants access to several apps). It's achieved through a central IdP.

| To achieve SSO you need        | Which IdP?                                                                  |
| ------------------------------ | --------------------------------------------------------------------------- |
| **Keycloak** (self-hosted)     | When you want full control of the login                                     |
| **Managed IdP** (Auth0, Clerk…) | When you'd rather not operate the identity infrastructure and pay for it    |

## 2. Protocols

| I need to…                                           | Protocol                  |
| ---------------------------------------------------- | ------------------------- |
| Authenticate users (know who they are)               | **OpenID Connect (OIDC)** |
| Only authorize access to APIs (know what they can do) | Plain **OAuth 2.0**       |

## 3. Tokens and session

| Mechanism           | When to use it                                                                              |
| ------------------- | ------------------------------------------------------------------------------------------ |
| **Session cookie**  | Monolithic apps where you want to revoke sessions instantly and accept server-side state    |
| **JWT (stateless)** | Distributed APIs and microservices where you want to verify without looking up sessions     |

Combined with either of the two:

| Piece             | Role                                                                                     |
| ----------------- | ---------------------------------------------------------------------------------------- |
| **Access token**  | Sent with every request to the API; short-lived to limit the damage if it leaks          |
| **Refresh token** | Renews the access token without re-login; long-lived, stored securely (httpOnly, rotation) |

## 4. Expiration and persistence

| Strategy                    | When to use it                                                                                     |
| --------------------------- | -------------------------------------------------------------------------------------------------- |
| **Permanent / Remember me** | Tools where re-logging in daily is annoying; you accept a larger risk window                       |
| **Sliding expiration**      | Default in consumer apps: activity extends the session, inactivity ends it                         |
| **Stateless / Per-request** | Server-to-server and high-security APIs: short token that expires without automatic renewal        |

## 5. Webhooks

Outbound webhooks notify external systems of changes; inbound ones require signature verification (HMAC) and idempotent processing. The mechanism is covered in [back-technologies](../back-technologies/).

## 6. Tools

- **Auth.js** — frontend-side OIDC/OAuth login and sessions.
