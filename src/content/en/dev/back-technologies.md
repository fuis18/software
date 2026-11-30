---
title: Back Technologies
subtitle: Communication methods between services
group: Backend
order: 11
summary: "How do services communicate, and when is each method the right one?"
---

## Synchronous APIs (Request-Response)

| Name        | Serialization | Type     | Main use                                                                   |
| ----------- | ------------- | -------- | -------------------------------------------------------------------------- |
| **REST**    | JSON, XML     | Resource | Default choice: public APIs, CRUD, maximum compatibility                   |
| **GraphQL** | JSON          | Query    | The client asks for exactly the fields it needs, avoiding over/under-fetching |
| **gRPC**    | Protobuf      | RPC      | Internal communication between microservices where performance matters     |

**How to choose:** REST by default unless there's a specific reason for something else. GraphQL when different clients (web, mobile) need different shapes of the same data. gRPC between your own internal services, not public-facing — the performance gain isn't worth the loss of readability for an external consumer.

## Asynchronous APIs (Message-Oriented)

| Name              | Type          | Main use             |
| ----------------- | ------------- | -------------------- |
| **RabbitMQ**      | Message Queue | Jobs, tasks, queues  |
| **Kafka**         | Event Stream  | Events, analytics    |
| **NATS**          | Pub/Sub       | Low latency          |
| **Redis Pub/Sub** | Pub/Sub       | Cache + messaging    |

**How to choose:** RabbitMQ for classic work queues (process something once, with retries). Kafka when event volume is high and several consumers need to read the same stream (analytics, event sourcing). NATS when the priority is minimum latency over delivery guarantees. Redis Pub/Sub when Redis is already the cache and adding new infrastructure just for simple messaging isn't justified.

## Job and workflow orchestration

Queues handle the transport of a message; orchestration handles the whole flow: steps that depend on each other, retries, waits, and state that survives across executions.

| Name        | Type                      | Main use                                                   |
| ----------- | ------------------------- | ---------------------------------------------------------- |
| **Inngest** | Workflow orchestration    | Durable event-driven functions, with steps, retries, and waits |

- **Inngest** is an orchestration platform for background tasks: functions are defined as steps (`step.run`) and the runtime persists state between them, so a retry resumes where it left off instead of repeating the whole flow.
- **When it fits:** when the work is a multi-step flow with dependencies, delays, or failure handling (an onboarding, a billing pipeline) and not just an isolated task in a queue.

## Webhooks

A **webhook** is an HTTP callback: the service that produces the event sends a request (usually `POST` with a JSON payload) to a URL the consumer exposed in advance, every time something happens. Unlike queues and streams, there is no intermediate infrastructure — producer and consumer talk directly over HTTP.

| Name        | Type          | Main use                                               |
| ----------- | ------------- | ------------------------------------------------------ |
| **Webhook** | HTTP callback | Notify a third party (Stripe, GitHub, Slack) without polling |

**How to choose:** webhooks when another service needs to learn about your events immediately (payments, deploys, messages) and you can tolerate retries from the producer. Unlike Kafka/RabbitMQ there's no queue to buffer spikes or guarantee acknowledgment, so the endpoint must be idempotent and the producer must retry failures.

## Real time

| Name                         | Protocol  | Functionality                                                                                                                                                                                  | Typical examples                                                                 |
| ---------------------------- | --------- | ------------------------------------------------------------------------------------------------------------------------------------------------------------------------------ | -------------------------------------------------------------------------------- |
| **WebSocket**                | WebSocket | Persistent full-duplex bidirectional channel over a single TCP connection: both parties exchange messages in real time with millisecond latency                                               | Chat, live market data, multiplayer games, collaborative editing                 |
| **Server-Sent Events (SSE)** | HTTP      | One-way server→client stream over plain HTTP: the client subscribes with a long-lived request and receives events as they arrive; simpler and more compatible than WebSocket                  | Notifications, live feeds, log streaming                                         |
| **Long Polling**             | HTTP      | Simulates real time: the client keeps the HTTP request open and the server responds as soon as there's new data, then the client reconnects immediately                                       | Last resort when WebSocket/SSE infrastructure can't be added                     |

**How to choose:** WebSocket when the client also needs to send data in real time (chat, games, collaboration). SSE when the flow is only server-to-client (notifications, log streaming) — simpler than WebSocket and works over plain HTTP. Long Polling as a last resort, when infrastructure for WebSocket/SSE can't be added.

### When it matters and what scaling requires

Real time is the core when millisecond latency and instant updates define the experience: WebSocket if the client also sends data, SSE if the flow is only server→client, Long Polling if infrastructure can't be added. When scaling, long-lived connections are spread across servers and need a Pub/Sub that relays each event to the server holding the recipient, shared session state, and asynchronous persistence to avoid blocking network threads.
