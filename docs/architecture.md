# System Architecture & Design Decisions

> **Scope Note:** This document describes Ouron's **conceptual architecture** and high-level engineering decisions for portfolio and technical-appraisal purposes. Specific server topologies, private endpoints, credentials, and proprietary prompt logic are intentionally omitted.

---

## 1. High-Level System Architecture

Ouron is designed as a **multi-tenant, event-driven commerce and operations platform** that bridges conversational messaging channels, a zero-commission storefront, payment settlement, and automated fulfillment.

```mermaid
flowchart TB
    subgraph Channels["External Customer Touchpoints"]
        WA["WhatsApp"]
        IG["Instagram DM"]
        MSG["Facebook Messenger"]
        WEB["Embeddable Web Chat"]
        SF["Public Storefront"]
    end

    subgraph Edge["Edge & Transport Layer"]
        RP["Reverse Proxy & TLS Termination"]
        WH["Signature-Verified Webhook Gateways"]
    end

    subgraph Core["Application Core (FastAPI · Multi-Worker)"]
        AUTH["Tenant & Role Auth Middleware"]
        ORCH["Message & Order Orchestrator"]
        AI["AI Reasoning Adapter (LLM Providers)"]
        PAY["Payment & Billing Adapter (BYOK + MoR)"]
        FUL["Fulfillment Engine (Digital & Staff Dispatch)"]
        DOM["Custom Domain Brand Resolver"]
    end

    subgraph Data["State, Events & Storage"]
        DB[("PostgreSQL (Tenant-Scoped)")]
        REDIS[("Redis (Pub/Sub & Cache)")]
        PRIV["Private Asset Storage (Non-Public)"]
    end

    subgraph UI["User Interfaces"]
        ADMIN["Merchant Operations Dashboard (SSE Live)"]
        AGENCY["Agency Reseller Portal"]
        BUYER["Storefront & Order Tracking"]
    end

    WA & IG & MSG & WEB --> WH
    SF --> RP
    WH --> RP
    RP --> AUTH & DOM
    AUTH --> ORCH & ADMIN & AGENCY
    DOM --> BUYER
    ORCH --> AI
    ORCH --> DB
    ORCH --> PAY
    PAY --> FUL
    FUL --> DB & PRIV & Channels
    ORCH & FUL --> REDIS
    REDIS -->|"Server-Sent Events"| ADMIN
    Core --> DB
```

---

## 2. Trust Boundaries & Tenant Isolation

The platform separates traffic into four distinct trust zones so a defect or compromise in one surface cannot spill into another:

| Surface | Access Model | Key Isolation Controls |
| :--- | :--- | :--- |
| **Public Storefront & Order Lookup** | Anonymous buyers | Strictly scoped to store slug/ID; catalog strips private assets/keys; digital downloads require matching email/phone or opaque token |
| **External Webhooks** | Service-to-service | Cryptographic signature verification, idempotency deduplication, tenant ownership validation, anti-underpayment checks |
| **Merchant & Team Workspace** | Authenticated session (`HttpOnly`, `Secure`, `SameSite=Lax`) | Role-based access control (`owner`, `admin`, `staff`); every query filtered by tenant ID |
| **Agency White-Label Portal** | Reseller role + custom domain | Domain-to-theme resolution via short-TTL cache; strict separation between parent agency and client sub-account data |

---

## 3. Conceptual Domain Model

A simplified entity-relationship view showing how core business concepts relate (exact internal column names and JSON structures are omitted):

```mermaid
erDiagram
    TENANT ||--o{ USER : "has team seats"
    TENANT ||--o{ CHANNEL : "connects"
    TENANT ||--o{ OFFERING : "publishes"
    TENANT ||--o{ CUSTOMER : "serves"
    TENANT ||--o{ WORKER : "manages"
    TENANT ||--o{ ORDER : "tracks"
    TENANT ||--o{ BOOKING : "schedules"
    CUSTOMER ||--o{ CONVERSATION : "sends messages"
    CUSTOMER ||--o{ ORDER : "places"
    CUSTOMER ||--o{ BOOKING : "reserves"
    ORDER ||--o{ ORDER_ITEM : "contains"
    ORDER ||--o| DIGITAL_DELIVERY : "unlocks"
    ORDER }o--o| WORKER : "assigned after payment"
    OFFERING ||--o{ ORDER_ITEM : "referenced by"
    OFFERING ||--o{ BOOKING : "reserved by"
```

