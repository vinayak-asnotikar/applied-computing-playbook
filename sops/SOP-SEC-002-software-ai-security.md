# Software & AI Security Architecture — recovered draft

> Archival transcript extract, lines 35742–36096. Page headers removed; bidi controls and credential/contact examples sanitized where present. Some prose, tables and code snippets are clipped or print-damaged. Original claims, figures, legal statements and technical prescriptions are unverified historical draft content, not approved operational or compliance guidance. Do not execute embedded examples or rely on release criteria without independent review.

Document ID: SOP-SEC-002 | Version: 1.0 | Scope: Applications, APIs, Browser Extensions, Cloud Infrastructure, Supply Chain & AI/Agentic
Systems

Core Thesis: Never trust the perimeter, never trust user input, and never trust a probabilistic model to enforce a security boundary. Security is
an architectural invariant verified in code, not a policy written in English.

Traditional cybersecurity assumed that code and data lived in separate lanes—SQL injection and XSS happened when data accidentally
crossed into the code lane. AI collapses that wall permanently. Inside an LLM, system instructions (code) and user prompts or retrieved
documents (data) are concatenated into the exact same token stream. Securing modern software therefore requires combining classical zero-
trust engineering with an explicit containment architecture around every model and agent.







1. Security First Principles & Threat Modeling
Every system—before a single production endpoint is exposed—must pass a 20-minute threat model using STRIDE + AI-Specific Attack
Vectors. Security is layered so that any single control failing never causes a total breach.

graph TB
    L1[Layer 1: Edge & Transport\nTLS 1.3, Rate Limiting, Payload Caps, CORS, CSP]
    L2[Layer 2: Identity & Tenant Isolation\nAuthN, RBAC, BFF Proxy, Constant-Time Auth, Row-Level Scope]
    L3[Layer 3: Application & API Boundary\nSchema Validation, Parameterized SQL, SSRF Guard, HMAC Webhooks]
    L4[Layer 4: AI & Agent Containment\nInput Normalization, Prompt Shield, Nonce RAG Tags, Scoped MCP Tools]
    L5[Layer 5: Data & Egress Governance\nClient + Server PII Scrubbing, Canary Checks, Allowlist Output Rendering]
    L6[Layer 6: Supply Chain & Runtime\nLocked Checksums, Non-Root Containers, Secret Isolation, Audit Logs]

     L1 --> L2 --> L3 --> L4 --> L5 --> L6

