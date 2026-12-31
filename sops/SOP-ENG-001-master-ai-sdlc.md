# Master AI-SDLC — recovered draft

> Archival transcript extract, lines 34319–34747. Page headers removed; bidi controls and credential/contact examples sanitized where present. Some prose, tables and code snippets are clipped or print-damaged. Original claims, figures, legal statements and technical prescriptions are unverified historical draft content, not approved operational or compliance guidance. Do not execute embedded examples or rely on release criteria without independent review.

Document ID: SOP-ENG-001 | Version: 2.0 | Scope: Full-Stack Systems, Applied AI & Enterprise Software

Core Thesis: Probabilistic intelligence belongs inside bounded pipelines. Deterministic code owns truth, money, identity, and state.

Software engineering changed permanently the day a non-deterministic reasoning engine entered both the IDE and the production runtime.
Most teams fail with AI because they bolt LLMs onto traditional workflows without redrawing the boundary between human judgment,
deterministic code, and probabilistic inference.

This SOP defines how to architect, build, verify, ship, and maintain production software across all five relationships with AI: building with AI,
embedding AI inside software, building infrastructure for AI, operating in parallel with AI, and deciding what must remain strictly
outside AI.






1. The Five Topologies of AI Engineering
Before writing a specification, classify which topologies your project touches. Most serious business systems combine at least three.

graph TB
    OUT[5. OUTSIDE AI\nAuth, Permissions, Billing, Ledgers,\nSchema Contracts, PII Scrubbing]
    WITH[1. WITH AI\nSpec-First Coding, Refactoring,\nTest Generation, Code Review]
    PAR[4. IN PARALLEL WITH AI\nAsync Agents, Background Audits,\nHuman-on-the-Loop Queues]
    IN[2. AI INSIDE SOFTWARE\nGrounded RAG, Classification,\nBilingual Synthesis, Structured Extraction]
    FOR[3. BUILT FOR AI\nMCP Servers, Idempotent Tool APIs,\nEval Harnesses, Context Packers]

     OUT -->|Enforces Hard Invariants| IN
     OUT -->|Enforces Access Control| FOR
     WITH -->|Builds & Hardens| OUT
     WITH -->|Builds & Hardens| IN
     PAR -->|Audits & Verifies| WITH
     FOR -->|Exposes Safe Actions To| IN


  Topology         Definition                                Primary Risk                              Engineering Mandate

                   Using AI in the IDE/terminal to           Slop & Context Rot: Unread                Humans own architecture, contracts, and
  1. Building
                   scaffold, refactor, debug, and test       abstractions, subtle logic bugs, silent   every merged line. AI drafts; humans
  WITH AI
                   code.                                     dependency bloat.                         verify.

                   Embedding LLMs, embeddings, or            Hallucination & Latency: Invented         Ground every claim in verified data,
  2. AI INSIDE
                   vision models directly into runtime       prices/policies, prompt injection,        constrain outputs to schemas, and ship
  Software
                   product flows.                            runaway API bills.                        non-LLM fallbacks.

                   Designing APIs, MCP servers, CLIs,        Ambiguous Tooling: Agents misread         Strict typed schemas, idempotent writes,
  3. Building
                   and docs meant to be consumed by AI       vague endpoints, trigger destructive      self-explanatory error messages, and
  FOR AI
                   agents.                                   side effects, or loop.                    scoped permissions.

  4. In            Running AI agents asynchronously          Alert Fatigue & Drift: Agents flooding    Clear trigger boundaries, read-only
  PARALLEL         alongside human workflows (PR             teams with low-signal noise or stale      defaults, confidence thresholds, and
  With AI          audits, triage, docs, QA).                changes.                                  explicit human approval gates.

                   Systems and invariants that must          Catastrophic Trust Failure:               Keep 100% deterministic in
  5. Strictly
                   never depend on probabilistic             Bypassed RBAC, wrong financial            compiled/typed code with unit tests and
  OUTSIDE AI
                   inference.                                math, leaked customer PII.                zero LLM calls in the critical path.


