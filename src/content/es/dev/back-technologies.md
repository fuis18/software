---
title: Back Technologies
subtitle: Formas de comunicación entre servicios
group: Backend
order: 11
summary: "¿Cómo se comunican los servicios y cuándo conviene cada forma?"
---

## APIs síncronas (Request-Response)

| Name        | Serialización | Tipo     | Uso Principal                                                                  |
| ----------- | ------------- | -------- | ------------------------------------------------------------------------------ |
| **REST**    | JSON, XML     | Resource | Opción por defecto: APIs públicas, CRUD, máxima compatibilidad                 |
| **GraphQL** | JSON          | Query    | El cliente pide exactamente los campos que necesita, evita over/under-fetching |
| **gRPC**    | Protobuf      | RPC      | Comunicación interna entre microservicios donde importa la performance         |

**Cómo elegir:** REST por defecto si no hay una razón específica para otra cosa. GraphQL cuando distintos clientes (web, mobile) necesitan formas distintas de los mismos datos. gRPC entre servicios internos propios, no de cara al público — la ganancia de performance no vale la pérdida de legibilidad para un consumidor externo.

## APIs asíncronas (Message-Oriented)

| Name              | Tipo          | Uso Principal       |
| ----------------- | ------------- | ------------------- |
| **RabbitMQ**      | Message Queue | Jobs, tareas, colas |
| **Kafka**         | Event Stream  | Eventos, analytics  |
| **NATS**          | Pub/Sub       | Baja latencia       |
| **Redis Pub/Sub** | Pub/Sub       | Cache + mensajería  |

**Cómo elegir:** RabbitMQ para colas de trabajo clásicas (procesar algo una vez, con reintentos). Kafka cuando el volumen de eventos es alto y varios consumidores necesitan leer el mismo stream (analytics, event sourcing). NATS cuando la prioridad es latencia mínima por sobre garantías de entrega. Redis Pub/Sub cuando ya hay Redis como cache y no se justifica sumar infraestructura nueva solo para mensajería simple.

## Orquestación de jobs y workflows

Las colas resuelven el transporte de un mensaje; la orquestación resuelve el flujo completo: pasos que dependen unos de otros, reintentos, esperas y estado que sobrevive entre ejecuciones.

| Name        | Tipo                      | Uso principal                                                  |
| ----------- | ------------------------- | -------------------------------------------------------------- |
| **Inngest** | Orquestación de workflows | Funciones durables por evento, con pasos, reintentos y esperas |

- **Inngest** es una plataforma de orquestación para tareas en background: las funciones se definen como pasos (`step.run`) y el runtime persiste el estado entre ellos, así un reintento retoma donde quedó en vez de repetir todo el flujo.
- **Cuándo conviene:** cuando el trabajo es un flujo de varios pasos con dependencias, delays o manejo de fallos (un onboarding, un pipeline de facturación) y no solo una tarea aislada en una cola.

## Webhooks

Un **webhook** es un callback por HTTP: el servicio que produce el evento le hace una request (normalmente `POST` con un payload JSON) a una URL que el consumidor expuso de antemano, cada vez que algo ocurre. A diferencia de las colas y los streams, no hay infraestructura intermedia — el productor y el consumidor se hablan por HTTP directo.

| Name        | Tipo          | Uso principal                                              |
| ----------- | ------------- | ---------------------------------------------------------- |
| **Webhook** | HTTP callback | Notificar a un tercero (Stripe, GitHub, Slack) sin polling |

**Cómo elegir:** webhooks cuando otro servicio necesita enterarse de tus eventos en el momento (pagos, deploys, mensajes) y podés tolerar reintentos por parte del productor. A diferencia de Kafka/RabbitMQ no hay cola que amortigüe picos ni acuse de recibo garantizado, así que el endpoint debe ser idempotente y el productor debe reintentar los fallos.

## Tiempo real

| Name                         | Protocolo | Funcionalidad                                                                                                                                                                                  | Ejemplos típicos                                                               |
| ---------------------------- | --------- | ---------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- | ------------------------------------------------------------------------------ |
| **WebSocket**                | WebSocket | Canal bidireccional full-duplex persistente sobre una única conexión TCP: ambas partes intercambian mensajes en tiempo real con latencia de milisegundos                                       | Chat, datos de mercado en vivo, videojuegos multijugador, edición colaborativa |
| **Server-Sent Events (SSE)** | HTTP      | Flujo unidireccional server→client sobre HTTP normal: el cliente se suscribe con una request de larga duración y recibe los eventos a medida que llegan; más simple y compatible que WebSocket | Notificaciones, feeds en vivo, streaming de logs                               |
| **Long Polling**             | HTTP      | Simula el tiempo real: el cliente mantiene la request HTTP abierta y el servidor responde apenas hay datos nuevos, luego el cliente se reconecta de inmediato                                  | Último recurso cuando no se puede sumar infraestructura WebSocket/SSE          |

**Cómo elegir:** WebSocket cuando el cliente también necesita enviar datos en tiempo real (chat, juegos, colaboración). SSE cuando el flujo es solo del servidor hacia el cliente (notificaciones, streaming de logs) — más simple que WebSocket y funciona sobre HTTP normal. Long Polling como último recurso, cuando no se puede sumar infraestructura para WebSocket/SSE.

### Cuándo importa y qué exige escalar

El tiempo real es el núcleo cuando la latencia de milisegundos y las actualizaciones instantáneas definen la experiencia: WebSocket si el cliente también envía datos, SSE si el flujo es solo servidor→cliente, Long Polling si no se puede sumar infraestructura. Al escalar, las conexiones largas se reparten entre servidores y necesitan un Pub/Sub que retransmita cada evento al servidor que tiene al destinatario, estado de sesión compartido y persistencia asíncrona para no bloquear los hilos de red.
