# Business Automation, SaaS and E-Commerce Systems — recovered draft

> Archival transcript extract, lines 36977–37395. Page headers removed; bidi controls and credential/contact examples sanitized where present. Some prose, tables and code snippets are clipped or print-damaged. Original claims, figures, legal statements and technical prescriptions are unverified historical draft content, not approved operational or compliance guidance. Do not execute embedded examples or rely on release criteria without independent review.

Document ID: SOP-OPS-005 | Version: 1.0 | Scope: Multi-Tenant SaaS, E-Commerce Engines, Payment & Ledger Reliability, Inventory
Concurrency, and Low-Code + Pro-Code Business Automation

Core Thesis: Every commercial system is an accounting ledger wearing a user interface. Treat money, inventory, entitlements, and automation
events as strict state machines—never as best-effort CRUD operations.

Commercial software rarely fails because the storefront looks dated or the onboarding form is missing an animation. It fails when two buyers
purchase the last item simultaneously, when a customer closes their browser during a bank redirect and pays without receiving their order, when
floating-point arithmetic drops pennies across multi-currency invoices, or when a brittle automation webhook fires twice and double-ships
merchandise.

This SOP establishes the architectural invariants required to build resilient multi-tenant SaaS products, high-trust e-commerce stores
(including custom/configurable products), and self-healing business automation pipelines that blend low-code velocity with pro-code
reliability.

1. Multi-Tenant SaaS Architecture
Multi-tenancy is the foundation of SaaS economics: serving dozens or thousands of business customers from shared infrastructure while
guaranteeing that Customer A can never see, throttle, or corrupt Customer B.

graph LR
    REQ[Inbound Request] --> EDGE[1. Edge Guard\nSliding-Window Rate Limit\nper Tenant + IP]
    EDGE --> AUTH[2. Auth & Tenant Resolver\nExtract tenant_id Strictly\nFrom Verified Token]
    AUTH --> ENT[3. Entitlement & Quota Gate\nCheck Capability Flags\n& Atomic Usage Ledger]
    ENT --> DB[4. Scoped Data Layer\nPostgreSQL RLS / Hard\nWHERE tenant_id = ?]
    DB --> METER[5. Async Metering & Audit\nOutbox Event -> Billing\n& Structured Telemetry]

1.1 Choosing the Right Tenant Isolation Model

  Isolation
                    Architecture                            Pros                            Cons                         Best Commercial Fit
  Model

                                                            Lowest hosting cost,                                         B2B SaaS MVPs, SMB
  Shared DB +       Single database; every table carries                                    Noisy-neighbor load
                                                            single migration pipeline,                                   tools, high-volume multi-
  Row-Level         tenant_id enforced via PostgreSQL                                       spikes require query/rate-
                                                            instant tenant                                               tenant platforms (90% of
  Scope (RLS)       Row-Level Security policies.                                            limit guardrails.
                                                            provisioning.                                                SaaS).

                                                                                            Migrations slow down         Mid-market vertical
                    Shared database cluster; each tenant    Cleaner per-tenant
  Schema-per-                                                                               drastically beyond 200–      SaaS (50–250 clients)
                    gets a dedicated schema                 backups and logical
  Tenant                                                                                    500 tenants; connection      with moderate
                    (tenant_abc.orders).                    separation.
                                                                                            pooling degrades.            compliance needs.

                                                            Zero cross-tenant blast                                      Enterprise government,
  Database-per-                                                                             Higher baseline
                    Dedicated DB instance (or isolated      radius, trivial regional data                                banking, healthcare, or
  Tenant                                                                                    infrastructure cost and
                    SQLite/Postgres file) per client.       residency (e.g.,                                             high-ACV regulated
  (Siloed)                                                                                  orchestration overhead.
                                                            Kuwait/UAE pinning).                                         contracts.


Mandatory Isolation Invariant: Never accept tenantId or workspaceId from a JSON request body or URL query parameter for authorization.
Derive tenant_id exclusively from the verified session/API key, inject it into the database transaction context (SET LOCAL
app.current_tenant_id = ...), and enforce it at the SQL engine layer.

1.2 Decoupling Plans From Capabilities (Entitlements)

