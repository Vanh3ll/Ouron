# Operational Workflows

> **Scope Note:** All diagrams below illustrate **high-level functional flows** of Ouron without exposing internal routes, private keys, or provider-specific workarounds.

---

## 1. Omnichannel Inbound → Human-in-the-Loop AI Flow

How customer messages from WhatsApp, Instagram DMs, Facebook Messenger, or Web Chat are handled safely without leaving customers stranded:

```mermaid
sequenceDiagram
    actor Buyer
    participant Channel as Messaging Channel
    participant API as Webhook & Orchestrator
    participant AI as AI Reasoning Layer
    participant DB as Database
    participant Bus as Event Bus (SSE)
    actor Operator as Merchant / Team

    Buyer->>Channel: Sends message or image
    Channel->>API: Signed inbound event
    API-->>Channel: Immediate 200 OK (async handoff)
    API->>DB: Log message & upsert contact
    API->>Bus: Push live inbox update
    Bus-->>Operator: Instant sidebar badge & preview

    alt AI Auto-Reply Paused (Human Takeover)
        API-->>Operator: Leave thread for manual reply
    else AI Active & Within Quota
        API->>AI: Catalog context + conversation state
        AI-->>API: Structured intent & draft reply
        API->>API: Validate prices, stock & booking rules
        alt Low Confidence / Escalation Needed
            API->>DB: Flag conversation "Needs Help"
            API->>Bus: Push escalation alert
            Bus-->>Operator: Highlight thread for review
        else Resolved Deterministically
            API->>Channel: Send reply (or payment link)
            API->>DB: Persist outbound message & order state
        end
    end
```

---

## 2. Unified Cart-Aware Checkout Flow (Physical, Digital & Mixed)

The storefront automatically adapts checkout fields and fee calculations based on the server-verified contents of the customer's bag:

```mermaid
flowchart TD
    Start["Buyer clicks Checkout"] --> Verify["Server verifies items, variants,<br/>prices & stock against Catalog DB"]
    Verify --> Classify{"Classify Cart Contents"}

    Classify -->|"Physical items only"| Phys["Require shipping address & carrier<br/>Apply free-shipping threshold to subtotal"]
    Classify -->|"Digital items only"| Dig["Hide shipping address & carrier UI<br/>Force shipping cost = 0<br/>Require delivery email"]
    Classify -->|"Mixed (Physical + Digital)"| Mix["Require shipping for physical items only<br/>Free-shipping threshold uses physical subtotal<br/>Require delivery email for digital items"]

    Phys & Dig & Mix --> Pay["Generate payment session (BYOK Gateway)<br/>or display manual bank / QR instructions"]
    Pay --> Done["Order created in payment_pending state"]
```

---

## 3. Order & Payment Lifecycle State Machine

Every order follows strict backend-enforced transitions—neither the frontend nor the AI layer can skip straight to `paid` or `completed`:

```mermaid
stateDiagram-v2
    [*] --> draft
    draft --> pending : Items confirmed
    pending --> payment_pending : Payment link / instructions sent
    payment_pending --> pending : Payment proof rejected
    payment_pending --> paid : Verified webhook OR admin approval
    payment_pending --> cancelled : Customer / admin cancels

    paid --> completed : Automated digital-only delivery succeeded
    paid --> assigned : Worker auto-assigned (services / physical)
    assigned --> completed : Completion proof submitted & verified
    assigned --> cancelled : Order cancelled (worker released)
    paid --> cancelled : Refunded / cancelled (digital access revoked)

    completed --> [*]
    cancelled --> [*]
```

---

## 4. Post-Payment Fulfillment Branching

Once an order transitions to `paid` (whether via automated gateway webhook or manual receipt verification), an idempotent orchestrator handles fulfillment according to what was purchased:

```mermaid
flowchart LR
    Paid["Order Paid<br/>(Verified & Idempotent)"] --> Check{"Contains Digital Items?"}

    Check -->|"Yes"| DigEng["Digital Delivery Engine"]
    DigEng --> Type{"Delivery Mode"}
    Type -->|"File Upload"| Tok["Issue 256-bit download token<br/>(expiry + limit enforced)"]
    Type -->|"Access URL"| Url["Attach private access link"]
    Type -->|"License Pool"| Key["Atomic lock pop unique key(s)<br/>& sync remaining stock"]
    Type -->|"Manual Digital"| Man["Keep in paid queue<br/>for custom merchant delivery"]

    Tok & Url & Key --> Notify["Send via Chat + Email +<br/>Order History Card"]
    Notify --> AutoComp{"Digital-only &<br/>all automated?"}
    AutoComp -->|"Yes"| Comp["Auto-transition: paid → completed<br/>(Skip worker dispatch)"]
    AutoComp -->|"No"| Keep["Keep in paid for remaining<br/>physical / manual fulfillment"]

    Check -->|"No (Physical / Service)"| Worker["Auto-Assign Field Worker<br/>(or group claim broadcast)"]
    Worker --> Proof["Worker submits completion proof<br/>forwarded back to customer"]
```

---

## 5. Real-Time Multi-Worker Dashboard Sync

Because the backend runs multiple application worker processes, real-time notifications are fanned out through Redis Pub/Sub so every connected browser receives instant updates regardless of which worker handled the webhook:

```mermaid
sequenceDiagram
    participant W1 as App Worker A (Webhook)
    participant Redis as Redis Pub/Sub Channel
    participant W2 as App Worker B (SSE Stream)
    participant Browser as Merchant Browser Tab

    Browser->>W2: Open EventSource connection
    W1->>W1: Process order / message event
    W1->>Redis: PUBLISH tenant event payload
    Redis-->>W2: Broadcast event to subscribers
    W2-->>Browser: SSE data frame (ORDER_UPDATED / INBOX_MESSAGE)
    Browser->>Browser: Patch badges, row status & feed in place
    Note over Browser,W2: Native auto-reconnect + quiet polling fallback<br/>if connection drops transiently
```

---

## 6. Multi-Tenant White-Label Domain Resolution

Agency partners can host the platform on their own custom domain without maintaining separate deployments:

```mermaid
flowchart LR
    Req["Incoming HTTP Request<br/>(Host: portal.agency-example.com)"] --> Cache{"In-Memory TTL Cache<br/>Hit?"}
    Cache -->|"Yes"| Apply["Inject tenant theme tokens,<br/>logo, name & favicon"]
    Cache -->|"No"| Lookup["Lookup verified custom domain<br/>in database"]
    Lookup -->|"Found"| Store["Cache mapping (short TTL)"] --> Apply
    Lookup -->|"Not found"| Default["Serve standard platform branding"]
    Apply --> Render["Render isolated workspace UI"]
```
