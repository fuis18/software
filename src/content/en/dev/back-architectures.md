---
title: Back Architectures
subtitle: How the backend is organized
group: Backend
order: 9
summary: "Which system pattern and code style keep a backend changeable without rewriting it?"
---

## System patterns

| Pattern            | When it fits                                                       | Cost                                                  |
| ------------------ | ------------------------------------------------------------------ | ----------------------------------------------------- |
| **Monolith**       | Starting point: MVPs, internal systems, small teams                 | A single deploy: scaling one part scales everything   |
| **SOA**            | Integration between corporate systems with formal contracts        | Rigid contracts and an integration bus                |
| **Microservices**  | Large platforms, distributed teams, independent deploys            | Observability and orchestration of communication      |
| **Event-Driven**   | High concurrency, real time, IoT, fintech                           | Eventual consistency and harder debugging             |
| **Serverless**     | Intermittent traffic, lightweight APIs, edge                        | Cold starts and a per-request CPU limit               |
| **Layered / MVC**  | Traditional web, structured APIs, enterprise systems                | Changing one layer forces a review of its neighbors   |

### How to decide

- **Monolith → microservices** — extract when team size, deploy speed, or scale justify the complexity; not before.
- **SOA vs. microservices** — SOA are reusable corporate units with formal contracts; microservices are small, autonomous business units. Observability and the service mesh are covered in [back-technologies](../back-technologies/) and [ops-sdn](../../ops/ops-sdn/).
- **Event-Driven** — decouples producers from consumers; the foundation of the asynchronous messaging in [back-technologies](../back-technologies/).
- **Serverless** — the platforms that host it are covered in [ops-cloud](../../ops/ops-cloud/).

A system can combine them: a public API with layers, an internal event-driven flow, and serverless functions for one-off tasks. Whatever you decide is worth writing down in an ADR in [dev-planning](../dev-planning/).

## Internal layers

Inside a service, the recurring layout is `handler → service → repository`: the handler translates the request, the service applies the business rules, and the repository talks to the database. Separating presentation, logic, and data is what lets you change one without rewriting the others.

## Code styles

| Style                  | Allows                                                           | When                                                       |
| ---------------------- | ---------------------------------------------------------------- | ---------------------------------------------------------- |
| **Clean Architecture** | Swap infrastructure without touching the business rules          | Complex domain with many external dependencies             |
| **Hexagonal**          | Replace adapters (DB, queue, API) without touching the domain    | Services with several inputs and outputs                   |
| **Onion**              | Keep the domain at the center and dependencies pointing inward   | Teams that want a simple dependency rule                   |
| **DDD**                | Model the business in its own language                           | Rich business rules and a shared vocabulary                |

MVC is covered by the **Layered / MVC** row in the system patterns; it isn't repeated here.

## Data patterns

| Pattern                        | What it solves                                          | When to adopt it                                                              |
| ------------------------------ | ------------------------------------------------------- | ----------------------------------------------------------------------------- |
| **Data Mesh**                  | Decentralize data ownership by domain                   | 5+ independent teams and the central team is a bottleneck                     |
| **Data Fabric**                | Automated metadata-driven integration                   | Manual integration between sources is the bottleneck                          |
| **Centralized semantic layer** | One source-of-truth definition per metric                | Marketing, finance, and ops define "revenue" differently                      |
| **MCP for data**               | Agents that query the pipeline without custom APIs      | Agents need warehouse data without hand-written endpoints                     |

The mesh changes the organization (domains own their data); the fabric changes the infrastructure (the platform integrates, guided by metadata). They often show up together. The technical pieces are covered in [ops-modern-data-stack](../../ops/ops-modern-data-stack/) and the protocol for agents in [ai-mcp](../../ai/ai-mcp/).

## Resources

- Awesome Software and Architecture Design Patterns — https://awesome-architecture.com/