Never scatter pricing-tier checks across application code (if (org.plan === "pro" || org.plan === "enterprise")). The day marketing
introduces a "Growth" tier or grants one enterprise client a custom add-on, every conditional breaks.

      Model Three Distinct Layers:

         1. Capabilities (Code): Stable feature keys checked in code (max_whatsapp_channels, allow_mcp_write_tools,
            custom_3d_configurator, monthly_ai_credits).

         2. Plans (Config): Versioned bundles mapping a plan ID to default capability limits (starter_v1, pro_v2).

         3. Tenant Overrides (Data): Per-customer exceptions (promotional trials, negotiated enterprise seat counts, grace periods) evaluated
            on top of the active plan.

      Grandfathering by Default: Never mutate an existing plan's limits in place if active subscribers are billed under old terms. Publish pro_v2
      for new sign-ups while keeping existing accounts bound to pro_v1.

1.3 Atomic Usage Metering & Quotas





For usage-based SaaS (API calls, WhatsApp messages, AI tokens, UAT captures), simple read-then-increment checks suffer race conditions
under burst concurrency.

      Reservation Pattern: Before starting an expensive operation (such as an LLM call or bulk export), atomically reserve estimated credits
      (UPDATE quota_ledgers SET remaining = remaining - $est WHERE tenant_id = $id AND remaining >= $est). Once the
      operation finishes, settle the delta (refund unused reserved credits or record exact overage).

      Hard vs. Soft Limits: Decide per capability whether hitting 100% triggers a hard block (HTTP 402/429, protecting your API bill) or a soft
      warning (alerting the founder while allowing grace overage so an enterprise checkout never halts mid-sale).

2. E-Commerce Core: Money Math, Inventory & State Machines
An e-commerce backend handles four unforgiving realities: multi-decimal currencies, concurrent buyers competing for scarce stock,
custom/configurable items, and asynchronous payment gateways.

2.1 The Iron Rule of Money (Zero Floating-Point Arithmetic)

IEEE-754 floating-point math (0.1 + 0.2 === 0.30000000000000004) corrupts tax calculations, discount splits, and daily settlement
reconciliations.

      Store Integer Minor Units + Currency Metadata: Persist every price, tax, discount, and subtotal as a 64-bit integer in the currency's
      smallest indivisible unit alongside its ISO-4217 code and exponent:

                                                                               amount_minor
                                                      Display Amount =
                                                                              10minor_unit_exponent
                                                                                                      ​




      Never Hardcode 2 Decimal Places ("Cents"): Global and regional commerce uses three distinct scales:

           0 decimals: JPY, KRW (1500 = ¥1,500)

           2 decimals: USD, EUR, SAR, AED, COP (1999 = $19.99)

           3 decimals: KWD, BHD, OMR (12500 = 12.500 KWD / 12,500 fils)

      Server-Side Price Authority: Treat cart totals, unit prices, and discount amounts sent from the browser as display hints only. At checkout
      creation, recompute every line item, custom option surcharge, shipping fee, and VAT/tax strictly on the server from authoritative catalog
      records.

      Immutable Order Snapshots: Once an order is created, snapshot the exact SKU title, unit price, tax rate, currency, and custom
      configuration JSON onto the order line item. Editing a product's price or deleting a variant tomorrow must never alter historical invoices or
      receipts.

2.2 Inventory Concurrency & Checkout Reservations

Classic SELECT stock FROM products followed by UPDATE products SET stock = stock - 1 guarantees overselling whenever two
customers click "Pay" in the same millisecond.

   1. Atomic Conditional Deduction: Execute stock reservation in a single atomic SQL statement:

      UPDATE inventory_items
      SET available_qty = available_qty - $1,
          reserved_qty = reserved_qty + $1
      WHERE sku = $2 AND available_qty >= $1
      RETURNING available_qty;

      If zero rows return, stock is exhausted—abort checkout immediately with a clear OUT_OF_STOCK error.

   2. TTL-Backed Reservations: Every reservation carries an expires_at timestamp (typically 10 to 15 minutes). A background sweep job
      releases abandoned checkout reservations back to available_qty if payment never settles, preventing bots or abandoned tabs from
      freezing inventory.

   3. Made-to-Order & Configurable Products (3D / Custom Builders): When selling bespoke goods (custom cakes, tailored furniture, print-
      on-demand), capacity is constrained by daily production slots rather than warehouse bins. Apply the exact same atomic reservation
      pattern to production_slots(delivery_date, max_units, booked_units) and store a validated JSON schema + checksum of the
      customer's configuration (dimensions, flavors, finishes, uploaded assets) alongside the order.

2.3 Decoupled Order & Payment State Machines

Never collapse payment status and fulfillment status into one messy status string—an order can be PAID and CANCELLED (awaiting refund), or
CASH_ON_DELIVERY (UNPAID) and OUT_FOR_DELIVERY. Track two explicit, code-enforced state machines:

