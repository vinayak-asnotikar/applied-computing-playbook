# Applied AI, Omni-Channel Messaging & Governance — recovered draft

> Archival transcript extract, lines 33463–33517. Page headers removed; bidi controls and credential/contact examples sanitized where present. Some prose, tables and code snippets are clipped or print-damaged. Original claims, figures, legal statements and technical prescriptions are unverified historical draft content, not approved operational or compliance guidance. Do not execute embedded examples or rely on release criteria without independent review.

# 03 — Applied AI, Omni-Channel Messaging & Governance

AI only creates durable business value when it is **grounded in verified company facts**, **safe against adversarial

## 1. Choosing the Right AI Pattern (Stop Defaulting to Fine-Tuning)

Business stakeholders frequently ask to "train a custom AI model on our company data." In 90% of enterprise use case







| Approach | Best Used For | Strengths | Risks / Limitations |
| :--- | :--- | :--- | :--- |
| **Hybrid RAG (BM25 + Vectors + RRF)** | Product catalogs, HR/policy docs, support FAQs, real estate listings | Ins
| **Structured Extraction / Routing** | Lead capture, invoice triage, UAT bug ticket drafting | Predictable JSON out
| **Fine-Tuning / LoRA** | Highly specific domain tone, specialized medical/legal classification | Lower prompt toke
| **Deterministic Code** | Price math, tax calculations, booking availability, PII masking | 100% accurate, sub-mill

**Rule of Thumb:** Use **AI for language understanding and synthesis**; use **deterministic code for math, permissio

## 2. Omni-Channel Customer Operations (WhatsApp, Telegram & Web)

In regions like Kuwait and the broader Middle East, **WhatsApp is the default operating system for commerce**. Treat

```mermaid
graph LR
    WA[WhatsApp Cloud API\nX-Hub-Signature-256] --> NORM[Unified InboundMessage Contract\n+ Retry Deduplication]
    TG[Telegram Bot API\nSecret Token Header] --> NORM
    WEB[Website Shadow DOM Widget\nAuto RTL/LTR Detection] --> NORM
    NORM --> GUARD[Stage 1: Prompt Shield & PII Scrub]
    GUARD --> RAG[Stage 2: Bilingual EN/AR Hybrid RAG]
    RAG -->|High Confidence| REPLY[Grounded Reply + Source Citation]
    RAG -->|Low Confidence or 'Agent'/' |'موظفESC[Stage 3: Structured Lead Capture\n+ Signed CRM Handoff Webhook]
```

### Critical Bilingual (English & Arabic) Engineering Details
Standard English-centric search pipelines quietly fail on Arabic business queries unless you handle three details ex
1. **Orthographic Normalization:** Arabic users type interchangeably with and without diacritics (*tashkeel*) and sw
2. **Automatic RTL/LTR UI Direction:** Web widgets and dashboards must detect Arabic Unicode ranges (`\u0600–\u06FF`
3. **Zero-Hallucination Escalation:** When synced documentation lacks an answer—or a customer explicitly asks for a

## 3. Mandatory Enterprise AI Security Stack (Defense in Depth)

Deploying AI without guardrails exposes businesses to **OWASP LLM01 (Prompt Injection)**, **LLM02 (Sensitive Informa

1. **Inbound Prompt Shield:** Normalize NFKC text, strip zero-width characters, decode invisible Unicode Tag smuggli
2. **Randomized Nonce Context Isolation:** Wrap scraped web pages and RAG documents in unpredictable per-request tag
3. **Outbound PII Egress Firewall:** Redact emails, API secrets, JWTs, phone numbers, and Luhn-verified credit cards
4. **Memory-Safe Output Rendering:** Never render AI-generated Markdown using raw `innerHTML`. Compile through an al
