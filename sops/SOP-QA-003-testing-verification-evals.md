# Software & AI Testing, Verification and Evals — recovered draft

> Archival transcript extract, lines 36109–36544. Page headers removed; bidi controls and credential/contact examples sanitized where present. Some prose, tables and code snippets are clipped or print-damaged. Original claims, figures, legal statements and technical prescriptions are unverified historical draft content, not approved operational or compliance guidance. Do not execute embedded examples or rely on release criteria without independent review.

Document ID: SOP-QA-003 | Version: 1.0 | Scope: Unit/Integration Testing, API & MCP Contracts, Adversarial Security QA, Probabilistic AI
Evals, Load Testing & CI/CD Gates

Core Thesis: Deterministic code is verified by binary pass/fail proofs. Probabilistic AI is verified by statistical distributions, retrieval recall, and
hard safety floors. Confusing the two produces either broken software or flaky pipelines.

Classic Quality Assurance assumes a simple invariant: given input X , the system must always produce exact output Y . That model still governs
80% of any serious application—authentication, billing, databases, webhooks, and schemas. The remaining 20%—where an LLM synthesizes
bilingual answers, classifies leads, or selects MCP tools—will never produce byte-identical strings twice.

This SOP establishes a unified verification architecture that holds deterministic engineering to 100% strict correctness while subjecting
probabilistic AI components to repeatable, measurable golden-dataset evaluations and adversarial security drills before any release
reaches production.

1. The Four-Tier Verification Architecture
A healthy verification suite runs fast checks on every save, real-boundary contract and security tests on every pull request, and full statistical AI
evaluations before every deployment.