stateDiagram-v2
    [*] --> DRAFT
    DRAFT --> PENDING_PAYMENT: Checkout Created\n(Stock/Slot Reserved)
    PENDING_PAYMENT --> EXPIRED: TTL Elapsed\n(Release Stock)
    PENDING_PAYMENT --> CONFIRMED: Verified Payment Webhook\nOR COD Approved
    CONFIRMED --> IN_PREPARATION: Kitchen / Warehouse Ack
    IN_PREPARATION --> DISPATCHED: Courier Handover
    DISPATCHED --> DELIVERED: Proof of Delivery
    CONFIRMED --> CANCELLED: Pre-Dispatch Cancel\n(Trigger Refund + Restock)
    DELIVERED --> RETURN_REQUESTED: Customer RMA
    RETURN_REQUESTED --> REFUNDED: Inspection Passed\n(Credit Note Issued)






  State Transition           Enforced Invariant (Outside AI)                         Side Effect Triggered via Outbox

  DRAFT to                   Server-recalculated total; atomic stock/slot
                                                                                     Create payment gateway intent with idempotency key.
  PENDING_PAYMENT            reservation succeeds.

  PENDING_PAYMENT to         Verified gateway HMAC webhook matches exact             Convert reserved_qty to sold; generate sequential tax
  CONFIRMED                  order_id, amount_minor, and currency.                   invoice; send WhatsApp/email confirmation.

  PENDING_PAYMENT to         Reservation TTL expired AND gateway reconciliation
                             confirms no pending capture.                            Atomically return reserved_qty back to available_qty.
  EXPIRED

                             Order has not yet reached DISPATCHED (or requires       Issue full/partial gateway refund with idempotency key;
  CONFIRMED to CANCELLED
                             supervisor override).                                   write ledger credit note.


3. Payment Reliability, Webhooks & Financial Ledgers
3.1 Webhook-First Fulfillment (Never Trust /checkout/success)

Browser redirects fail routinely—customers close mobile Safari mid-redirect, lose 4G signal after approving 3-D Secure or KNET/Apple Pay, or
tamper with query parameters (?status=paid).

      Rule 1: The /checkout/success page is purely a polling/status UX view. It never marks an order paid or activates a SaaS subscription.

      Rule 2: Fulfillment triggers strictly from the payment provider's server-to-server webhook (Stripe, Tap, MyFatoorah, PayTabs, Wompi)
      after verifying the raw-byte HMAC signature (SOP-SEC-002) and confirming that the paid amount and currency match the order record
      down to the exact minor unit.

      Rule 3 (Safety Net Reconciliation): Run a scheduled reconciliation worker every 5 to 15 minutes that queries the payment gateway API
      for any order stuck in PENDING_PAYMENT for more than 3 minutes, catching dropped or delayed webhooks automatically.

3.2 End-to-End Idempotency

Network retries happen on both sides of checkout.

      Client to Your API: The checkout button generates a UUID Idempotency-Key per cart attempt and disables double-clicks. Your backend
      stores (idempotency_key, request_hash, response_snapshot) in a unique-indexed table so double-taps return the original checkout
      session instead of charging twice.

      Gateway to Your API: Record every processed webhook event_id in a processed_webhook_events table with a UNIQUE primary key
      inside the same database transaction that updates the order status. If the gateway retries the same event 5 times, inserts 2 through 5 hit
      the unique constraint and return HTTP 200 OK with zero duplicate side effects.

3.3 Append-Only Double-Entry Ledger & Refunds

Never UPDATE orders SET total = 0 or delete rows when a customer requests a partial refund or chargeback—that destroys your audit trail
and breaks accounting exports.

      Record every monetary movement as immutable append-only ledger entries (CHARGE, GATEWAY_FEE, TAX_COLLECTED, REFUND,
      CHARGEBACK, PAYOUT) where debits and credits balance to zero.

      Issue refunds as new Credit Note records referencing the original invoice number, preserving sequential invoice numbering required by
      tax authorities (such as GCC VAT / ZATCA or Latin American e-invoicing rules).

      Run a nightly Settlement Reconciliation Check comparing your internal ledger's daily captured total against the payment gateway's
      settlement payout report; alert immediately on any variance greater than 0 minor units.

4. Business Automation Architecture (Low-Code + Pro-Code Hybrid)
Modern companies run on dozens of disconnected tools: storefront, accounting software, WhatsApp, email, CRM, Google Sheets, and shipping
couriers. Automation glues them together—but unarchitected automation turns into an unmaintainable web of silent failures.

