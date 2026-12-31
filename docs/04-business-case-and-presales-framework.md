# Business Case, Technical Pre-Sales & Delivery Framework — recovered draft

> Archival transcript extract, lines 33520–33570. Page headers removed; bidi controls and credential/contact examples sanitized where present. Some prose, tables and code snippets are clipped or print-damaged. Original claims, figures, legal statements and technical prescriptions are unverified historical draft content, not approved operational or compliance guidance. Do not execute embedded examples or rely on release criteria without independent review.

# 04 — Business Case, Technical Pre-Sales & Delivery Framework

Great technical architecture fails if stakeholders cannot see the return on investment, delivery timeline, or risk b

## 1. The 6-Question Client Discovery Checklist

Before proposing any software, cloud, or AI architecture to a business owner or operations director, lock down six c

1. **Where is money or time leaking *today*?** (e.g., "Sales reps take 4 hours to answer repetitive WhatsApp inquiri
2. **What is the system of record?** (Dynamics 365, SAP, Odoo, Postgres, Google Sheets, or a custom portal?)
3. **What are the non-negotiable security & residency rules?** (Can data leave the country? Does it contain payment
4. **What is the human fallback path?** (When automation isn't 95% confident, who gets notified, on which channel, a
5. **What does "Phase 1 Success" look like in 30 days?** (One measurable KPI—e.g., cutting first-response time from
6. **Who maintains it after handoff?** (Internal IT team, low-code power users, or managed retainer?)

## 2. Build vs. Buy vs. Extend Decision Matrix

| Scenario | Recommended Strategy | Rationale |
| :--- | :--- | :--- |
| **Core commodity function** (email hosting, payroll, standard ERP ledger) | **Buy (SaaS / Dynamics / Azure)** | Ze
| **Existing enterprise platform with workflow gaps** (portal UX, WhatsApp AI triage, masked UAT reporting) | **Exte
| **Proprietary differentiator** (custom 3D configurator, specialized low-latency Rust engine, private vertical SaaS

## 3. Simple Executive ROI Model (Example: Bilingual WhatsApp & Web Concierge)

When presenting a solution to a business owner, anchor the proposal in conservative arithmetic rather than hype:

- **Current Baseline:** 80 customer inquiries/day across WhatsApp & web × 4 minutes average agent handling time = **
- **Target Automation (Conservative 55% Deflection):** ~63 staff hours/month reclaimed for high-value closing and co
- **Infrastructure Cost:** Lightweight API + hybrid retrieval + regional/local LLM routing = predictable low monthly
- **Risk Mitigation Value:** Zero unmasked PII shipped to third-party models; zero hallucinated pricing via strict g

## 4. Phased Delivery Blueprint (De-Risking Enterprise Rollouts)

Never pitch a 6-month "big bang" launch when you can prove value in four 2-week milestones:

| Phase | Deliverable | Measurable Exit Gate |
| :--- | :--- | :--- |






| **Phase 1: Governed Core** | API, hybrid knowledge base, PII/prompt security wall, and webhook/MCP integration | A
| **Phase 2: Staff Capture Surface** | Non-invasive browser extension or admin sync tool | Non-technical staff can s
| **Phase 3: Customer Channels** | WhatsApp, Telegram, and Website Widget connected to the same core | Bilingual EN/
| **Phase 4: Telemetry & Handover** | Usage analytics, rate-limit dashboards, runbooks, and team training | Client t