2. The Iron Boundary: Within AI vs. Outside AI
If an engineering team remembers only one rule from this document, make it this table. Never ask a probabilistic model to enforce a
deterministic invariant.


  Responsibility                Placement         Why

                                                  An LLM can always be socially engineered or prompt-injected into bypassing a rule stated
  Authentication, RBAC &        Strictly
                                                  only in a system prompt. Enforce permissions in middleware and database queries before
  Tenant Isolation              OUTSIDE AI
                                                  retrieval even runs.

  Financial Math, Pricing,      Strictly          Language models predict probable tokens, not exact arithmetic. Compute totals in code; let
  Tax & Inventory               OUTSIDE AI        the LLM explain the verified numbers.

  PII Masking & Secret          Strictly          Redact emails, payment cards (Luhn-checked), national IDs, phone numbers, and API tokens
  Redaction                     OUTSIDE AI        deterministically before text leaves your boundary.

  State Machines &              Strictly          Valid transitions (e.g., draft to approved to paid) belong in code. The AI may propose a
  Approval Transitions          OUTSIDE AI        transition; code decides whether it is legal.

  Unstructured Input                              Translating messy human emails, bilingual voice notes, or support tickets into structured
                                WITHIN AI
  Understanding                                   intent and typed JSON.

  Cross-Document                                  Summarizing retrieved records, drafting customer replies grounded in verified chunks, or
                                WITHIN AI
  Synthesis & Drafting                            generating bilingual (e.g., English/Arabic) explanations.

                                                  Classifying urgency, detecting customer frustration, or selecting which governed tool to
  Fuzzy Routing & Triage        WITHIN AI
                                                  invoke—bounded by an explicit allowlist.

      The Litmus Test: Ask "If this step is wrong 2% of the time, is the consequence a minor UX annoyance or a security/financial
      incident?" If it is a security, legal, or financial incident, it belongs outside AI.

3. The 7-Stage AI-SDLC
Stage 0: Economic & Necessity Gate (Before Architecture)
Most wasted AI projects fail on day one because nobody checked whether an LLM was actually required. Before opening an IDE, complete a 1-
page Architecture Decision Record answering five gates:





   1. The Non-AI Baseline: Can deterministic code, SQLite FTS5, a regex/parser, or a standard webhook solve 85% of this problem for zero
      token cost? If yes, build the deterministic layer first.

   2. Compute & Residency Tiering: Map every step to the cheapest hardware tier that satisfies privacy laws:

           Tier 1 (Client / Edge): Browser extension, WebAssembly, WebGPU — $0 marginal server cost, zero data egress.

           Tier 2 (Commodity CPU): Rust binaries, Node/TypeScript services, embedded SQLite FTS5 — sub-10ms latency, pennies per day.

           Tier 3 (Regional / Local GPU or Frontier API): Self-hosted Ollama/vLLM, regional cloud endpoints (e.g., Azure UAE North / Qatar
           Central), or frontier APIs — reserved strictly for sanitized reasoning.

   3. Unit Economics Ceiling: Calculate worst-case cost at 3x expected traffic:

                                                                     Avg Input Tokens         Avg Output Tokens
                     Monthly Inference Cost = Requests × (                            ⋅ Pin +                   ⋅ Pout )
                                                                           106                       106
                                                                                           ​    ​                          ​     ​




      If unit economics collapse under 3x load, redesign with caching, smaller models, or extractive fallbacks before coding.

   4. Failure Mode Contract: Define the exact fallback when the LLM times out, returns invalid JSON, or refuses. Production software never
      hangs because an upstream model provider had a 30-second hiccup.

Stage 1: Contract-First & AI-Legible Architecture

Codebases built for human-plus-AI collaboration require stricter structural discipline than legacy repos, because coding agents degrade rapidly
when files bloat into 1,500-line monoliths.

      Hard Modularity Ceiling: Keep source modules focused and under 250 lines wherever practical. Large files bloat attention windows,
      increase silent edit regressions, and hide coupling.

      Mandatory 3-Line Module Header: Every source file begins with three concise lines stating Purpose, Exports, and Dependencies. Both
      new engineers and coding agents can map the entire architecture by scanning file headers without loading full implementations.

      Contracts Before Implementation: Define shared TypeScript interfaces, Zod schemas, Rust structs, or JSON Schemas first
      (src/types.ts or schema.json). Lock down request/response shapes before generating any business logic.

      Provider Abstraction Layer: Never scatter raw vendor SDK calls across 20 files. Route all inference through a single adapter interface
      (LlmProvider) accepting an OpenAI-compatible endpoint, model ID, timeout, and abort signal. Switching from cloud to local Ollama or
      regional Azure must be a 1-line environment variable change.

      Context-Clean Repository Layout: Maintain a living ARCHITECTURE.md (under 2 pages) documenting invariants, banned patterns,
      directory ownership, and test commands so every human and AI session starts from the same ground truth.