4.1 The Low-Code vs. Pro-Code Split

  Layer              Best Tooling                What Belongs Here                                   What NEVER Belongs Here

                                                 Business-owner notifications,                       Payment verification math, cryptographic
  Low-Code           Power Automate, n8n,        Slack/Teams/WhatsApp alerts, CRM deal               HMAC checks, inventory locking, high-
  Orchestration      Azure Logic Apps, Make      updates, Google Sheets/Excel summaries,             throughput scraping, complex multi-step
                                                 approval routing, marketing drips.                  loops, or raw PII transformation.

                                                 Auth, money/ledger state machines, HMAC
                                                                                                     Hardcoding one-off sales-team email
  Pro-Code Core      TypeScript (Node/Edge),     webhook verification, PII redaction, idempotency
                                                                                                     templates or daily executive summary
  & Bridges          Rust, PostgreSQL/SQLite     tables, rate limiting, MCP servers, and clean
                                                                                                     formatting that non-engineers edit weekly.
                                                 domain events.


4.2 The Transactional Outbox Pattern (Zero Dropped Events)







One of the most common production bugs in SaaS and e-commerce is the Dual-Write Bug: saving an order to PostgreSQL and then calling
await fetch(n8nWebhookUrl) inside the same request handler. If the webhook times out or the server crashes right after the DB commit, the
customer paid—but the kitchen, warehouse, CRM, and WhatsApp bot never hear about it.

