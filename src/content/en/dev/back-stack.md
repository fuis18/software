---
title: Back Stack
subtitle: A framework per use case, not one for everything
group: Backend
order: 10
summary: "Which backend framework to choose based on latency, team, and API type?"
---

| Stack         | Strength                                                          | Choose it when...                                                              |
| ------------- | ----------------------------------------------------------------- | ------------------------------------------------------------------------------ |
| **Drogon**    | Maximum throughput, minimal memory footprint                      | Microsecond latencies (trading, network infrastructure) and you know C++       |
| **Actix-web** | Fastest in Rust, mature and production-proven                     | 24/7 high-availability systems: payments, game servers, trading                |
| **Go**        | Cheap concurrency built into the language, production-ready stdlib | High-throughput APIs with a small team; goroutines replace the framework       |
| **Axum**      | Ergonomics, strong typing, and the Tower ecosystem                | Internal microservices, API gateways, job queue workers                        |
| **Fastify**   | Best performance/DX balance in Node.js, schemas and typing        | BFFs, public APIs, lots of CRUD in JS/TS teams                                 |

## By use case

| If you need...                            | Start with                              | Alternative                   |
| ----------------------------------------- | --------------------------------------- | ----------------------------- |
| Maximum performance, 24/7 uptime          | **Drogon** (C++) / **Actix-web** (Rust) | Axum                          |
| Internal microservices                    | **Axum** (Rust)                         | Fastify, Hono                 |
| High-throughput APIs without friction     | **Go (net/http)**                       | Gin, Echo, Fiber              |
| REST API in a JS/TS team                  | **Fastify**                             | Hono (Node), Express (legacy) |
| Enterprise / corporate backend            | **Spring Boot**                         | ASP.NET Core (C#)             |
| Rapid prototyping / MVP                   | **Express**                             | Django, Laravel               |
| Serving ML/AI models                      | **FastAPI**                             | Node + ONNX/Transformers      |
| CRUD + admin panel                        | **Django**                              | Laravel, Spring Boot          |
| Serverless / edge                         | **Hono** (Workers/Deno/Bun)             | Oak, Fresh                    |
| Web portal, e-commerce, SaaS monolith     | **Laravel**                             | Django                        |
| Maximum speed with modern DX in JS        | **Bun** (runtime)                       | Deno                          |

## When does RPS matter?

Plaintext figures are a theoretical ceiling: they compare languages and frameworks, not an API backed by a database. The learning curve usually moves in the opposite direction to performance.

| Framework         | Language | Approx. RPS | Curve     |
| ----------------- | -------- | ----------- | --------- |
| **Drogon**        | C++      | ~1M+        | Difficult |
| **Actix-web**     | Rust     | ~700k       | Difficult |
| **Go (net/http)** | Go       | ~500k       | Easy      |
| **Axum**          | Rust     | ~280k       | Difficult |
| **Bun.serve**     | Bun      | ~200k       | Easy      |
| **Deno.serve**    | Deno     | ~90k        | Easy      |
| **Fastify**       | Node.js  | ~80k        | Easy      |
| **Oak**           | Node.js  | ~80k        | Easy      |
| **Spring Boot**   | Java     | ~50k        | Difficult |
| **Express**       | Node.js  | ~35k        | Very easy |
| **FastAPI**       | Python   | ~30k        | Easy      |
| **Fresh**         | Deno     | ~30k        | Easy      |
| **Django**        | Python   | ~15k        | Medium    |
| **Laravel**       | PHP      | ~15k        | Easy      |

With serialization and a simulated database (Sharkbench), the order changes: Axum ~26,670 RPS / 1.2 ms / 16.5 MB, ASP.NET Core ~17,041 / 1.5 ms / 101.8 MB, and Express ~15,270 / 2.0 ms / 228.4 MB; Drogon, Spring Boot, and Gin drop. In database-backed CRUD, the bottleneck is usually the database and the data model, not the framework.

Sources: https://www.techempower.com/benchmarks/ · https://sharkbench.dev/web/cpp-drogon

### Realistic load — Sharkbench

Endpoints with serialization work and a simulated database.

| Framework                  | RPS    | Avg. latency | RAM       |
| -------------------------- | ------ | ------------ | --------- |
| **Axum** (Rust)            | 26,670 | 1.2 ms       | 16.5 MB   |
| **ASP.NET Core** (C#)      | 17,041 | 1.5 ms       | 101.8 MB  |
| **Express** (Node.js)      | 15,270 | 2.0 ms       | 228.4 MB  |
| **Drogon** (C++)           | 6,029  | 4.3 ms       | 18.9 MB   |
| **Spring Boot MVC** (Java) | 2,962  | 1.6 ms       | 286.4 MB  |
| **Gin** (Go)               | 1,640  | 3.4 ms       | 23.1 MB   |

### By language (derived from TechEmpower)

A language's RPS is that of its reference framework, same source as the synthetic table above:

| Language / Runtime | Approx. RPS (reference)  | Learning curve |
| ------------------ | ------------------------ | -------------- |
| **C++**            | ~1M+ (Drogon)            | Difficult      |
| **Rust**           | ~700k (Actix-web)        | Difficult      |
| **Go**             | ~500k (net/http)         | Easy           |
| **C# (.NET)**      | ~400k (ASP.NET Core)     | Medium         |
| **Bun**            | ~200k (Bun.serve / Hono) | Easy           |
| **Deno**           | ~90k (Deno.serve / Hono) | Easy           |
| **Node.js**        | ~80k (Fastify)           | Easy           |
| **Java (JVM)**     | ~50k (Spring Boot)       | Difficult      |
| **Python**         | ~30k (FastAPI)           | Easy           |
| **PHP**            | ~15k (Laravel)           | Easy           |

## Serverless and edge functions

Run code without managing servers, with instances that start and die on demand. It solves three classic backend problems:

- **Scale to zero:** with no traffic, you pay nothing. Ideal for intermittent traffic, low-usage APIs, cron jobs, and webhooks.
- **Global deployment:** code runs at hundreds of points of presence, milliseconds from the end user, without replicating infrastructure per region.
- **No ops:** it scales automatically to spikes (from 10 to millions of requests), with no capacity management, connection pools, or autoscaling groups.

The price to pay is the **cold start**: the first request after a period of inactivity waits for the platform to create the instance. The execution model is what matters here: containers (Lambda) take hundreds of milliseconds; V8 isolates (Cloudflare Workers) start in milliseconds or less.

| Runtime                | Cold start                    | Warm P95     | Warm P99 | Approx. RAM     | Notes                                                                                                        |
| ---------------------- | ----------------------------- | ------------ | -------- | --------------- | ------------------------------------------------------------------------------------------------------------ |
| **Cloudflare Workers** | <1–5 ms                       | ~9 ms        | n/a      | <5–10 MB        | No perceptible cold starts (V8 isolates, 14 kB core); ~45k req/s simulated                                   |
| **Bun**                | ~90–200 ms                    | ~8 ms (p50)  | ~27 ms   | ~30–50 MB base  | ~42k req/s; the best warm latency in the JS ecosystem                                                        |
| **Deno**               | ~50–120 ms                    | n/a          | n/a      | n/a             | The fastest cold start outside the edge: 71% faster than Bun and 77% faster than Node on VM                  |
| **Node.js**            | 80–200 ms up to 800 ms–2 s    | ~12 ms (p50) | ~41 ms   | ~40–100 MB base | ~29–30k req/s; the cold start is the runtime's fault, not Hono's                                             |

**When to choose this model:** intermittent or unpredictable traffic, geographically distributed audience, lightweight APIs without long-lived persistent connections. **When to avoid it:** heavy long-running WebSocket connections, databases with restrictive pooling (although Workers offers Durable Objects and Hyperdrive to mitigate it), and sustained compute-intensive workloads — the per-request CPU limit and cost per invocation will catch up with you.

Rule of thumb: for intermittent traffic or edge, Workers is the only runtime where the cold start stops mattering. On a dedicated server, Bun gives the best warm latency and Node comes last — although at ~100 req/s APIs the difference is barely noticeable.

**Sources for the runtime comparison:**

- Cold-start benchmark for AWS Lambda by runtime (Deno): https://deno.com/blog/aws-lambda-coldstart-benchmarks
- Edge framework comparison (Kanopy Labs): https://kanopylabs.com/blog/deno-fresh-vs-hono-vs-nitro-edge
- Official Hono benchmarks (Workers/Bun/Deno/Node): https://hono.dev/docs/concepts/benchmarks