Mandatory Threat Model Matrix (Run Before Architecture Sign-Off)

  Threat Class      Classical Software Vector        AI / Agentic Vector                       Mandatory Architectural Control

                    Stolen session cookie, forged    Spoofed chat-template tokens              Asymmetric/HMAC signature verification, strict
  Spoofing
                    webhook, alg: none JWT           (im_start, SYS), fake MCP tool caller     token validation, delimiter neutralization

                    SQL injection, mass              Poisoned RAG document, indirect           Parameterized queries, strict Zod/Serde
  Tampering
                    assignment, MITM downgrade       prompt injection in scraped webpage       schemas, randomized nonce context wrapping

                    Unlogged admin deletes,          Autonomous agent executing silent         Immutable correlation-ID audit trails, per-
  Repudiation
                    shared root credentials          CRM/email mutations                       actor/per-agent credentials

                    IDOR cross-tenant read, raw      System prompt extraction, cross-tenant    Row-level tenant scoping before retrieval, PII
  Info Disclosure
                    stack traces, secret in logs     vector retrieval, PII sent to cloud LLM   egress firewall, secret redaction

  Denial of         Fixed-window burst spikes,       Token-exhaustion prompts ("sponge         Weighted sliding-window rate limits, hard
  Service           ReDoS, giant JSON bodies         inputs"), infinite agent tool loops       byte/token ceilings, max tool-hop caps

  Elevation of      Broken RBAC, SSRF to cloud       Confused Deputy agent calling write       Enforce user permissions outside the LLM on
  Privilege         metadata IP                      tools on behalf of low-privilege user     every tool/API execution


2. Identity, Access Control & Multi-Tenant Isolation
Most severe real-world breaches are not exotic zero-days; they are Broken Object Level Authorization (IDOR) and leaked API keys.

2.1 Authentication & Credential Standards

      Password Storage: Use Argon2id (minimum 64 MiB memory, 3 iterations) or scrypt. Never use SHA-256, MD5, or unsalted hashes for
      passwords.

      Session Tokens & API Keys: Generate keys with at least 256 bits of CSPRNG entropy (crypto.randomBytes(32) or
      crypto.getRandomValues). Store only the SHA-256 hash of API keys in the database—never plaintext—and compare secrets exclusively
      via constant-time equality (crypto.timingSafeEqual).

      JWT Hardening: Explicitly pin allowed algorithms (e.g., EdDSA or RS256—never accept alg: none or trust the token header to pick HMAC
      vs. RSA), enforce short access-token TTLs (5 to 15 minutes), validate iss, aud, and exp, and keep refresh tokens in HttpOnly, Secure,
      SameSite=Lax cookies.

      Zero Frontend Secrets (The BFF Rule): Browser JavaScript, mobile apps, and public widgets are hostile environments. Never embed
      workspace API keys, LLM provider keys, or webhook secrets in client code. Always route browser requests through a server-side
      Backend-for-Frontend (BFF) Proxy that holds credentials securely and enforces an explicit allowlist of actions.

2.2 Authorization & Multi-Tenant Boundaries
      Deny by Default: Every route and tool requires explicit authentication and permission checks. Public endpoints must be opt-in and
      explicitly documented.

      Tenant Scope at the Data Layer: Never filter tenant records in application memory or in an LLM prompt. Every SQL query, vector index
      lookup, and cache key must be hard-scoped by workspace_id / tenant_id derived exclusively from the verified auth session—never
      from a request body parameter.

      No Self-Reported Identity: Ignore userId or role fields sent inside a JSON request payload unless validated against the authenticated
      token's claims.

3. Application, API, Webhook & Browser Security
3.1 API & Input Hardening

      Strict Schema Parsing at the Edge: Validate every inbound HTTP body, query param, and header against a strict schema (Zod, JSON
      Schema, or Rust Serde) that strips unknown fields by default (defeating mass-assignment bugs like injecting "isAdmin": true).

      Hard Payload & Timeout Ceilings: Reject oversized HTTP bodies at the stream layer (e.g., 256 KB to 1 MB cap) before JSON.parse()
      runs, and attach an AbortController timeout to every outbound network call.





      Parameterized Queries Only: Never interpolate variables into SQL, shell commands, or FTS5 match strings. For SQLite FTS5, quote and
      escape operator characters (-, :, *, NEAR) before executing MATCH.

      SSRF Defense (Outbound Fetch Guard): Any server feature that fetches a user-supplied URL (webhooks, crawlers, link previews) must
      parse the URL strictly, allow only http: / https:, block cloud metadata IPs (169.254.169.254, fd00:ec2::254,
      metadata.google.internal), and block private RFC 1918 / loopback ranges (127.0.0.0/8, 10.0.0.0/8, 172.16.0.0/12,
      192.168.0.0/16, ::1) after DNS resolution to defeat DNS rebinding.

      Weighted Sliding-Window Rate Limiting: Avoid naive fixed-window counters (which permit 2x burst spikes at minute boundaries). Use
      weighted two-window sliding counters or token buckets returning standard RateLimit-Limit, RateLimit-Remaining, RateLimit-
      Reset, and Retry-After headers.

3.2 Webhook Security (Inbound & Outbound)

      Verify Against Raw Wire Bytes: Compute HMAC-SHA256 signatures over the untouched raw Buffer received from the socket—never
      over JSON.stringify(req.body), which alters whitespace, Unicode escapes, or key order.

      Replay Window Enforcement: Bind a Unix timestamp into the signed payload (t=1732620000,v1=...) and reject deliveries older than 5
      minutes.

      Idempotency Keys: Track platform message/delivery IDs (wamid, update_id, X-Delivery-ID) in a bounded deduplication cache so
      retries never trigger duplicate replies, tickets, or financial charges.

3.3 Web Frontend & Manifest V3 Browser Extension Security

      Zero innerHTML Policy: Render untrusted strings, API responses, and AI replies using document.createElement() and .textContent.
      When rich Markdown rendering is required, pass HTML through an allowlist sanitizer (or compiled Rust WASM sanitizer) that strips event
      handlers and defeats entity-obfuscated javascript: / data: URIs.

      Shadow DOM & Strict CSP: Isolate injected browser extension HUDs and third-party widgets inside a ShadowRoot so host page styles
      cannot hijack controls. Route extension API requests through the MV3 Background Service Worker rather than weakening host-page
      Content-Security-Policy.

      Minimum Extension Permissions: Never request broad *://*/* host permissions when activeTab plus explicit API origins
      ([https://api.yourdomain.com/](https://api.yourdomain.com/)*, [http://127.0.0.1/](http://127.0.0.1/)*) suffice. Treat
      local developer tools and webhook inspectors as XSS targets too—never render captured third-party webhook payloads as raw HTML.

4. AI, LLM, RAG & Agentic Security Architecture
Every AI-powered feature inherits OWASP Top 10 for LLM Applications risks. Defense requires six non-negotiable runtime layers.

graph LR
    IN[Untrusted User / RAG Text] --> S1[1. Canonical Normalizer\nNFKC, Zero-Width, Homoglyphs,\nU+E0000 Tag & Base6
    S1 --> S2[2. Prompt Shield\nWeighted Injection & Delimiter Guard]
    S2 --> S3[3. PII Egress Firewall\nLuhn Cards, Emails, Phones, Secrets]
    S3 --> S4[4. Nonce Context Isolation\nRandomized Per-Request Boundary Tags]
    S4 --> LLM[Scoped LLM / Local Model]
    LLM --> S5[5. Governed Tool / MCP Gate\nUser RBAC + Idempotency + Hop Cap]
    LLM --> S6[6. Output & Canary Gate\nCanary Check + Schema + XSS Sanitizer]

4.1 Defeating Obfuscated Prompt Injection (Direct & Indirect)

      Canonicalize Before Scanning: Attackers trivially bypass naive ASCII regexes using zero-width spaces (U+200B), BiDi right-to-left
      overrides (U+202E), Cyrillic/Greek homoglyphs, invisible Unicode Tag smuggling (U+E0000–U+E007F), and Base64-encoded payloads.
      Run a deterministic normalizer first, then score risk on both the visible canonical text and decoded hidden layers.

      Randomized Nonce Delimiters: Never wrap retrieved RAG chunks, scraped webpages, or emails in static tags like untrusted_data—
      an attacker simply puts a fake closing tag inside the webpage. Generate a cryptographically random per-request hex nonce for every
      untrusted block, escape any accidental collision inside the content, and neutralize raw chat-template control tokens.

4.2 RAG & Knowledge Base Security

      Permission-Filtered Retrieval (Pre-Filtering): Apply the authenticated user's RBAC/tenant ACL inside the vector/BM25 query before
      chunks are returned. Never retrieve confidential HR or finance docs and ask the LLM "don't mention anything the user shouldn't see."

      Document Ingestion Hygiene: Scrub PII and API secrets at ingestion time (before indexing into SQLite/Postgres/vector stores) and scan
      ingested pages for indirect prompt-injection payloads so one poisoned public webpage cannot hijack future customer conversations.

4.3 Agentic & Model Context Protocol (MCP) Governance

When an AI can invoke tools (sending emails, updating CRM records, firing webhooks, querying databases), a successful prompt injection
escalates from "bad text" to Remote Action Execution.

      Solve the Confused Deputy Problem: Every MCP server and tool endpoint must verify the calling human's identity and workspace
      permissions in server code. An agent must never inherit a global super-admin key.

      Read vs. Write Split: Separate read-only discovery tools (search_kb, list_tickets) from state-mutating tools (refund_order,
      send_email, dispatch_webhook). Public sandboxes must expose read-only tools exclusively.

      Human-in-the-Loop Approval Gates: Irreversible actions (money movement, deletions, external broadcasts, permission changes)
      require an explicit out-of-band human confirmation click—never autonomous execution from untrusted text.






      Loop & Budget Caps: Enforce a hard maximum tool-call count per user turn (e.g., 5 hops) and a hard token/dollar ceiling per workspace
      per hour.

4.4 Egress Privacy & Output Containment
      Deterministic PII Scrubbing Before External Inference: Redact API tokens/JWTs, emails, international/regional phone numbers (e.g.,
      GCC +965, +971, +966), national IDs, and Luhn-validated payment cards before payloads leave your server (and ideally client-side inside
      extensions before crossing the wire at all).

      System Prompt Canaries: Embed a random non-guessable canary token in confidential system prompts and block/alert immediately if
      any outbound model response contains it.

      Treat LLM Output as Untrusted Input: Never pass model-generated SQL, shell commands, URLs, or HTML directly to an interpreter or
      DOM without strict validation and allowlist sanitization.

5. Cryptography, Secrets & Supply-Chain Security
5.1 Approved Cryptographic Primitives

Never invent custom encryption or encoding schemes. Standardize on:

      Symmetric Encryption at Rest: AES-256-GCM or ChaCha20-Poly1305 with unique CSPRNG nonces per encryption.

      Signing & Webhooks: HMAC-SHA256 (shared secret) or Ed25519 (asymmetric).

      Hashing (Non-Password): SHA-256 or BLAKE3.

      Runtime Portability: Prefer the standard Web Crypto API (crypto.subtle) in TypeScript so code runs identically across Node.js 20+,
      Cloudflare Workers, Vercel Edge, and browsers with zero polyfills.

5.2 Secret Hygiene & Zero-Leak Diagnostics
      Fail-Fast Env Validation: Validate all environment variables at startup using strict schemas that block client-exposed prefixes
      (NEXT_PUBLIC_, VITE_, EXPO_PUBLIC_) on secret keys.

      Masking Even on Crash: Startup summaries, validation errors, and exception logs must replace secret values with [REDACTED (N
      chars)]. A failed validation check must never echo a live API key into CI logs.

      Rotation Without Downtime: Support dual-key verification (currentSecret and previousSecret) on webhooks and workspace tokens
      during rotation windows.

5.3 Software Supply-Chain Hygiene

      Minimize Runtime Dependencies: Every transitive dependency is unreviewed third-party code running with your server's credentials.
      Favor native runtime APIs (node:crypto, node:http, node:util parseArgs, Web Crypto, Rust std) over bulky micro-libraries.

      Lockfile Integrity Gates in CI: Audit Cargo.lock and package-lock.json on every pull request—block cleartext http:// registries,
      unapproved mirrors, missing SHA-256/SRI integrity hashes, known SemVer advisories, and unnecessary duplicate version bloat.

      Pin CI Actions & Base Images: Pin Docker images and GitHub Actions to immutable digests or exact verified tags, never floating
      :latest tags in production.

6. Infrastructure, Cloud & Regional Data Residency
      Least-Privilege Runtime Containers: Use multi-stage builds where compilers, dev dependencies, and build secrets stay in the builder
      stage. Run final containers as a non-root user (USER node or USER 65532), with read-only root filesystems where possible, binding
      internal services exclusively to private bridge networks (never exposing port 8787 or databases directly to the public internet).

      TLS Termination & Security Headers: Terminate TLS 1.3 at a hardened reverse proxy (e.g., Caddy or cloud WAF) enforcing Strict-
      Transport-Security, X-Content-Type-Options: nosniff, Referrer-Policy, and stripped Server banners.

      Regional Data Residency (GCC / EU Compliance): Abstract model and storage providers behind environment-configured adapters so
      regulated clients (finance, real estate, government, healthcare) can pin inference strictly to regional zones (e.g., Azure UAE North / Qatar
      Central), private VPCs, or air-gapped local models (Ollama / vLLM / embedded Rust + SQLite) with zero code rewrites.

7. Security Observability & Incident Response Playbook
Security controls you cannot observe will silently degrade.

7.1 What to Log (And What to Never Log)

      Log Always (Structured JSON): Timestamp, requestId, workspaceId, actor/channel, route/tool name, HTTP status, latency,
      promptGuardBlocked, piiRedactionsCount, webhookSignatureValid, and rate-limit drops.

      Never Log: Raw Authorization headers, cookies, passwords, unmasked PII, full raw webhook secrets, or unredacted customer prompts
      containing sensitive fields.

7.2 The 5-Step Security Incident Playbook
When an anomaly fires (e.g., canary leak alert, sudden token spend spike, unauthorized MCP call, or leaked credential):





   1. Contain Immediately (Under 15 Minutes): Revoke compromised API keys/sessions, flip the affected workspace or tool endpoint to read-
      only or maintenance mode, and block abusive IP/tenant keys at the edge.

   2. Preserve Evidence: Snapshot structured audit logs, webhook delivery headers, and container state before restarting or wiping instances.

   3. Assess Blast Radius: Identify exactly which workspaceIds, records, or external webhooks were touched during the exposure window
      using correlation IDs.

   4. Eradicate & Patch: Rotate all potentially exposed secrets (API keys, webhook HMAC secrets, DB credentials), patch the root cause, and
      add an automated regression test reproducing the exact exploit vector.

   5. Blameless Post-Mortem: Document the timeline, root cause, detection gap, and permanent guardrail added—and fold any new AI attack
      payload directly into the golden adversarial eval suite.

8. Operating Manual From an AI: Where AI Creates Security Vulnerabilities
Using an AI coding assistant increases development speed, which also increases the speed at which subtle vulnerabilities can enter a
codebase. Watch actively for these five recurring AI security mistakes:


  AI Security Blind
                         How It Sneaks Into Code                                            Human Security Counter-Measure
  Spot

  1. String === on       AI often writes if (sig === expected) instead of constant-         Mandate crypto.timingSafeEqual with explicit
  Secrets &              time comparison, or hashes JSON.stringify(req.body)                byte-length checks and raw Buffer verification in
  Signatures             instead of raw bytes.                                              code review.

                         To make a local demo "just work," AI frequently inserts Access-
                                                                                            Restrict CORS, extension host permissions, and
  2. Convenience         Control-Allow-Origin: * alongside credentials,
                                                                                            loopback defaults (127.0.0.1) explicitly; require
  Wildcards              host_permissions: ["<all_urls>"], or 0.0.0.0 bindings on           opt-in flags for non-loopback targets.
                         dev tools.

                         When asked to "make sure users can only see their own data,"       Enforce the Iron Boundary: every access-control
  3. Prompt-Only
                         AI often appends "Never show another tenant's data" to the         check must live in typed server code or SQL
  Enforcement
                         system prompt instead of fixing the database query.                WHERE clauses.

  4. Unbounded                                                                              Enforce linear-time regexes and hard byte caps
                         AI generates nested quantifier regexes vulnerable to ReDoS and
  Regex & Stream                                                                            (e.g., 512 KB–1 MB) on every HTTP request
                         Buffer.concat(chunks) loops with no max byte limit.
  Reads                                                                                     reader.

  5. Outdated /          AI may suggest deprecated crypto (createCipher, MD5, old           Audit every crypto primitive, auth flow, and
  Hallucinated           WCAG/JWT snippets) or skip DNS-rebinding checks on URL             outbound fetcher against Section 3 and Section 5
  Security Defaults      fetchers.                                                          of this SOP before merging.


9. Security Release Sign-Off Gate
No software service, browser extension, bot, or AI agent moves to production until every applicable check passes with automated test evidence:

      [ ] Auth & Isolation: All non-public endpoints authenticate with constant-time verification; all DB, cache, and RAG queries hard-scope by
      workspace_id from verified credentials.

      [ ] Zero Client Secrets: Verified via build output scan that zero API keys, DB URLs, or webhook secrets appear in browser HTML, JS
      bundles, or public repos.

      [ ] Input & SSRF Hardening: Strict schema validation strips unknown keys; request body size caps are active; outbound URL/webhook
      fetchers block metadata and internal IPs.

      [ ] Webhook & Bot Hygiene: Inbound signatures verify against raw wire bytes with replay windows and idempotent message-ID
      deduplication.

      [ ] AI Containment Active: Input normalizer (zero-width, homoglyphs, Unicode Tags, Base64), prompt shield, randomized nonce RAG
      wrapping, and outbound PII/Luhn scrubbing are tested end-to-end.

      [ ] MCP & Tool Least Privilege: Read and write tools are separated; mutating tools enforce user RBAC, idempotency keys, and max hop
      limits.

      [ ] XSS & Output Safety: Zero raw innerHTML on dynamic/AI data; Shadow DOM isolation for injected UIs; strict CSP and security
      headers on reverse proxy.

      [ ] Supply Chain & Runtime: Lockfiles pass offline security/checksum audit; containers run non-root with private internal networking and
      masked error logs.