graph LR
    TX[Single ACID DB Transaction\n1. Update Order -> CONFIRMED\n2. Insert Row into outbox_events] --> DB[(Primary D
    DB --> RELAY[Outbox Dispatcher Worker\nPoll / LISTEN Pending Events]
    RELAY -->|HMAC-Signed POST\n+ Exponential Backoff + Jitter| DEST[Low-Code / CRM / WhatsApp\nPower Automate, n8n,
    RELAY -->|Fails After Max Retries| DLQ[Dead-Letter Queue\nAlert Ops + 1-Click Replay]

Mandatory Automation Reliability Rules:

   1. Atomic Event Capture: Write domain events (order.confirmed, subscription.upgraded, lead.captured) to an outbox_events
      table inside the exact same ACID transaction as the state change.

   2. Exponential Backoff With Jitter: When a downstream automation endpoint returns 429 or 5xx, retry with bounded exponential backoff
      plus random jitter (for example, 10s, 30s, 2m, 10m, 1h) so recovering servers are not crushed by synchronized retry storms.

   3. Dead-Letter Queue (DLQ) & Replay: After max retries (e.g., 5 attempts), move the event to DEAD_LETTER, alert engineering with the
      event_id and HTTP status, and expose a safe replay command once the downstream outage resolves.

   4. Infinite Loop Breakers: When syncing two systems bidirectionally (e.g., E-Commerce Store and ERP/CRM), tag every outbound
      mutation with origin_system and correlation_id. Receivers must ignore webhooks whose origin_system equals their own ID—
      otherwise System A updates System B, which fires a webhook back to System A indefinitely.

   5. Upsert by External Key: Every low-code or pro-code automation action must be idempotent—use UPSERT keyed on a stable business
      identifier (external_order_id, customer_email, invoice_number) rather than blind CREATE so replaying a failed run never duplicates
      records.

5. Applying AI Safely Inside SaaS, E-Commerce & Automation
Apply the Iron Boundary (SOP-ENG-001) ruthlessly: let deterministic code control every cent, stock count, and permission; deploy AI where
unstructured human input or multi-language scale creates real leverage.


  High-ROI Applied AI
                            Deterministic Guardrail Required                                       Measurable Business Outcome
  Use Case

  Bilingual (EN/AR)         Hybrid RAG grounded strictly in live catalog/policy snapshots; zero    Higher after-hours lead and checkout
  Storefront &              ability to invent discounts or alter prices; automatic escalation to   conversion; 50%+ reduction in repetitive
  WhatsApp Concierge        human agent for bespoke quotes.                                        order-status and delivery inquiries.

                            Customer describes a custom order via WhatsApp/chat; LLM               Cuts back-and-forth sales friction on
  Custom Product
                            extracts structured JSON validated strictly against product option     complex/configurable products without
  Spec Extraction
                            schemas before deterministic server pricing computes the quote.        risking pricing hallucinations.

                            Model extracts vendor, line items, and totals into structured JSON;
  Supplier Invoice &        deterministic code verifies sum(line_items) + tax ===                  Automates 80% of bookkeeping data entry
  Expense OCR Triage        invoice_total. Anything with a 1-minor-unit mismatch routes to a       with zero silent accounting errors.
                            human review queue.

  SaaS Churn &              Parallel AI worker summarizes weekly support tickets and flags
                                                                                                   Proactive account retention with zero
  Support Triage            frustrated enterprise tenants via signed webhook into CRM/Slack—
                                                                                                   autonomous mutation risk.
  Automation                strictly read-only with PII masked beforehand.


6. Operating Manual From an AI: How AI Breaks SaaS, E-Commerce & Automation
When coding commercial systems with an AI assistant, watch aggressively for these five expensive bugs that look completely clean during quick
demos and explode the week real customers pay:


  How AI Breaks
                            What It Looks Like in Practice                                  Human Engineering Counter-Measure
  Commercial Systems

                            AI uses JavaScript number dollars (price * 1.15) or             Enforce integer minor units +
  1. Float Money &
                            assumes every currency divides by 100, breaking                 minorUnitExponent in src/types.ts on Day 1
  Hardcoded Cents (/
                            KWD/BHD/OMR (3 decimals) and creating 1-fils/1-cent             and write unit tests covering USD (2), KWD (3), and
  100)
                            invoice mismatches.                                             JPY (0).

                            AI writes POST /api/orders accepting { items, total }           Server recalculates 100% of prices from DB
  2. Fulfilling Orders on
                            from the React cart and marks the order paid inside             SKUs; fulfillment executes exclusively inside
  Client Redirects &
                            /checkout/success. Attackers submit total: 1 or drop            verified server-to-server webhooks plus
  Client Totals
                            connections before redirect.                                    reconciliation polling.

                                                                                            Use single-statement conditional SQL updates
                            AI generates if (product.stock >= qty) { await
  3. Read-Then-Write                                                                        (WHERE available_qty >= $qty) plus TTL
                            db.update(stock - qty) } outside an atomic lock, letting
  Inventory Overselling                                                                     checkout holds and test under concurrent
                            two concurrent buyers purchase the last item.
                                                                                            Promise.all() pressure.

  4. Dual-Write Fire-       AI puts await sendEmail() and await                             Implement the Transactional Outbox
  and-Forget                fetch(crmWebhook) right after db.insert(order). When            (outbox_events in the same SQL transaction) with







  How AI Breaks
                           What It Looks Like in Practice                                  Human Engineering Counter-Measure
  Commercial Systems
  Automations              SMTP or the CRM blips, the order saves silently with zero       retry backoff, DLQ alerting, and idempotent replay.
                           notification or retry.

                                                                                           Use capability-based entitlements and enforce
  5. Hardcoded Plan        AI checks if (user.plan === 'pro') across 15
                                                                                           PostgreSQL RLS (or centralized tenant-scoped
  Names & Missing          components and forgets WHERE tenant_id = $1 on one              repositories) backed by automated cross-tenant
  Tenant Filters           secondary analytics endpoint.                                   IDOR tests.


7. Commercial Operations Sign-Off Gate
No SaaS billing engine, e-commerce checkout, or business automation pipeline enters production until every applicable gate passes with
automated test evidence:

      [ ] Tenant Isolation Proven: Every query, cache key, and RAG index enforces tenant_id from verified auth credentials; cross-tenant
      read/write IDOR tests pass at 100%.

      [ ] Capability Entitlements Active: Feature access and usage quotas check capability flags and atomic reservation ledgers—zero
      hardcoded plan-name branching in business logic.

      [ ] Zero-Float Multi-Currency Math: All prices, taxes, discounts, and ledger rows use integer minor units with explicit ISO-4217 currency
      codes and exponents (verified for 0-, 2-, and 3-decimal currencies).

      [ ] Server Price Authority & Immutable Snapshots: Checkout recalculates every total server-side and snapshots line items/custom
      configs immutably onto the order record.

      [ ] Atomic Inventory & Slot Locking: Concurrent checkout stress tests confirm zero overselling; abandoned reservations expire
      automatically via TTL sweep.

      [ ] Webhook-First Payment & Reconciliation: Orders fulfill strictly via raw-byte HMAC-verified webhooks (with event_id unique
      deduplication) backed by a scheduled gateway reconciliation job.

      [ ] Append-Only Financial Ledger: Refunds and cancellations emit immutable credit notes/ledger entries; daily settlement reconciliation
      alerts on any non-zero variance.

      [ ] Outbox, Backoff & Loop Breakers: Business automations dispatch from a transactional outbox with exponential backoff + jitter, DLQ
      alerting, origin_system loop breakers, and idempotent upserts.