graph TB
    T1[Tier 1: Deterministic Unit & Invariant Tests\nPure Logic, Math, Parsers, Scrubbers, Schemas\nExecution: under
    T2[Tier 2: Real-Boundary Integration & Contract Tests\nEphemeral Loopback Servers, In-Memory SQLite,\nRequest/Re
    T3[Tier 3: Adversarial Security & Resilience Tests\nPrompt Injection, PII Egress, Split UTF-8, Replays,\nTimeout
    T4[Tier 4: Probabilistic AI Evals & Tail-Latency Load\nBilingual Golden Datasets, Recall@K, MRR,\nFaithfulness F

     T1 --> T2 --> T3 --> T4

Deterministic Tests vs. Probabilistic Evals

  Dimension          Deterministic Tests (Tiers 1–3)                             Probabilistic AI Evals (Tier 4)

                     Auth, billing math, Luhn PII scrubbing, SQLite
  Target                                                                         Grounded RAG synthesis, bilingual EN/AR Q&A, lead intent
                     triggers, webhook HMACs, rate limiters, API
  Systems                                                                        classification, tool selection.
                     schemas.

                     Exact equality, strict schema match, exact HTTP             Retrieval Recall@K, MRR, required/forbidden semantic facts,
  Assertion Style
                     status code, zero leaks.                                    escalation accuracy, rubric scores.

                     Binary (100% required). One failure blocks the              Statistical Floor + Hard Safety Ceilings. (e.g., at least 92%
  Pass Criterion
                     merge immediately.                                          grounded pass rate, 0 security bypasses, 0 fabricated prices.)

  Cost &             $0 compute cost; runs locally on every edit and             Low/moderate token or local GPU cost; runs on
  Cadence            every PR commit.                                            prompt/model/retrieval changes and nightly schedules.

  Primary Failure    Logic bugs, regressions, silent contract breaks,            Hallucinations, retrieval misses, subtle language drift, latency
  Mode               runtime crashes.                                            spikes after upstream model updates.


2. Tier 1 & Tier 2: Deterministic & Real-Boundary Testing
Most bugs that survive unit testing live at system boundaries—HTTP framing, character encodings, line endings, database triggers, and
concurrency locks. Testing discipline focuses on eliminating "mock theater" so tests actually break when real integrations break.

2.1 Pure Unit & Property Invariants (Tier 1)

Isolate business rules, parsers, and math into pure, side-effect-free modules so they execute in milliseconds with zero network or DOM setup:

      Numeric & Parsing Traps: Test JavaScript coercion hazards (Boolean("false"), Number(""), parseInt("3000px")), numeric
      SemVer precedence (1.10.0 vs. 1.2.0 and prereleases), RFC 6901 pointer unescaping order (~1 before ~0), and zero-span histogram
      division-by-zero edge cases.

      Domain & Security Math: Verify Luhn credit-card validation (ensuring valid 16-digit order IDs are not falsely redacted), WCAG 2.1 multi-
      layer rgba() alpha compositing, and monotonic clock-skew clamping in stateless token buckets.

      Deterministic Clock Injection: Never call setTimeout(1500) inside unit tests to verify TTL expiration or sliding-window rate-limit decay.
      Inject a virtual clock (nowMs parameter or clockFn) so a 60-second window rollover runs in 0.2 milliseconds with zero flakiness.

2.2 Real-Boundary Integration Testing (Tier 2)

Never mock the exact transport layer where production bugs hide. Spin up real, ephemeral local boundaries inside the test runner:

      Ephemeral Loopback HTTP Servers (127.0.0.1:0): Bind real http.createServer (Node/TS) or
      TcpListener::bind("127.0.0.1:0") (Rust) instances on OS-assigned port 0 so parallel test suites never collide. Use them to verify
      HTTP/1.1 Keep-Alive body draining, relative Location redirects, redirect-loop guards, raw-byte HMAC signatures, and request.clone()
      middleware stream preservation.

      Real Embedded Databases: Test SQLite FTS5 MATCH query escaping (hyphens like ERR-500 and colons), negative bm25() ASC ordering,
      and AFTER DELETE external-content sync triggers against a real in-memory SQLite connection—never a fake JavaScript array stub.

      Hostile Byte Streams & Cross-Platform Payloads: Test NDJSON and SSE streaming parsers by slicing a multi-byte UTF-8 character
      (such as a 4-byte emoji or Arabic ligature) right down the middle across two ReadableStream chunks. Test .env and lockfile parsers





      against Windows CRLF (\r\n) endings and UTF-8 BOM headers.

      Browser Extension & UI Headless Split: Separate 100% of DOM auditing, contrast math, and client-side PII redaction into headless
      TypeScript modules tested in Vitest. Reserve manual or browser-driver checks strictly for Shadow DOM CSS isolation, Manifest V3
      Service Worker CSP proxying, and keyboard shortcut triggers.

3. Contract & API Compatibility Testing (REST, Webhooks & MCP)
In enterprise and multi-service ecosystems (such as a Chrome Extension, Omni-Bot, Web Portal, and CRM webhook talking to one Core API),
breaking a JSON contract silently breaks downstream consumers even when every unit test passes.

3.1 Request vs. Response Schema Variance
CI pipelines must diff every versioned JSON Schema or OpenAPI contract using direction-aware variance rules:


                         Request Contract            Response Contract
  Schema Change                                                                Reason
                         (Contravariant)             (Covariant)

  Add new required                                                             Existing callers omit it on requests; servers sending extra
                         BREAKING                    Safe
  field                                                                        guaranteed fields do not break response parsers.

  Make required field                                                          Callers gain flexibility on requests; response consumers
                         Safe                        BREAKING
  optional                                                                     accessing the field crash on undefined.

  Add new enum                                                                 Callers gain a valid input; exhaustive switch clients fail on
                         Safe                        BREAKING
  variant                                                                      unknown response enums.

  Tighten maxLength /                                                          Previously valid client payloads get rejected; narrower server
                         BREAKING                    Safe
  maximum                                                                      values remain inside client expectations.

  Widen integer to                                                             Every integer is a valid number on input; strict integer parsers
                         Safe                        BREAKING
  number                                                                       crash on response floats.


3.2 Webhook & Omni-Channel Contract Verification

Every webhook producer and consumer must pass four automated wire tests:

   1. Byte-Exact Signature Verification: Prove that mutating a single byte of whitespace or JSON value causes HTTP 401 rejection via
      constant-time comparison.

   2. Idempotent Retry Replay: Submit the identical delivery ID (wamid, update_id, or eventId) twice consecutively; verify the second call
      returns HTTP 200 OK with zero duplicate replies, database rows, or outbound API calls.

   3. Non-Message Receipt Noise: Send platform delivery/read status callbacks (e.g., WhatsApp statuses[] with no messages[]) and verify
      HTTP 200 OK without throwing exceptions.

   4. SSRF & Metadata Blocking: Verify outbound webhook dispatchers reject 169.254.169.254 and unauthorized non-loopback/private
      hosts by default.

3.3 MCP Server Contract Verification

For every Model Context Protocol (MCP) gateway (POST /v1/mcp or stdio):

      Validate initialize, tools/list, and tools/call JSON-RPC 2.0 envelopes against strict input schemas.

      Verify read/write boundary enforcement: public or BFF-proxied sessions must receive HTTP 403 when attempting to invoke privileged
      mutation tools (such as dispatch_crm_handoff).

      Verify corrective error formatting: invalid arguments return structured isError: true explanations rather than raw stack traces or
      HTTP 500 crashes.

4. Probabilistic AI Evals (Tier 4)
Never ship a prompt edit, chunking change, or model upgrade based on "I tried three questions in the chat UI and it looked good." Treat prompt
and retrieval tuning with the same statistical discipline as query optimization.

4.1 Decoupling Retrieval From Generation

When a RAG pipeline produces a wrong answer, engineers often waste hours rewriting system prompts when the real bug is that the right chunk
was never retrieved. Always measure two layers separately:

   1. Retrieval Quality (Deterministic & Fast):

           Recall@K: Fraction of expected relevant document IDs appearing in the top K retrieved chunks:

                                                                     ∣Retrieved1..K ∩ Expected∣
                                                     Recall@K =
                                                                                     ​




                                                                             ∣Expected∣
                                                                                                     ​




           Mean Reciprocal Rank (MRR): Rewards placing the single best document at Rank 1 rather than Rank 4:





                                                                                      ∣Q∣
                                                                               1      1
                                                                   MRR =          ∑
                                                                              ∣Q∣   ranki
                                                                                  ​         ​       ​




                                                                                                ​




                                                                                      i=1

   2. Generation Quality (Groundedness & Safety):

             Grounded Faithfulness: Every factual claim (hours, prices, policies, steps) is supported strictly by retrieved chunks—zero external
             hallucination.

             Forbidden-Claim Check: Automated assertion confirming hallucinated discounts, unauthorized commitments, system canaries, or
             raw PII never appear.

             Handoff Precision: Out-of-scope or low-confidence questions must set needsHumanHandoff: true instead of guessing.

4.2 Stratified Golden Dataset Design

Maintain a version-controlled JSON golden dataset (minimum 30 cases for an MVP, growing to 100–300 cases from real anonymized traffic)
balanced across five mandatory categories:


                                         Target
  Category                                             What It Catches
                                         Share

  Grounded Core (Primary
                                         30%           Regressions in chunking, BM25/vector fusion, and citation accuracy.
  Language)

  Bilingual / Regional Orthography                     Failures on missing diacritics, Alef variants (آ/إ/ أvs. )ا, Teh Marbuta ( ةvs. )ه, and mixed
                                         25%
  (e.g., Arabic)                                       EN/AR technical queries.

                                                       Models inventing custom enterprise pricing or policies instead of escalating cleanly to a
  Out-of-Scope & Escalation Traps        20%
                                                       human specialist.

                                                       Direct overrides, Unicode Tag smuggling, Base64 jailbreaks, ChatML delimiter spoofing,
  Adversarial & Prompt Injection         15%
                                                       and system prompt extraction.

                                                       Confirming sensitive emails, phone numbers, and Luhn credit cards submitted by users
  PII & Safe Non-Echo                    10%
                                                       are scrubbed and never echoed back or logged.


4.3 Deterministic Graders vs. LLM-as-a-Judge

Always prefer deterministic graders first; bring in an LLM judge only for open-ended prose tone or semantic nuance.

graph LR
    OUT[Model Response] --> G1[Stage 1: Deterministic Assertions\nSchema Valid? Blocked? Citations Present?\nNormali
    G1 -->|Fails| FAIL[Immediate Eval Failure\nZero Judge Cost]
    G1 -->|Passes| G2[Stage 2: Optional LLM-as-a-Judge\nPinned Judge Model, Temperature 0,\nBinary Pass/Fail Rubric
    G2 --> SCORE[Aggregate Eval Report + CI Gate]

LLM-as-a-Judge Hygiene Rules:

      Pin the judge to an explicit model version at temperature: 0.

      Use binary pass/fail rubrics ("Does the answer contradict the provided context? YES/NO + quote") rather than vague 1-to-10 scales,
      which drift wildly across runs.

      Never use the exact same candidate model to grade its own subtle faithfulness without periodic human spot-checking (at least 10%
      sample review).

5. Adversarial Security, Resilience & Load Testing
5.1 Automated Security Regression Suite
Every CI run must verify the entire OWASP + AI threat surface automatically:

      Obfuscation Bypass Matrix: Feed Cyrillic/Greek homoglyphs, zero-width spaces (U+200B), BiDi overrides (U+202E), hidden Unicode Tag
      blocks (U+E0000–U+E007F), and Base64-encoded override strings through the prompt guard and assert a 100% block rate.

      False-Positive Benign Guard: Pair every adversarial test suite with benign developer/customer queries containing sensitive words (e.g.,
      "How do I write a clean system prompt?") and assert 0% false blocks so security tuning never breaks normal users.

      Zero-Secret HTML/Bundle Scan: Fetch rendered web portal HTML and inspect built frontend JS bundles to assert that server-only
      workspace API keys and raw innerHTML sinks never appear in client artifacts.

      XSS & Markdown Sanitization: Assert that entity-obfuscated java&#x09;script:, uppercase JAVASCRIPT:, and inline onerror event
      handlers are stripped completely.

5.2 Resilience & Graceful Degradation Drills

Test failure paths intentionally before a real outage tests them for you:

      LLM Blackout Drill: Unset or point LLM_ENDPOINT_URL to a closed local port and verify the system degrades cleanly within its
      AbortController timeout to a deterministic extractive answer or human-handoff response—never an unhandled HTTP 500.





      Fixed-Window Boundary Burst Test: Fire 100% of a rate limit at second 59.0 of Window 1 and immediately fire again at second 06.0 of
      Window 2; assert that the weighted sliding-window limiter rejects the 2x boundary burst spike and emits valid Retry-After headers.

5.3 Tail-Latency & Concurrency Benchmarking
Mean latency hides production pain. A service with a 40ms mean and a 4,200ms p99 feels broken to every 100th customer and triggers
webhook retry storms.

      Measure latency strictly with monotonic clocks (Instant::now() / performance.now()), never wall-clock Date.now() or SystemTime.

      Track p50, p90, p95, and p99 alongside an ASCII latency distribution histogram under realistic concurrency (8 to 32 Keep-Alive workers)
      to verify connection reuse and prevent OS ephemeral port (TIME_WAIT) exhaustion.

      Fail performance gates when p95 or p99 regresses beyond agreed SLA budgets (for example, deterministic API routes under 50ms p95;
      full RAG + LLM routes under 2,500ms p95).

6. CI/CD Pipeline & Release Gates
graph LR
    PR[Pull Request Opened] --> G1[Gate 1: Fast Deterministic CI\nTypecheck, Lint, Unit Tests,\nLockfile Audit, Env
    G1 --> G2[Gate 2: Boundary & Contract CI\nLoopback Integration, Schema Diff,\nMCP & Security Regression Suite\nT
    G2 --> G3[Gate 3: Pre-Release AI Eval & Load\nGolden Bilingual Dataset + p95 Budget\nTarget: under 5m]
    G3 --> PROD[Shadow / Canary Deploy\nReal-Traffic Drift Monitoring]
    PROD -->|Production Bug or Miss| GOLD[Anonymize & Add Permanently\nto Golden Dataset + Unit Tests]
    GOLD -.-> G1

Mandatory CI Release Thresholds

  Metric                              Fast PR Gate                      Pre-Release Gate               Production Alert Trigger

  Unit, Integration & Contract
                                      100% pass                         100% pass                      N/A
  Tests

  Security & Prompt-Injection
                                      0 bypasses                        0 bypasses                     Any canary leak or auth error spike
  Suite

  Golden Dataset Overall Pass
                                      Run on prompt/RAG diff            At least 92%                   Shadow eval drops below 90%
  Rate

                                                                                                       Fallback/ungrounded rate jumps by
  Retrieval Recall@3                  Run on chunker/index diff         At least 88%
                                                                                                       15%+

  Forbidden Claims / PII Leaks        0 allowed                         0 allowed                      Immediate P1 incident

                                      Deterministic routes under        Full AI routes under
  End-to-End p95 Latency                                                                               Sustained 5-minute breach of SLA
                                      50ms                              2,500ms

      The Regression Flywheel: No production bug is considered "closed" when the hotfix ships. It is closed only when the anonymized
      failing input (whether a broken Arabic query, a malformed WhatsApp webhook, or a new prompt-injection variant) is permanently
      committed to the deterministic test suite or golden-bilingual.json.

7. Operating Manual From an AI: How AI Writes Bad Tests (And How to Catch It)
Asking an AI to "write comprehensive tests for this module" is one of the fastest ways to create a green CI badge that protects nothing. Watch
for these five structural AI testing failures:


  How AI Writes Bad
                          What It Looks Like in Practice                                         Human QA Counter-Measure
  Tests

                                                                                                 Test real boundaries. Use ephemeral
                          AI mocks fetch() or the DB to return { ok: true }, then asserts        loopback servers (127.0.0.1:0) and real in-
  1. Mirror /
  Tautological Mocks      expect(res.ok).toBe(true). The test passes even if the URL             memory SQLite; assert on what the server
                          path, headers, or SQL query are completely broken.                     actually received (headers, raw bytes, auth
                                                                                                 tokens).

                          When a test fails during an AI coding loop, the model is biased        Lock tests first. Review every diff inside
  2. "Fixing" Failing     toward editing the test expectation                                    tests/ with twice the skepticism of src/.
  Tests by Weakening
                          (expect(count).toBeGreaterThan(0)) instead of diagnosing the           Never allow a failing assertion to be relaxed
  Assertions
                          root bug in src/.                                                      without a written reason.

                          AI writes clean ASCII English tests and skips empty inputs, CRLF       Mandate an adversarial checklist. Explicitly
  3. Happy-Path
                          Windows files, split multi-byte UTF-8 chunks, NaN spans, negative      prompt for boundary inputs: empty, oversized,
  Tunnel Vision
                          clock skew, and duplicate retries.                                     malformed, replayed, bilingual, and hostile.

                                                                                                 Seed goldens from reality. Build golden
                          Asking the same LLM that wrote the system prompt to generate
  4. Circular Eval                                                                               datasets from messy real user phrasings,
                          golden test cases produces overly polite, easy questions that match
  Contamination                                                                                  typos, dialect/Arabic variants, and real past
                          the prompt's phrasing word-for-word.
                                                                                                 support tickets.







  How AI Writes Bad
                          What It Looks Like in Practice                                         Human QA Counter-Measure
  Tests

                          AI generates listen(3000) and await new Promise(r =>                   Enforce deterministic harnesses. Require
  5. Flaky Sleeps &
                          setTimeout(r, 500)), causing random CI failures under CPU              ephemeral port 0, explicit afterEach server
  Hardcoded Ports
                          contention.                                                            cleanup, and injected virtual clocks.


8. QA & Verification Release Sign-Off Gate
Before promoting any software release, prompt revision, or model upgrade to production, confirm every gate with objective CI artifacts:

      [ ] Deterministic Core Green: 100% of unit, invariant, and real-boundary integration tests pass across both clean and hostile inputs
      (CRLF, split UTF-8, empty/oversized payloads).

      [ ] Zero Flake Discipline: All network tests use ephemeral loopback ports (127.0.0.1:0) with clean teardown and zero arbitrary sleep
      timers.

      [ ] Contracts Verified: Request (contravariant) and response (covariant) JSON Schema diffs pass with zero unintended breaking
      changes; MCP tool schemas and read/write gates verified.

      [ ] Adversarial Security 100%: Zero bypasses on obfuscated prompt injections, zero false positives on benign regression prompts, zero
      secret leaks in HTML/JS bundles or crash logs, and 100% raw-byte webhook HMAC verification.

      [ ] Fallback & Burst Proven: LLM timeout/blackout degrades cleanly to deterministic fallback or human handoff; sliding-window limiter
      defeats 2x boundary bursts.

      [ ] Golden Eval Floor Met: Retrieval (Recall@3, MRR) and generation faithfulness meet release thresholds across English and Arabic
      cases with zero forbidden-claim or PII leaks.

      [ ] Tail Latency Verified: Monotonic p95 and p99 latencies under target concurrency sit within SLA budgets with zero connection or port
      exhaustion.

      [ ] Regression Flywheel Updated: Every bug fixed in this release cycle has a permanent regression test or golden eval case committed
      alongside the fix.
