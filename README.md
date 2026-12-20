# Ouron

**AI-powered chat commerce & operations platform for service, retail, and digital-goods businesses — with 0% sales commission.**

[![Live Product](https://img.shields.io/badge/Live-ouron.io-047857?style=flat-square)](https://ouron.io)
[![Pricing](https://img.shields.io/badge/Pricing-ouron.io%2Fpricing-0f172a?style=flat-square)](https://ouron.io/pricing)
[![Docs](https://img.shields.io/badge/Showcase-Architecture%20%26%20Workflows-2563eb?style=flat-square)](#documentation-hub)
[![Source](https://img.shields.io/badge/Source-Proprietary%20%2F%20All%20Rights%20Reserved-64748b?style=flat-square)](LICENSE)

> **Scope Note:** This repository is a **public product & engineering showcase** containing curated screenshots (synthetic demo data), conceptual architecture diagrams, functional workflows, security posture notes, and standalone illustrative code patterns. Production source code, credentials, infrastructure configs, and proprietary prompt logic are kept private.

---

## Documentation Hub

| Document | What You'll Find |
| :--- | :--- |
| **[Architecture & Design Decisions](docs/architecture.md)** | System block diagram, trust boundaries, conceptual ER diagram, and 6 Architecture Decision Records (ADRs) |
| **[Operational Workflows](docs/workflows.md)** | Sequence, flowchart, and state-machine diagrams for AI escalation, cart-aware checkout, fulfillment, SSE sync, and white-label routing |
| **[Engineering Patterns](docs/engineering-patterns.md)** | 8 standalone, non-proprietary Python snippets illustrating webhook verification, idempotency, opaque tokens, path guards, concurrency locks, and SSE |
| **[Security & Reliability Posture](docs/security-and-reliability.md)** | Security control matrix across auth, multi-tenancy, payments, digital asset protection, AI safety, and operational resilience |

---

## The Problem & Solution

Businesses selling through **WhatsApp, Instagram DMs, Facebook Messenger, and Web Chat** lose revenue every day to slow replies, manual order tracking, scattered payment screenshots, and double-booked schedules.

**Ouron** unifies the entire customer-to-fulfillment loop inside one multi-tenant workspace:
- **Responds & quotes 24/7** across chat channels using catalog-grounded AI with human-in-the-loop escalation
- **Publishes a 0% commission storefront** supporting physical retail, **instant digital goods**, rentals, and appointment bookings
- **Verifies payments cleanly** via merchants' own payment gateway keys (BYOK) or manual bank/QR transfer proof review
- **Automates fulfillment** after payment settles — instant digital delivery (files, access links, license keys) or private field-worker dispatch with completion proof

---

## Product Showcase

*All screenshots below use synthetic demo data (`Atelier Lumina Studio`).*

### Merchant Overview Dashboard
Real-time KPIs, guided setup checklist, escalation alerts, sales activity trends, and live channel status.

![Ouron Overview Dashboard](assets/overview.png)

### Order Ledger & Fulfillment Queue
Live order tracking across WhatsApp, Instagram, and Web Chat with status transitions, structured intake data, payment review, and Excel export.

![Ouron Orders Dashboard](assets/orders.png)

### Unified Catalog & Store Management
Single workspace for managing physical products, digital goods, bookable units, rentals, and services — with grid/table views and multi-currency support.

![Ouron Catalog & Store](assets/catalog.png)

### Store Branding & Delivery Configuration
Custom storefront logo, theme, tagline, announcement bar, free-shipping threshold, and regional delivery options (automatically skipped for digital-only carts).

![Ouron Store Branding & Delivery Settings](assets/store-settings.png)

### Multi-Platform Catalog Import
Import existing catalogs via public store links or bulk spreadsheet/document uploads with automatic column detection.

![Ouron Catalog Import](assets/catalog-import.png)

### Public Zero-Commission Storefront
Responsive buyer storefront with faceted filtering, cart-aware checkout, order lookup & tracking, and an embedded AI concierge.

![Ouron Public Storefront](assets/storefront.png)

---

## Feature & Capability Matrix

| Area | Capabilities |
| :--- | :--- |
| **Messaging Channels** | WhatsApp, Instagram Direct, Facebook Messenger, and embeddable Website Live Chat in one inbox |
| **AI Sales Engine** | Multi-provider LLM orchestration, multilingual auto-detection, greeting fast-path, per-customer pause/takeover, and deterministic escalation badges |
| **Catalog & Storefront** | Physical goods, digital downloads, access links, license key pools, rentals, and time-slot/multi-day bookings with variant options & stock sync |
| **Payments & Billing** | 0.0% platform commission via Bring-Your-Own-Key (BYOK) gateways, manual bank/QR transfer verification, and Merchant of Record SaaS billing |
| **Fulfillment** | Automated digital delivery (chat + email + order history) with download limits/expiry/revocation, plus field-worker assignment & proof forwarding |
| **Multi-Tenancy & Agencies** | Isolated tenant workspaces, role-based access, quota tracking, and white-label custom-domain reseller portals |
| **Operations UX** | Real-time SSE updates, interactive onboarding, setup reminder badges, customer profile modal, and formatted Excel exports |

---

## High-Level Architecture

```mermaid
flowchart LR
    Customers["Customers<br/>(WhatsApp · IG · Messenger · Web)"] --> Gateway["Channel & Webhook Layer"]
    Gateway --> Core["Application & Orchestration API<br/>(FastAPI · Python)"]
    Core --> AI["AI Reasoning Layer<br/>(Catalog-Grounded LLM)"]
    Core --> DB[("Relational Database<br/>(PostgreSQL)")]
    Core --> Bus["Real-Time Event Bus<br/>(Redis · SSE)"]
    Bus --> Dashboard["Merchant Operations Dashboard"]
    Core --> Payments["Payment & Billing Webhooks<br/>(BYOK Gateways · MoR)"]
    Core --> Storefront["Public Storefront & Digital Delivery"]
```

For full trust boundaries, domain ER diagrams, and design decisions, see **[docs/architecture.md](docs/architecture.md)**.

---

## Tech Stack (High-Level)

| Layer | Technologies |
| :--- | :--- |
| **Backend** | Python, FastAPI, Uvicorn |
| **Data & Events** | PostgreSQL, Redis (Pub/Sub & Caching) |
| **Frontend** | HTML5, CSS3, Vanilla JavaScript, Jinja2 |
| **AI / LLM** | Multi-provider LLM orchestration (Google Gemini, DeepSeek) |
| **Payments & Email** | Bring-Your-Own-Key payment gateways, Merchant of Record billing, transactional email API |
| **Infrastructure** | Docker, Nginx, Linux VPS, Automated Off-Site Backups |

---

## Source Code & Walkthroughs

Ouron is an actively operated commercial SaaS platform, so production source code is kept in a private repository.

If you are a recruiter, appraiser, or prospective partner interested in a live product demo or technical walkthrough of select private components, please visit **[ouron.io](https://ouron.io)**.

---

## License & Ownership

**Copyright © 2026 Ouron / [Vanh3ll](https://github.com/Vanh3ll). All rights reserved.**

This repository is proprietary and closed-source — see **[LICENSE](LICENSE)** for full terms. `Vanh3ll` is the creator's public GitHub pseudonym representing the legal owner of Ouron (`https://ouron.io`), whose real identity is kept private and linked privately to the account and product records.
