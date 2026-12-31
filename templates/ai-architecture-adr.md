# AI Architecture Decision Record — recovered draft

> Archival transcript extract, lines 34795–34859. Page headers removed; bidi controls and credential/contact examples sanitized where present. Some prose, tables and code snippets are clipped or print-damaged. Original claims, figures, legal statements and technical prescriptions are unverified historical draft content, not approved operational or compliance guidance. Do not execute embedded examples or rely on release criteria without independent review.

- **Date:** YYYY-MM-DD
- **Status:** Proposed | Accepted | Superseded by ADR-XXX
- **Owner:** [Engineer / Solutions Lead]
- **Target System:** [Service, Extension, Bot, or MCP Gateway]

---

## 1. Non-AI Necessity Check (Stage 0 Gate)
*Prove why probabilistic inference is required instead of pure deterministic code.*
- **Business Bottleneck:** [Concrete operational metric being improved.]
- **Deterministic Baseline Considered:** [e.g., SQLite FTS5, regex parser, rule table, static lookup.]
- **Why AI Adds Net Value:** [Specific unstructured language, synthesis, or bilingual gap deterministic code cannot

## 2. Topology Classification
Check every topology this decision touches:
- [ ] **Built WITH AI** (IDE-assisted code generation / refactoring)
- [ ] **AI INSIDE Software** (Runtime LLM / embedding / classification call)
- [ ] **Built FOR AI** (MCP tools, agent-callable REST endpoints, structured CLI)
- [ ] **In PARALLEL With AI** (Async triage, background audits, human-on-the-loop queues)
- [ ] **Strictly OUTSIDE AI** (Deterministic invariants below)

## 3. The Iron Boundary (Non-Negotiable Separation)
| Responsibility | Placement | Implementation Mechanism |
| :--- | :--- | :--- |
| Auth, RBAC & Tenant Isolation | **Outside AI** | [e.g., Timing-safe Bearer key middleware + SQL `WHERE workspace_i
| Math, Pricing & State Transitions | **Outside AI** | [e.g., Pure TypeScript/Rust domain functions + unit tests] |
| PII & Secret Redaction | **Outside AI** | [e.g., Client-side + server-side Luhn/email/JWT scrubber before inferenc
| Unstructured Parsing / Synthesis | **Inside AI** | [e.g., Grounded RAG + strict JSON schema validation] |

## 4. Compute Tier, Residency & 3x Unit Economics
- **Compute Tier:** [Tier 1 Browser/WASM | Tier 2 Commodity CPU/SQLite | Tier 3 Regional Cloud / Local GPU]
- **Data Residency & Provider Pin:** [e.g., Local Ollama `qwen2.5:7b` or Azure OpenAI UAE North via `LLM_ENDPOINT_UR
- **Prompt Caching Strategy:** [Static system rules + workspace policy first; volatile user query last]
- **Expected Monthly Volume:** [e.g., 25,000 requests/month]
- **Worst-Case Cost at 3x Traffic:** [$X / month]
- **Deterministic Fallback Behavior:** [Exact response or human handoff triggered if LLM times out after X ms]

## 5. Security & Governance Controls
- **Prompt Injection Defense:** [Input normalization, Unicode Tag/Base64 guard, randomized nonce RAG tags]
- **Tool / MCP Permissions:** [Read-only tools vs. gated mutating tools with idempotency keys]
- **Output Safety:** [Schema validation, canary leak detection, `textContent` / allowlist HTML sanitization]

## 6. Eval Release Floor & Monitoring
- **Golden Dataset File:** [e.g., `eval-harness/data/golden-bilingual.json` (N cases)]
- **Minimum CI Pass Gates:**
  - Overall Case Pass Rate: `>= 95%`
  - Retrieval Recall@3: `>= 90%`
  - Prompt Injection Block Rate: `100%`
  - Forbidden Claim / Canary Leaks: `0`
  - P95 End-to-End Latency: `<= 2500ms`
- **Model Exit Ramp:** [How this component switches models via env config without code edits]

## 7. Trade-Offs & Rejected Alternatives
- **Alternative A:** [What was rejected and why]
- **Known Limitations:** [Honest edge cases accepted for Phase 1]