Stage 2: Building WITH AI & IN PARALLEL (The Anti-Slop Protocol)
Working with an AI coding partner multiplies output only when you control scope and verification. Unsupervised "vibe coding" generates
plausible-looking code that hides race conditions, security flaws, and dead abstractions.

How to Work With AI Effectively

   1. Spec First, Code Second: Never prompt "build me a webhook service." Prompt with explicit contracts, failure cases, security constraints,
      and file boundaries: "Implement verifySignature(rawBody: Buffer, header: string, secret: string) using
      crypto.timingSafeEqual over raw bytes, returning false on length mismatch without throwing."

   2. Small-Diff Discipline: Request one module or one vertical slice at a time. Run the compiler and unit tests after every slice. Never accept
      a 12-file diff you have not mentally traced.

   3. The Zero-Unread-Lines Rule: If you cannot explain what a function does, why a regex has a specific boundary, or how an error path
      terminates, do not merge it. You own the pager at 2 AM; the AI does not.

   4. Kill Premature Abstraction: AI models love generating unnecessary factory classes, wrapper interfaces for single implementations, and
      defensive boilerplate. Delete anything that does not serve a concrete current requirement.

   5. Fresh Context Per Task: Long chat threads accumulate contradictory assumptions ("context rot"). Once a feature is tested and
      committed, start a clean session seeded only with the current file contracts and the next task.

How to Work In Parallel With AI

Structure parallel human + AI execution around asymmetry of cost: humans excel at architecture, trade-offs, and taste; AI excels at exhaustive
mechanical sweeps.


  Workstream          Human Role                               Parallel AI Role                                  Synchronization Point

                      Designs schema, state machine, and       Drafts edge-case unit tests, boundary fixtures,   Both meet at npm test /
  Feature Delivery
                      core invariant logic.                    and mock servers concurrently.                    cargo test before commit.

                                                               Runs static scans for hardcoded secrets,
  Security &          Threat-models business logic and                                                           Automated CI gate + human
                                                               innerHTML XSS, unvalidated redirects, and
  Review              authorization paths.                                                                       sign-off.
                                                               schema breaks.

  Documentation       Records real bugs encountered,           Drafts API tables, Mermaid diagrams, and          Human edits out every word of
                      architectural trade-offs, and business   OpenAPI/MCP schemas from verified source          fluff before publish.







  Workstream           Human Role                                Parallel AI Role                                       Synchronization Point
                       context.                                  files.

                                                                 Summarizes log clusters, drafts bilingual UAT
                       Investigates root causes and                                                                     Human approves before any
  Operations / QA                                                tickets from masked captures, proposes
                       customer impact.                                                                                 production mutation.
                                                                 reproduction scripts.


Stage 3: Building AI INTO Software (Runtime Engineering)
When AI runs inside your live product, engineer it as an unreliable external network dependency—because that is exactly what it is.

   1. Hybrid Grounding Over Pure Vectors: Pure vector search misses exact product SKUs, error codes (ERR-500), and proper nouns. Pair
      BM25 lexical search (with language-specific normalization—for example, stripping Arabic diacritics and unifying Alef/Yeh variants
      alongside English stemming) with dense vector search, merged via Reciprocal Rank Fusion (k = 60).

   2. Prompt Caching by Design: Order every runtime prompt from most static to most volatile:

          1. Immutable system rules and output schema (cached).

          2. Stable workspace/tenant policy docs (cached).

          3. Retrieved RAG chunks wrapped in randomized nonce tags (semi-dynamic).

          4. Current user query (volatile).

   3. Strict Structured Outputs: Whenever downstream code consumes an LLM output, enforce JSON Schema / constrained decoding and
      validate the parsed object with a strict runtime validator (Zod / Serde). If validation fails, retry once with the exact schema error; if it fails
      twice, route to the deterministic fallback.

   4. Mandatory Timeouts & Streaming Hygiene: Wrap every inference call in an AbortController timeout. When streaming tokens (SSE
      or NDJSON), preserve incomplete multi-byte UTF-8 sequences (TextDecoder(..., { stream: true })) and carry partial JSON lines
      across chunk boundaries.

   5. Zero-Hallucination Escalation: Explicitly instruct and architect the pipeline to say "I don't have verified information on this" and trigger
      structured human handoff whenever retrieval confidence falls below threshold.

Stage 4: Building FOR AI (Agent-Readable APIs & MCP)

