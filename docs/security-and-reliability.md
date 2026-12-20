# Security & Reliability Posture

> **Scope Note:** This overview summarizes the **engineering controls and defensive principles** applied in Ouron without exposing operational addresses, secret configurations, or internal test procedures.

---

## 1. Security Controls Matrix

| Domain | Control Implemented | Purpose |
| :--- | :--- | :--- |
| **Authentication & Sessions** | `bcrypt` password hashing, signed JWTs in `HttpOnly`, `Secure`, `SameSite=Lax` cookies | Protects session tokens from JavaScript theft (`XSS`), plain HTTP interception, and cross-site request forgery |
| **Privileged Access Separation** | Isolated privileged access flow with revocable token versions, RFC-6238 TOTP 2FA, backup recovery codes, trusted-device cookies, and brute-force lockout | Prevents shared-login exposure and enables instant remote session revocation across workers |
| **Multi-Tenant Authorization** | Server-side tenant scoping on every DB query, role checks (`owner` / `admin` / `staff`), and contact verification on self-service order cancellation | Blocks cross-tenant data access and horizontal privilege escalation (IDOR / BOLA) |
| **Payment & Webhook Integrity** | Dual-layer verification: cryptographic signature checks (HMAC / SHA-512 / SDK verification) + authoritative server-to-server status validation + underpayment tolerance guard | Prevents forged checkout callbacks and penny-amount tampering |
| **Catalog & Pricing Authority** | Checkout ignores all client-submitted prices, totals, shipping fees, and digital flags; quantities and stock are parsed and validated defensively | Eliminates cart price manipulation and forced free-shipping exploits |
| **Digital Asset Protection** | Private non-static file storage, strict extension allowlist/blocklist, path-traversal checks (`relative_to` boundary), 256-bit order-scoped tokens, constant-time comparison, expiry, download caps, and instant revocation | Stops unauthorized URL sharing, web-shell uploads, and post-refund piracy |
| **Anti-Enumeration on Public Lookup** | Minimum query lengths, exact-match email requirements, and contact-verified gating before revealing digital deliverables | Prevents scraping customer records or guessing order IDs to steal downloads/license keys |
| **Media & Upload Hardening** | Image uploads decoded and re-encoded server-side (WebP) with strict size caps; digital files served with `Content-Disposition: attachment`, `Cache-Control: no-store`, and `X-Content-Type-Options: nosniff` | Prevents disguised executable payloads and browser MIME sniffing |
| **AI Input & Output Safety** | Input length caps, control-character sanitization, strict JSON parsing/repair, and backend state guards between AI output and DB mutations | Protects against prompt injection attempting to bypass pricing, payment, or workflow rules |

---

## 2. Reliability & Resilience Patterns

- **Non-Blocking Webhook Ingestion:** Inbound messaging and payment webhooks acknowledge quickly (HTTP `200`) and offload heavy AI/fulfillment work to background tasks, preventing upstream timeout storms and duplicate retries.
- **Cross-Worker Idempotency:** Deduplication caches and idempotent state checks ensure retried webhooks never double-charge, double-send customer messages, or double-allocate license keys.
- **Graceful Degradation:**
  - If automated payment gateway links fail or aren't configured, checkout falls back cleanly to manual bank/QR transfer proof collection.
  - If real-time SSE connections drop, the dashboard silently reconnects and refreshes operational counts.
  - If an AI provider experiences transient failure or quota limits, the system falls back gracefully or escalates the conversation to a human operator with a visible badge.
- **Concurrency Safety:** Atomic locking guards scarce resources (such as one-time license key pools) so simultaneous checkouts never allocate overlapping items.
- **Automated Backups & Rollback Readiness:** Daily compressed database snapshots are retained locally and replicated to private encrypted off-site object storage with automated retention policies.
- **Deployment Safety Gates:** Automated pre-flight verification validates Python syntax, template compilation, module parity, and post-restart HTTP health checks before declaring a release complete.

---

## 3. Privacy & Commercial Trust Architecture

- **Merchant of Record (MoR) SaaS Billing:** Subscription billing, VAT/sales tax remittance, and PCI-DSS handling are delegated to a dedicated Merchant of Record provider so raw card data never touches Ouron servers.
- **Zero Platform Sales Commission:** Merchants retain direct ownership of customer funds via their own connected gateway keys; Ouron does not pool or hold buyer deposits.
- **Data Minimization:** Public showcase documentation and screenshots use synthetic demo data only. Customer-facing legal policies cover Terms of Service, Privacy, Refund/Cancellation, and data-deletion requests.
