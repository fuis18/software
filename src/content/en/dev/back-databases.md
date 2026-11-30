---
title: Back Databases
subtitle: Databases and when to use each one
group: Backend
order: 12
summary: "Which database to choose based on consistency, queries, and scale?"
---

## SQL (relational)

- **ACID (SQL)** — the whole transaction or nothing, always valid data, concurrent operations that don't interfere, confirmed = survives crashes.

- **SQLite** — Embedded: the entire database is a local file, with no server.
- **PostgreSQL** — Object-relational server, extensions for everything (PostGIS, pgvector), JSONB.
- **MariaDB** — Open-source (GPL) fork of MySQL, drop-in compatible, with Galera multi-primary.

| Feature                 | SQLite                               | PostgreSQL                            | MariaDB                    |
| ----------------------- | ------------------------------------ | ------------------------------------- | -------------------------- |
| **Main use**            | Mobile, desktop, edge, local-first   | Web with structured data (default)    | Multi-region SaaS          |
| **ACID**                | ✅ Yes                               | ✅ Yes                                | ✅ Yes (InnoDB)            |
| **JOINs**               | ✅ Yes                               | ✅ Yes                                | ✅ Yes                     |
| **Scalability**         | ❌ Local                             | ⚠️ Vertical                           | ⚠️ Vertical + Galera       |
| **Reads/s**             | ⚡⚡⚡ Ultra                          | ⚡⚡ Fast                              | ⚡⚡ Fast                   |
| **Writes/s**            | ⚡⚡ Fast                             | ⚡⚡ Fast                              | ⚡⚡⚡ Ultra                |
| **Flexible schema**     | ❌ No                                | ⚠️ JSONB                              | ⚠️ JSON                    |
| **High availability**   | ❌ No                                | ⚠️ Replica                            | ✅ Galera (multi-primary)  |

## NoSQL

- **BASE (NoSQL)** — always responds (even if the data is stale), the state is temporary (TTL, converging replicas), and with no new writes all replicas converge — eventually. The trade-off: strong consistency ↔ availability and partition tolerance (CAP).

- **Documents** (MongoDB) — JSON with no fixed schema; read the whole aggregate in one call. JOINs only via `$lookup`.
- **Key-value** (Redis) — Key → value in memory, sub-millisecond reads; queries by key only.
- **Wide-column** (Cassandra) — Tables partitioned by key; all nodes accept writes. Queries tied to the partition key. Analytical columnar engines (ClickHouse, Redshift) are covered in [ops-data-modeling](../../ops/ops-data-modeling/).
- **Graph** (Neo4j) — First-class nodes and relationships (Cypher); traverse relationships without chained JOINs. Special case: it's ACID — its NoSQL nature is in the model, not the contract.
- **Vector** (Qdrant) — Embeddings, similarity search (cosine); sometimes just pgvector on PostgreSQL.

| Feature               | MongoDB                   | Cassandra              | Redis                  | Neo4j                                 | Qdrant                  |
| --------------------- | ------------------------- | ---------------------- | ---------------------- | ------------------------------------- | ----------------------- |
| **Main use**          | Catalogs, CMS, REST APIs  | IoT, time-series, logs | Caches, sessions, queues | Social networks, fraud, recommendations | RAG, semantic search   |
| **BASE**              | ⚠️ Eventual (default)     | ✅ Native              | ⚠️ Eventual (replicas) | ❌ It's ACID                           | ⚠️ Eventual             |
| **JOINs**             | ⚠️ $lookup                | ❌ No                  | ❌ No                  | ✅ Native                             | ❌ No                   |
| **Scalability**       | ✅ Horizontal             | ✅✅ Massive           | ✅ Horizontal          | ⚠️ Medium                             | ✅ Horizontal           |
| **Reads/s**           | ⚡⚡ Fast                  | ⚡⚡⚡ Ultra            | ⚡⚡⚡⚡ Extreme        | ⚡ Medium                              | ⚡⚡⚡ Ultra             |
| **Writes/s**          | ⚡⚡⚡ Ultra               | ⚡⚡⚡⚡ Extreme        | ⚡⚡⚡⚡ Extreme        | ⚡ Medium                              | ⚡⚡ Fast                |
| **Flexible schema**   | ✅ Yes                    | ⚠️ Semi                | ✅ Yes                 | ❌ No                                 | ⚠️ Semi                 |
| **High availability** | ✅ Replica                | ✅✅ Native            | ✅ Sentinel            | ⚠️ Cluster                            | ✅ Cluster              |

## ORMs — one per Top 5 language

| ORM        | Language   | Pairs with      | Note                                              |
| ---------- | ---------- | --------------- | ------------------------------------------------- |
| **ODB**    | C++        | Drogon          | Generates code from headers; mature but niche     |
| **SeaORM** | Rust       | Actix-web, Axum | Native async; de facto standard of the ecosystem  |
| **GORM**   | Go         | net/http, Gin   | The most used in Go; sqlc for critical queries    |
| **Prisma** | TypeScript | Fastify, Hono   | Declarative schema + auto-generated typed client  |

Lightweight counterpart if you prefer SQL without hiding it: **Drizzle** (TS) and **sqlx** (Rust, checked at compile time).

## Resources

**BaaS**:

- [turso.tech](https://turso.tech) — SQLite at the edge.
- [PlanetScale](https://planetscale.com) — serverless SQL.

**Practice**:

- [sqlbolt.com](https://sqlbolt.com) — practice SQL interactively.