### Offering Types Supported in a Unified Catalog
- **Physical products** — shipped via configurable carriers with optional free-shipping thresholds and variant options.
- **Digital goods** — delivered instantly online via private file download, external access link, unique license key pool, or manual fulfillment (no shipping required).
- **Bookable units & rentals** — multi-day or time-slot reservations with period-overlap conflict prevention and optional security deposits.
- **Services** — scheduled appointments linked to staff assignment after confirmation/payment.

---

## 4. Key Architecture Decision Records (ADRs)

### ADR-01: Deterministic State Authority Over LLM Mutations
- **Problem:** Letting an LLM directly update order totals, payment status, inventory, or booking calendars leads to hallucinations, price tampering, and broken state transitions.
- **Decision:** Treat the LLM purely as a **language understanding & response-drafting layer**. Backend business logic strictly owns pricing enrichment from the catalog database, quantity validation, inventory checks, booking overlap detection, payment state transitions, and worker dispatch.
- **Outcome:** Eliminates AI-induced pricing errors and invalid order states while keeping conversations natural and multilingual.

### ADR-02: Zero-Commission Bring-Your-Own-Key (BYOK) Payments
- **Problem:** Holding merchant funds or charging marketplace take-rates slows onboarding and increases regulatory friction.
- **Decision:** Merchants connect their own payment gateway credentials (global and regional providers) or manual bank/QR instructions. Funds settle directly into the merchant's account; Ouron collects a flat SaaS subscription via a Merchant of Record.
- **Outcome:** 0.0% sales commission positioning, simpler compliance footprint, and graceful fallback to manual transfer verification when gateways aren't connected.

### ADR-03: Real-Time Dashboard via Redis Pub/Sub + Server-Sent Events (SSE)
- **Problem:** Aggressive HTTP short polling across many dashboard tabs wastes CPU, database queries, and bandwidth while still feeling sluggish.
- **Decision:** Publish domain events (`ORDER_UPDATED`, `INBOX_MESSAGE`, `CHAT_READ`, escalation alerts) to a Redis Pub/Sub channel and stream updates to browsers over native SSE with automatic reconnection and silent fallback.
- **Outcome:** Sub-50 ms UI reactivity across multiple worker processes with dramatically lower idle DB load.

### ADR-04: Private Storage & Opaque Tokenized Digital Delivery
- **Problem:** Serving paid digital files (PDFs, ZIPs, templates, media) from public static URLs allows trivial link guessing and unauthorized sharing.
- **Decision:** Store uploaded digital deliverables outside the public web root and serve them solely through an endpoint validating a high-entropy, order-scoped token, payment status (`paid` / `completed`), expiration timestamp, download counter, and revocation flag. License key pools live in private tenant-scoped storage and allocate atomically under a per-tenant lock.
- **Outcome:** Prevents unauthenticated file access and double-allocated license keys while remaining frictionless for buyers.

### ADR-05: Multi-Layer Caching & Fast-Path Routing
- **Problem:** High-latency lookups on every chat turn or dashboard refresh degrade perceived speed during traffic spikes.
- **Decision:** Use short-TTL in-memory caches for tenant context, catalogs, and custom domains, pre-computed dashboard operational summaries, and a deterministic greeting fast-path that bypasses LLM inference for trivial salutations.
- **Outcome:** Instant first-response latency for simple messages and predictable dashboard load times.

### ADR-06: Independent Managed-Stack Persistence
- **Problem:** Remote cloud databases introduced cross-region latency spikes and I/O throttling under burst webhook traffic.
- **Decision:** Run a dedicated containerized PostgreSQL instance co-located with the application tier on NVMe storage, paired with automated daily off-site backups and strict localhost-only network bindings.
- **Outcome:** Consistently low query latency, eliminated remote timeout failures, and predictable operating costs.
