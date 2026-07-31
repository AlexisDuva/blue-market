# BlueMarket

A modular monolith e-commerce platform built with Spring Boot and React, designed as a
hands-on exploration of hexagonal architecture, Domain-Driven Design and cloud-native
deployment.

> **Status:** work in progress. See [Roadmap](#roadmap) for what is currently implemented.

---

## Why this project

BlueMarket is a personal project with two goals: build a realistic e-commerce backend
where transactional consistency actually matters, and use it as a concrete playground for
Kubernetes and DDD patterns rather than reading about them.

The emphasis is on **design decisions over feature count**. Every non-obvious choice is
documented as an [ADR](docs/adr/).

---

## Tech stack

**Backend** — Java 21 · Spring Boot 3 · Spring Modulith · Spring Data JPA · Spring Security · Flyway · PostgreSQL 16

**Frontend** — React 18 · TypeScript · Vite · TanStack Query · React Router · Tailwind CSS

**Testing** — JUnit 5 · AssertJ · Testcontainers · ArchUnit

**Infrastructure** — Docker · Docker Compose · Kubernetes · Kustomize · GitHub Actions

---

## Architecture

A **modular monolith**: one deployable unit, but strict boundaries between bounded
contexts, each following hexagonal architecture. Modules communicate through published
APIs and Spring Modulith domain events — never through direct access to another module's
internals.

```mermaid
flowchart TB
    UI[React SPA]
    UI -->|REST / JSON| API[Spring Boot API]

    subgraph API [Spring Boot modular monolith]
        direction LR
        CAT[catalog]
        CART[cart]
        ORD[order]
        CUS[customer]
    end

    API --> DB[(PostgreSQL)]

    CART -.->|events| ORD
    ORD -.->|events| CAT
```

Each module is layered as follows:

```
catalog/
├── domain/          # Aggregates, value objects, business rules — zero framework dependencies
├── application/     # Use cases and ports (interfaces)
└── infrastructure/
    ├── persistence/ # JPA adapters, domain ↔ entity mapping
    └── web/         # REST controllers and DTOs
```

### Enforced constraints

Dependencies point inward: `infrastructure → application → domain`. These rules are not
conventions — they are verified by ArchUnit tests that fail the build:

- No framework imports inside any `domain` package
- JPA entities are separate types from domain objects, with explicit mapping
- Controllers expose DTOs, never domain objects
- Cross-module access goes through `application` APIs or domain events only

---

## Getting started

### Prerequisites

- JDK 21
- Node.js 20+
- Docker and Docker Compose

### Run locally

```bash
git clone git@github.com:AlexisDuva/bluemarket.git
cd bluemarket

cp .env.example .env          # adjust values if needed

docker compose up -d          # PostgreSQL

cd backend && ./mvnw spring-boot:run -Dspring-boot.run.profiles=local
cd frontend && npm install && npm run dev
```

| Service | URL |
|---|---|
| Frontend | http://localhost:5173 |
| API | http://localhost:8080 |
| OpenAPI UI | http://localhost:8080/swagger-ui.html |
| Health | http://localhost:8080/actuator/health |

The `local` profile seeds the database with demo products and categories.

### Run everything in containers

```bash
docker compose --profile full up --build
```

### Tests

```bash
cd backend && ./mvnw verify    # unit + integration (Testcontainers needs Docker running)
cd frontend && npm run lint && npm run build
```

---

## Deployment

Kubernetes manifests live in `deploy/k8s`, organised with Kustomize:

```bash
kind create cluster --name bluemarket
kubectl apply -k deploy/k8s/overlays/dev
```

Includes readiness/liveness probes wired to Actuator, resource requests and limits,
externalised configuration via ConfigMaps and Secrets, and a NetworkPolicy restricting
database access to the backend only.

---

## Project structure

```
.
├── backend/          # Spring Boot application
├── frontend/         # React SPA
├── deploy/k8s/       # Kustomize base and overlays
├── docs/adr/         # Architecture Decision Records
├── CLAUDE.md         # Working conventions and architecture rules
└── PLAN.md           # Incremental development plan
```

---

## Roadmap

| # | Step | Status |
|---|---|---|
| 0 | Repository bootstrap | ✅ |
| 1 | Backend skeleton, Flyway, ArchUnit, Testcontainers | 🚧 |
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

## Notable design decisions

Documented in full under [`docs/adr/`](docs/adr/). A few highlights:

- **Order lines snapshot product name and price** at purchase time, so a later price change
  never rewrites past orders.
- **Money is modelled as a value object** wrapping `BigDecimal` with an explicit currency —
  never a floating-point type.
- **Stock concurrency** is handled with optimistic locking; the trade-off against pessimistic
  locking is documented.
- **Anonymous carts merge into the account cart** on login, with an explicit conflict strategy.

---

## License

[MIT](LICENSE)