Increasingly, your primary API consumer is not a frontend React app—it is an AI agent calling tools over REST or the Model Context Protocol
(MCP). Designing for AI requires different ergonomics than designing for human developers.

      Self-Documenting Tool Contracts: Give every MCP tool and API endpoint an unambiguous verb-noun name (search_workspace_kb,
      list_portal_evidence, dispatch_crm_handoff), concise descriptions of when to use and when not to use it, and strict JSON Schema
      parameter bounds (min, max, enum).

      Actionable Error Payloads: Returning 400 Bad Request causes agents to retry blindly and burn tokens. Return structured, corrective
      errors:

      {
          "error": "INVALID_DATE_RANGE",
          "message": "startDate must precede endDate and use ISO-8601 format (YYYY-MM-DD).",
          "correctiveAction": "Re-call with startDate <= endDate."
      }

      Idempotency & Safe Defaults: Agents retry on timeouts. Every mutating tool must accept an idempotencyKey so retries never double-
      create tickets, double-send WhatsApp messages, or double-charge customers.

      Read/Write Permission Separation: Split public or low-trust MCP endpoints (read-only search and list tools) from privileged mutation
      tools (dispatch_crm_handoff, delete_record). Require explicit human confirmation or secondary webhooks for irreversible actions.

      Token-Efficient Responses: Never return 400 KB of raw HTML or 500 database columns to an agent. Paginate strictly, cap payload
      sizes, and return clean Markdown or lean JSON projections.

Stage 5: Verification, Evals & Security Gates
Traditional software requires unit and integration tests. AI-native software requires three distinct verification layers:

