# BlueMarket

A modular monolith e-commerce platform built with Spring Boot and React, designed as a
hands-on exploration of hexagonal architecture, Domain-Driven Design and cloud-native
deployment.

> **Status:** step 0 of 12 — repository bootstrap. There is no application code yet.
> Only the PostgreSQL container runs at this point. See the [roadmap](#roadmap).

---

## Why this project

BlueMarket is a personal project with two goals: build a realistic e-commerce backend
where transactional consistency actually matters, and use it as a concrete playground for
Kubernetes and DDD patterns rather than reading about them.

The emphasis is on **design decisions over feature count**. Every non-obvious choice is
recorded as an ADR in [`docs/adr/`](docs/adr/).

---

## Target stack

**Backend** — Java 21 · Spring Boot 3 · Spring Modulith · Spring Data JPA · Spring Security · Flyway · PostgreSQL 16

**Frontend** — React 18 · TypeScript · Vite · TanStack Query · React Router · Tailwind CSS

**Testing** — JUnit 5 · AssertJ · Testcontainers · ArchUnit

**Infrastructure** — Docker · Docker Compose · Kubernetes · Kustomize · GitHub Actions

The architecture rules the code is held to — hexagonal layering per bounded context, a
framework-free `domain` package, module isolation — are written down in
[`CLAUDE.md`](CLAUDE.md) and will be enforced by ArchUnit tests from step 1 onwards.

---

## Getting started

**Prerequisites:** Docker and Docker Compose. JDK 21 and Node.js 20+ become necessary
from steps 1 and 4 respectively.

```bash
git clone git@github.com:AlexisDuval/bluemarket.git
cd bluemarket

cp .env.example .env          # then set POSTGRES_PASSWORD

docker compose up -d          # PostgreSQL 16 on localhost:5432
docker compose ps             # should report postgres as healthy
```

`docker compose down` stops the database but keeps its named volume, so data survives a
restart. Use `docker compose down -v` to also drop the volume and start from an empty
database.

There is no default password: `docker compose up` fails with an explicit message if
`.env` is missing, rather than silently booting with a well-known credential.

---

## Project structure

```
.
├── backend/          # Spring Boot application        (step 1)
├── frontend/         # React SPA                      (step 4)
├── deploy/           # Kubernetes manifests           (step 12)
├── docs/adr/         # Architecture Decision Records
├── CLAUDE.md         # Working conventions and architecture rules
└── PLAN.md           # Incremental development plan
```

---

## Roadmap

| # | Step | Status |
|---|---|---|
| 0 | Repository bootstrap | ✅ |
| 1 | Backend skeleton, Flyway, ArchUnit, Testcontainers | ⬜ |
| 2 | Catalog domain model | ⬜ |
| 3 | Catalog persistence and REST API | ⬜ |
| 4 | Frontend foundation and product listing | ⬜ |
| 5 | Product detail page | ⬜ |
| 6 | Authentication (JWT, roles) | ⬜ |
| 7 | Shopping cart with anonymous-to-account merge | ⬜ |
| 8 | Checkout and order lifecycle | ⬜ |
| 9 | Admin back-office | ⬜ |
| 10 | Observability and polish | ⬜ |
| 11 | Dockerisation and CI | ⬜ |
| 12 | Kubernetes deployment | ⬜ |

Out of scope for the MVP: multi-vendor sellers, reviews, recommendations, real payment
processing, shipping carriers, returns.

---

## License

[MIT](LICENSE) © Alexis Duval
