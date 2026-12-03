<div align="center">

# Agency OS

### The All-in-One Multi-Tenant Operating System for Modern Digital Agencies

An enterprise-grade, multi-tenant agency management platform unifying client CRM, project planning, Kanban task tracking, live stopwatch time tracking, and automated PDF invoice generation with strict database schema-level isolation.

<br/>

[![Java](https://img.shields.io/badge/Java-21-ED8B00?style=for-the-badge&logo=openjdk&logoColor=white)](https://openjdk.org/)
[![Spring Boot](https://img.shields.io/badge/Spring_Boot-4.1-6DB33F?style=for-the-badge&logo=springboot&logoColor=white)](https://spring.io/projects/spring-boot)
[![Angular](https://img.shields.io/badge/Angular-22-DD0031?style=for-the-badge&logo=angular&logoColor=white)](https://angular.dev/)
[![TypeScript](https://img.shields.io/badge/TypeScript-6.0-3178C6?style=for-the-badge&logo=typescript&logoColor=white)](https://www.typescriptlang.org/)
[![PostgreSQL](https://img.shields.io/badge/PostgreSQL-15+-4169E1?style=for-the-badge&logo=postgresql&logoColor=white)](https://www.postgresql.org/)
[![Keycloak](https://img.shields.io/badge/Keycloak-OAuth2%20/%20OIDC-4D4D4D?style=for-the-badge&logo=redhat&logoColor=white)](https://www.keycloak.org/)
[![Tailwind CSS](https://img.shields.io/badge/Tailwind_CSS-v4-06B6D4?style=for-the-badge&logo=tailwindcss&logoColor=white)](https://tailwindcss.com/)
[![Docker](https://img.shields.io/badge/Docker-Enabled-2496ED?style=for-the-badge&logo=docker&logoColor=white)](https://www.docker.com/)

<br/>

[Live App](https://agency-os.eyadsharkawy.tech) •
[Live Demo](https://agency-os.eyadsharkawy.tech/demo) •
[API Docs (Swagger)](https://agency-os-api.eyadsharkawy.tech/swagger-ui.html) •
[Repositories](#ecosystem-repositories) •
[Architecture](#system-architecture) •
[Quick Start](#local-development-setup)

</div>

---

## About Agency OS

Agency OS streamlines everyday agency operations into a singular, cohesive workspace. It eliminates fragmented toolchains by combining customer relationship management, project budgeting, team timesheets, live stopwatch synchronization, and automated branded invoice generation under a high-security, multi-tenant architecture.

```
   ┌─────────────────┐       ┌─────────────────┐       ┌─────────────────┐
   │   Client CRM    │ ───►  │ Projects & Tasks│ ───►  │  Live Tracking  │
   │  Prospect/Active│       │  Kanban & Budget│       │Stopwatch & Logs │
   └─────────────────┘       └─────────────────┘       └─────────────────┘
                                                                │
                                                                ▼
   ┌─────────────────┐       ┌─────────────────┐       ┌─────────────────┐
   │ Workspace Sync  │ ◄───  │  Role-Based RBAC│ ◄───  │  PDF Invoicing  │
   │ Schema Isolation│       │Keycloak + OIDC  │       │Automated Billing│
   └─────────────────┘       └─────────────────┘       └─────────────────┘
```

---

## Live Environment

| Service | URL | Notes |
|---|---|---|
| **Web Application** | [agency-os.eyadsharkawy.tech](https://agency-os.eyadsharkawy.tech) | Angular 22 SPA hosted on Vercel |
| **Demo Showcase Hub** | [agency-os.eyadsharkawy.tech/demo](https://agency-os.eyadsharkawy.tech/demo) | Pre-configured `OWNER`, `ADMIN`, `MEMBER`, and `CLIENT` personas with scheduled data resets |
| **Back-End REST API** | [agency-os-api.eyadsharkawy.tech](https://agency-os-api.eyadsharkawy.tech) | Spring Boot 4.1 API & WebSocket server (`/api/v1/*`, `/ws-timer`) |
| **API Reference (Swagger UI)** | [agency-os-api.eyadsharkawy.tech/swagger-ui.html](https://agency-os-api.eyadsharkawy.tech/swagger-ui.html) | Interactive OpenAPI 3 documentation with Keycloak PKCE auth |

---

## Ecosystem Repositories

| Repository | Description | Tech Stack | Status |
|---|---|---|---|
| [**front-end**](https://github.com/Agnecy-OS/front-end) | Modern SPA client with pure standalone architecture, reactive Signals, dark/light UI, and interactive demo personas. | Angular 22, TypeScript 6, Tailwind CSS v4, NgRx Signals, Vitest, STOMP | [![Front-End Tests](https://img.shields.io/badge/Vitest-Passing-brightgreen?style=flat-square)](https://vitest.dev/) |
| [**back-end**](https://github.com/Agnecy-OS/back-end) | Enterprise REST API and real-time WebSocket server with Flyway schema-per-tenant multi-tenancy and PDF generation. | Java 21, Spring Boot 4.1, PostgreSQL, Keycloak, Apache PDFBox, ICU4J, JaCoCo | [![Back-End Coverage](https://img.shields.io/badge/Coverage-≥80%25-brightgreen?style=flat-square)](https://www.jacoco.org/) |

---

## System Architecture

```mermaid
graph TB
    subgraph ClientLayer ["Client Presentation Layer"]
        SPA["Angular 22 SPA<br/>(Signals • Tailwind CSS v4 • Vitest)"]
    end

    subgraph AuthLayer ["Identity & Access Management"]
        KC["Keycloak IdP<br/>(OAuth2 / OIDC • PKCE • JWT)"]
    end

    subgraph ApiGateway ["Spring Boot 4.1 Backend Engine"]
        SEC["Spring Security Filter Chain<br/>(Bearer JWT + JIT User Sync)"]
        TSF["Tenant Security Interceptor<br/>(Validates X-Tenant-ID)"]
        REST["REST API Controllers<br/>(/api/v1/*)"]
        WS["WebSocket / STOMP Broker<br/>(/ws-timer, /topic)"]
        PDF["Apache PDFBox + ICU4J Engine<br/>(Branded & BiDi/Arabic PDF Invoices)"]
    end

    subgraph DatabaseLayer ["PostgreSQL 15+ (Schema-per-Tenant)"]
        PUBLIC_DB[("public schema<br/>app_users, workspaces, memberships")]
        TENANT_A[("tenant_acme_* schema<br/>clients, projects, tasks, times, invoices")]
        TENANT_B[("tenant_globex_* schema<br/>clients, projects, tasks, times, invoices")]
    end

    SPA -->|OAuth2 / PKCE Login| KC
    KC -->|JWT Access Token| SPA
    SPA -->|REST Requests + Bearer Token + X-Tenant-ID| SEC
    SPA <-->|Real-Time Timer Sync| WS

    SEC --> TSF
    TSF --> REST
    REST --> WS
    REST --> PDF

    REST -->|Global Auth & Workspaces| PUBLIC_DB
    REST -->|Dynamic Tenant Routing| TENANT_A
    REST -->|Dynamic Tenant Routing| TENANT_B
```

---

## Key Features

### Database Schema-Level Multi-Tenancy
- Complete data isolation with dedicated PostgreSQL schemas (`tenant_<slug>_<suffix>`) provisioned automatically on workspace creation.
- Tenant context dynamically resolved via the `X-Tenant-ID` request header with strict membership validation.

### Client CRM & Project Scoping
- Manage client lifecycles (`PROSPECT`, `ACTIVE`, `INACTIVE`), billing contacts, and notes.
- Plan fixed-budget projects, set hourly billing rates (`billingRate`), track deliverable progress, and assign client portal access.

### Interactive Task Kanban Board
- Drag-and-drop status workflows (`TODO` -> `IN_PROGRESS` -> `REVIEW` -> `DONE`).
- Task assignees, priority bands (`LOW` to `URGENT`), due dates, and real-time budget burn calculations.

### Live Stopwatch & Real-Time Synchronization
- Run browser-based stopwatches (start, pause, resume, stop) with sub-second accuracy.
- Real-time STOMP over SockJS broadcasting timer status updates across all connected teammates.

### Automated PDF Invoice Engine
- 1-click aggregation of unbilled billable hours mapped against project hourly rates.
- Generates pixel-perfect, multi-page branded PDF invoices with itemized task breakdowns using Apache PDFBox and ICU4J, including full Unicode, Arabic text shaping, and BiDi/RTL rendering support.
- Built-in in-app PDF preview modal and payment tracking (`DRAFT`, `SENT`, `PAID`, `CANCELLED`).

### Interactive Demo Showcase & Automated Resets
- Dedicated `/demo` Showcase Hub with pre-seeded showcase accounts across every role (`OWNER`, `ADMIN`, `MEMBER`, `CLIENT`) and one-click credential copy.
- Automated scheduled demo reset (`DemoDataResetScheduler`) keeps the live sandbox clean and predictable.

### Enterprise Identity & Access Control
- Integrated Keycloak OpenID Connect / OAuth2 Resource Server validation.
- Role-Based Access Control (RBAC): `OWNER`, `ADMIN`, `MEMBER`, and `CLIENT` personas with method-level `@PreAuthorize` security.

---

## Technology Stack

| Domain | Technologies & Libraries |
|---|---|
| **Front-End** | **Angular 22**, **TypeScript 6**, **Tailwind CSS v4**, Angular Signals (`signal`, `computed`, `effect`, `httpResource`), **NgRx Signals**, `@angular/router`, RxJS, `keycloak-js`, `@stomp/stompjs` |
| **Back-End** | **Java 21 (Temurin)**, **Spring Boot 4.1**, Spring Data JPA, Hibernate, Spring Security, Spring WebSocket (STOMP/SockJS), Flyway, Springdoc OpenAPI |
| **Identity & Auth** | **Keycloak OIDC**, OAuth2 Resource Server, JWT with PKCE, Spring Security SpEL Method Authorization |
| **Database** | **PostgreSQL 15+** with Schema-per-Tenant architecture |
| **Document Processing** | **Apache PDFBox 3.0.2**, **ICU4J 76.1** (Unicode shaping & BiDi/RTL support) |
| **Testing & Quality** | **Vitest**, **Testcontainers**, **JaCoCo (≥80% line coverage)**, **Spotless** (Google Java Format), **Checkstyle**, **SonarQube**, **ESLint**, **Prettier**, **k6** |
| **DevOps & Hosting** | **Docker**, **Docker Compose**, **Jenkins CI/CD Pipeline**, **GitHub Actions**, **Vercel** |

---

## Local Development Setup

### Prerequisites
- **Java 21+** (Eclipse Temurin recommended)
- **Node.js 22+** & **npm 10+**
- **PostgreSQL 15+**
- **Keycloak** (or point to a configured realm `agency-os-realm` with client `agency-os-frontend`)
- **Docker & Docker Compose** (optional for containerized run and integration/stress tests)

---

### 1. Start Infrastructure (PostgreSQL & Keycloak)

Ensure PostgreSQL and Keycloak are running and accessible:
- **PostgreSQL**: `localhost:5432` (database: `agency_os`)
- **Keycloak**: configured realm (`agency-os-realm`) and frontend PKCE client (`agency-os-frontend`)

---

### 2. Back-End Setup (`back-end`)

```bash
# Clone the repository
git clone https://github.com/Agnecy-OS/back-end.git
cd back-end

# Copy and adjust environment variables
cp .env.example .env

# Run database migrations and start the server
./mvnw spring-boot:run
```

- API Base URL: `http://localhost:8080/api/v1`
- Swagger / OpenAPI Docs: `http://localhost:8080/swagger-ui.html`
- WebSocket Endpoint (SockJS): `http://localhost:8080/ws-timer`

---

### 3. Front-End Setup (`front-end`)

```bash
# Clone the repository
git clone https://github.com/Agnecy-OS/front-end.git
cd front-end

# Install dependencies
npm install

# Start the development server
npm start
```

- Web Application: `http://localhost:4200`
- Demo Showcase Personas: `http://localhost:4200/demo`

---

## Security & Multi-Tenancy

```
HTTP Request Headers:
  Authorization: Bearer <Keycloak-JWT-Token>
  X-Tenant-ID: <Tenant-Schema-Identifier>
```

| Role | Workspace Access | Client CRM | Projects & Tasks | Timesheets | Invoices |
|---|---|---|---|---|---|
| **OWNER** | Full Control, Transfer, Delete | Read / Write / Delete | Read / Write / Delete | All Users | Full Control |
| **ADMIN** | Invite / Manage Members | Read / Write / Delete | Read / Write / Delete | All Users | Full Control |
| **MEMBER** | Read Members | Read-Only | Assigned Projects/Tasks | Self Only | Read-Only |
| **CLIENT** | Limited View | Read Own Profile | Read Scoped Projects | None | View / Download Own |

---

## Testing & Quality Assurance

### Front-End Quality Gates
```bash
cd front-end
npm run test:ci        # Vitest unit tests with coverage
npm run lint           # ESLint verification
npm run format:check   # Prettier verification
```

### Back-End Quality Gates
```bash
cd back-end
./mvnw verify                           # Unit & Testcontainers integration tests
./mvnw jacoco:report                    # Coverage report (≥80% gate)
./mvnw spotless:check checkstyle:check  # Code style validation
```

---

## Contributors & Maintainers

Maintained by **[Eyad Sharkawy](https://github.com/Eyad-Sharkawy)**.

---

<div align="center">
  <sub>Copyright 2026 Agency OS. Built for modern high-performance agencies.</sub>
</div>