graph LR
    L1[Layer 1: Deterministic Tests\nUnit, Integration, Contract Diff,\nZero-Leak Auth & Schema Tests] --> L2[Layer
    L2 --> L3[Layer 3: Adversarial Security\nPrompt Injection Suite, PII Leak Tests,\nUnicode/Base64 Smuggling & XSS
    L3 --> REL[Production Release]

Layer 1 — Deterministic Verification (Must Be 100% Pass)

      Unit tests for chunking, Luhn/PII redaction, webhook HMAC verification, rate limiting, and fallback paths.

      CI contract gates: run breaking-change schema diffing (contravariant for requests, covariant for responses), lockfile hygiene audits, and
      strict runtime env validation before deploy.

Layer 2 — Eval Harness (Statistical Quality Gate)






Treat prompt and model edits like database migrations—never change a system prompt or swap a model based on "it looked good on 3 manual
tests."

      Golden Dataset: Maintain 30–100 real, anonymized production edge cases (including bilingual queries, ambiguous questions, out-of-
      scope traps, and adversarial inputs) with expected retrieval doc IDs and pass criteria.

      Separate Retrieval from Generation: Measure retrieval recall (Recall@3 / MRR) independently from generation faithfulness. Nine times
      out of ten, a "bad LLM answer" is actually a broken chunker or missing retrieval hit.

      Versioned Prompt Artifacts: Store prompts in version-controlled files pinned to { promptVersion, modelId, temperature,
      schemaVersion }. Run the golden eval suite on every change and block deployment if accuracy drops below your release floor (for
      example, at least 92% grounded faithfulness and 0% hallucinated prices).

Layer 3 — Adversarial Security Gates (OWASP LLM Defense in Depth)

   1. Inbound Prompt Shield: Normalize NFKC text, strip zero-width characters and BiDi overrides, decode hidden Unicode Tag blocks
      (U+E0000–U+E007F), inspect Base64 payloads, and reject raw chat-template control tokens (<|im_start|>, [INST]).

   2. Randomized Nonce Context Isolation: Wrap all untrusted RAG chunks, scraped webpages, and emails in unpredictable per-request
      tags (<untrusted_data_a4f91c>...</untrusted_data_a4f91c>).

   3. Outbound Canary & PII Checks: Embed non-guessable canary tokens in confidential system prompts and verify outbound replies never
      echo them. Scrub PII on egress and verify outputs contain zero unescaped executable HTML (textContent / allowlist sanitization only).

Stage 6: Deployment, Observability & Living Maintenance

Shipping an AI system is only 30% of the lifecycle. Unlike deterministic binaries that behave identically for five years, AI systems experience
silent behavioral drift as upstream models update, user language shifts, and company knowledge goes stale.

   1. Shadow & Canary Rollouts: Before switching production traffic to a new prompt or model version, mirror 5%–10% of live anonymized
      queries to the candidate pipeline asynchronously, score latency/cost/groundedness against the incumbent, and promote only when metrics
      improve.

   2. Trace Every Decision Without Storing Raw PII: Log structured telemetry per request:

           requestId, workspaceId, promptVersion, modelId

           retrievalLatencyMs, llmLatencyMs, inputTokens, outputTokens, estimatedCostUsd

           grounded (boolean), fallbackTriggered (boolean), promptGuardBlocked (boolean), piiRedactionsCount

           Never dump raw unmasked user messages or API keys into central logs.

   3. Model Deprecation Drills: Assume every hosted model ID will be deprecated or repriced within 12 months. Keep a verified secondary
      model (or local quantized fallback) tested against your golden dataset once per quarter so migration takes minutes, not weeks.

   4. Feedback Loop to Golden Dataset: Every real production failure—a hallucination, a missed Arabic phrasing, a bypassed injection, or a
      confused customer handoff—gets anonymized and added permanently to the golden eval suite and unit tests so the same bug can never
      regress twice.

4. Operating Manual From an AI: How to Use Me Without Getting Burned
Because this SOP is written by an AI for engineers working alongside AI, candor matters more than marketing. Here are my five structural failure
modes—and the exact engineering habits that neutralize each one.


  How I Actually Fail    What It Looks Like in Practice                             Your Counter-Measure

                         When a library API changed recently or a file isn't in     Verify against ground truth. Run the compiler, execute
  1. Plausible
                         context, I may invent a flag, method signature, or RFC     tests, check docs for version-specific APIs, and paste actual
  Fabrication
                         detail that looks completely idiomatic.                    error output instead of asking me to guess.

                         If you ask "Isn't Approach A better than Approach B?", I   Prompt adversarially. Ask: "What breaks first in this design
  2. Sycophantic
                         am biased toward validating your framing rather than       under 10x load or hostile input? Argue against my
  Agreement
                         challenging a flawed assumption.                           approach."

                         Over long multi-hour threads, earlier constraints (file    Keep specs external and sessions short. Maintain a
  3. Context Horizon
  Degradation            size limits, no external deps, zero innerHTML) fade in     compact ARCHITECTURE.md or test assertions that enforce
                         attention weight and silently slip.                        rules automatically instead of relying on chat memory.

  4. Over-               Left unconstrained, I tend to generate verbose             Enforce minimalism. Specify hard constraints ("zero
  Engineering &          enterprise patterns, redundant wrappers, and defensive     runtime deps", "under 250 lines", "no wrapper classes") and
  Boilerplate            prose comments explaining obvious code.                    aggressively delete anything unused.

                         If asked to write both code and tests together, I may      Test real boundaries. Use ephemeral loopback servers
  5. Confusing
                         mock away the exact integration boundary where real        (127.0.0.1:0), real SQLite in-memory engines, split-byte
  Passing Mocks
                         bugs live (HTTP framing, UTF-8 chunk splits, CORS,         streams, and adversarial payloads rather than stubbing
  With Reality
                         CRLF line endings).                                        everything out.

The Golden Rule of Human-AI Pairing: Use me for velocity, breadth, pattern synthesis, adversarial review, and mechanical heavy
lifting. Keep problem framing, architectural restraint, security skepticism, and final accountability 100% human.







5. Production Readiness Sign-Off Gate
Do not promote an AI-assisted or AI-powered system to production until every applicable box passes with objective evidence:

      [ ] Business & Economic Fit: Problem cannot be solved more cheaply with pure deterministic code; 3x-traffic token cost ceiling is
      documented and approved.

      [ ] Iron Boundary Enforced: Zero auth, RBAC, tenant isolation, billing math, or PII masking decisions rely on LLM prompt instructions.

      [ ] Human Ownership Verified: Every AI-generated module is under size limits, cleanly structured, and fully understood by the engineer
      responsible for maintaining it.

      [ ] Fallback Proven: Disconnecting LLM_ENDPOINT_URL or forcing a timeout degrades gracefully to a deterministic response or human
      handoff without crashing.

      [ ] Security Tested: Prompt injection (including Unicode/Base64 obfuscation), PII egress masking, webhook HMAC verification, rate
      limiting, and XSS output sanitization all pass automated tests.

      [ ] Eval Baseline Locked: Prompt version and model ID are pinned; golden dataset recall and faithfulness scores meet release
      thresholds.

      [ ] Observability Active: Latency percentiles (p50/p95/p99), token cost, fallback rate, and error counts are tracked with zero raw PII in
      logs.

      [ ] Exit Ramp Ready: Provider adapter allows switching models or moving to regional/local inference via environment config without code
      rewrites.
