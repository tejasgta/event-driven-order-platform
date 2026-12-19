# Event-Driven Order Platform

**Microservices order processing built on the saga + transactional outbox patterns.**

> 🚧 **Active development.**

Order / Payment / Inventory / Notification services coordinating through Kafka — with Debezium CDC publishing the outbox, idempotent consumers, and compensation on failure. Postgres concurrency done properly (isolation levels, optimistic locking), Redis distributed locks for inventory reservation.

## Stack

`Java 21` `Spring Boot` `Kafka` `Debezium CDC` `Postgres` `Redis` `Spring Cloud`

## Why these patterns

| Pattern | Problem it solves |
|---|---|
| Transactional outbox + Debezium | Dual-write problem — DB commit and event publish can't be one transaction |
| Choreographed saga | Order spans services; each step publishes events the next consumes, with compensations on failure |
| Idempotent consumers (Redis) | At-least-once delivery means duplicates — dedup by event id |
| Distributed locks | Inventory reservation without overselling under concurrency |
| Optimistic locking | Concurrent updates without pessimistic lock contention |

## AI features

- **Hybrid product search** — pgvector embeddings + Postgres full-text, merged with RRF
- **Customer-support agent** — tool calling (order status / cancel / refund) gated by business rules

## Quality bar

- [ ] `docker compose up` runs all services + infra
- [ ] Testcontainers tests (Kafka, Postgres, Debezium, Redis)
- [ ] `EXPLAIN ANALYZE` write-ups for hot queries · partitioning notes
- [ ] GitHub Actions CI · Micrometer + Prometheus + Grafana + OTel
- [ ] Load tests with published numbers · ADRs in `docs/adr`
