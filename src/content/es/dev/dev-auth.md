---
title: Dev Auth
subtitle: Identidad y autenticación, transversal a backend y frontend
group: Librerías
order: 16
summary: "¿Cómo dar un solo login a varias apps y decidir qué puede hacer cada usuario?"
---

## 1. Identity Provider (IdP)

SSO es un _objetivo_ (un solo login da acceso a varias apps). Se consigue mediante un IdP central.

| Para lograr SSO necesitas          | Un IdP. ¿Cuál?                                                              |
| ---------------------------------- | --------------------------------------------------------------------------- |
| **Keycloak** (self-hosted)         | Cuando quieres control total del login                                      |
| **IdP gestionado** (Auth0, Clerk…) | Cuando prefieres no operar la infraestructura de identidad y pagar por ello |

## 2. Protocolos

| Necesito…                                            | Protocolo                 |
| ---------------------------------------------------- | ------------------------- |
| Autenticar usuarios (saber quién es)                 | **OpenID Connect (OIDC)** |
| Solo autorizar acceso a APIs (saber qué puede hacer) | **OAuth 2.0** puro        |

## 3. Tokens y sesión

| Mecanismo           | Cuándo usarlo                                                                               |
| ------------------- | ------------------------------------------------------------------------------------------- |
| **Session cookie**  | Apps monolíticas donde quieres revocar sesiones al instante y aceptas estado en el servidor |
| **JWT (stateless)** | APIs distribuidas y microservicios donde quieres verificar sin consultar sesiones           |

En combinación con cualquiera de los dos:

| Pieza             | Papel                                                                                  |
| ----------------- | -------------------------------------------------------------------------------------- |
| **Access token**  | Viaja en cada petición a la API; vida corta para limitar el daño si se filtra          |
| **Refresh token** | Renueva el access token sin re-login; vida larga, guardado seguro (httpOnly, rotación) |

## 4. Expiración y persistencia

| Estrategia                  | Cuándo usarla                                                                                    |
| --------------------------- | ------------------------------------------------------------------------------------------------ |
| **Permanent / Remember me** | Herramientas donde re-loguearse a diario molesta; aceptas mayor ventana de riesgo                |
| **Sliding expiration**      | Opción por defecto en apps de consumo: la actividad extiende la sesión, la inactividad la cierra |
| **Stateless / Per-request** | Servidor-a-servidor y APIs de alta seguridad: token corto que expira sin renovación automática   |

## 5. Webhooks

Los webhooks salientes notifican cambios a sistemas externos; los entrantes exigen verificar la firma (HMAC) y procesar de forma idempotente. El mecanismo está en [back-technologies](../back-technologies/).

## 6. Herramientas

- **Auth.js** - login y sesiones OIDC/OAuth del lado frontend
