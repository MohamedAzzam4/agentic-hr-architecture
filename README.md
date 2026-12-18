# Agentic HR Architecture & System Design

> **A production-oriented reference architecture for enterprise Agentic HR systems**—designed around strict identity propagation, deterministic control, German/EU HR compliance (`GDPR / DSGVO`, `BetrVG`, `EU AI Act`), hallucination prevention, cost control, and systematic RAG & Agent evaluation.

---

## Interactive Architecture Explorer (`EN / DE`)

Open [`index.html`](./index.html) locally in any browser (or via GitHub Pages) for an interactive pan-and-zoom **6-Pillar Production Topology** with bilingual **English (`EN`)** and **German (`DE`)** inspector notes covering all 15 components, 6 engineering pillars, 10 ADRs, 7 trade-offs, and 12 failure modes.

---

## Why This Repository Exists

Most HR AI prototypes stall between demo and production—not because LLMs lack reasoning, but because enterprise HR combines:
- **Asymmetric Systems of Record:** Core HR platforms with native per-user role-based permissions (e.g., SAP SuccessFactors) alongside ticketing/document platforms using application-level API credentials (e.g., UKG HRSD) and locked payroll engines (e.g., SAP Employee Central Payroll).
- **High-Consequence Errors:** Hallucinated labor-law claims, superseded company agreements, or cross-employee data leaks.
- **Strict German & EU Governance:** Works Council co-determination (`BetrVG § 87(1)(6)`, `§§ 94/95`), special-category employee data (`GDPR Art. 9`), and `EU AI Act` transparency and high-risk obligations.

This repository captures the **high-level architecture, engineering decisions, failure-mode guardrails, evaluation methodology, and trade-offs** before implementation.

---

## 1. Core Design Principle: Separate Four Responsibilities

To keep a probabilistic LLM from owning security, truth, or compliance, responsibilities are strictly separated:

| Responsibility | Owner | What It Does (and Never Does) |
| :--- | :--- | :--- |
| **Intelligence** | EU-hosted LLMs (Microsoft Foundry / Azure OpenAI) | Interprets bilingual **DE / EN** intent, extracts structured fields, explains verified facts. **Never** checks permissions, invents policies, or computes leave/payroll math. |
| **Control** | Deterministic Python Orchestrator + Gateways | Verifies user login (`JWT`), enforces step/token/time budgets, routes isolated domains, enforces backend access rules, and gates writes behind human approval. |
| **Truth** | Authoritative Systems of Record | **Policies:** Zero-PII hybrid search index (active docs only). **Personal data:** Live delegated HR APIs. **Arithmetic:** Deterministic Python code. |
| **Measurement** | Anonymized Telemetry + CI/CD Evals | Tracks task success, citation fidelity, escalation recall, p95 latency, and cost per accepted task using **anonymized, aggregated metrics only**. |

---

## 2. Production Reference Architecture

```mermaid
flowchart TB
    U["Employee / HR Specialist<br/>(Teams · Portal · UKG UI)"] --> APIM["API Gateway + Identity Auth (JWT)<br/>Rate Limit · Length Cap · Art. 50 AI Notice"]
    APIM --> GUARD["Input Guardrail<br/>Prompt Injection Filter"]
    GUARD --> ROUTE["Fast Intent Router (System-1 / Rules)<br/>Sub-50ms Calibrated Classification"]

    ROUTE -->|"Verified General FAQ<br/>(Keyed by lang + site + version)"| FAQ[("Curated HR-Approved FAQ DB<br/>0 LLM Calls · 0% Leak Risk")]
    ROUTE -->|"Policy / Personal / Case / Payroll"| ORCH["Stateless Orchestrator Containers<br/>Workflows & Isolated Specialists<br/>Hard Budgets: steps, tokens, deadline, loop-stop"]

    ORCH <--> STATE[("External State Store<br/>Cosmos DB / PostgreSQL<br/>Session · Task · Idempotency Keys")]
    ORCH -->|"Parallel Read"| RAG["Hybrid Policy RAG (Zero-PII)<br/>Vector + BM25 (RRF) + Reranker<br/>Active Date & Site Filters"]
    ORCH -->|"Parallel Read (OBO / Proxy)"| HRAPI["Delegated HR APIs + Backend Proxy<br/>Per-User Scoping · Jitter Retry · Circuit Breaker"]
    ORCH -->|"Model Cascade"| GW["EU Model Gateway<br/>Small Fast + Prefix Cache → Large PTU/EU"]
    ORCH -.->|"Untrusted Attachments"| QUEUE["Async Queue Workers<br/>Zero-Tool Quarantined Parser"]

    FAQ --> VAL["Layered Output Validator<br/>Pydantic Schema · Python Math · Chunk-ID Citations · Allowlisted Links"]
    RAG --> VAL
    HRAPI --> VAL
    GW --> VAL
    VAL -->|"Stream progress; buffer validated facts"| U

    ORCH -.->|"Anonymized OTel"| OTL["Aggregated Metrics & Trace Sampling"]
    OTL -.->|"Offline AI Clustering + HR Approval"| FAQ
```

---

## 3. Six-Pillar Engineering Decisions

1. **Workflows First · Permission-Isolated Specialists:** Start with deterministic workflows (Microsoft Agent Framework) for predictable paths; reserve bounded agent loops for open-ended ticket investigation with hard step, token, and no-progress limits. Split agents solely by permission/compliance scope—never free-form multi-agent chat.
2. **Security From Sign-In (Zero Shared Admin Tokens):** Scope sessions at login via delegated Entra ID propagation into SAP SuccessFactors (`RBP`), and wrap app-key APIs (like UKG HRSD APIv2) behind a deterministic backend proxy that derives `employee_id` strictly from the verified login token (`JWT`).
3. **Anti-Hallucination by Architecture:** Hybrid retrieval (Dense + BM25 via RRF) + reranking + active-date/site metadata filters for policies; live APIs for personal balances; deterministic Python for math; chunk-ID verification and honest abstention when evidence is missing.
4. **Cost & Latency Without Cross-User Cache Leaks:** Optimize *cost per accepted task* via sub-50ms System-1 routing (self-hosted `Laya` in EU VNet), model cascades, and compact tool payloads (avoiding quadratic context growth). Ban live shared cross-user response caching; instead, promote anonymized recurring general questions offline into an **HR-approved FAQ database**.
5. **Breaking the Exfiltration Trifecta:** Default to read-only tools, zero autonomous external sends, zero-tool attachment parsing (with `Art. 9` redaction), and strict URL/link allowlisting.
6. **Stability & Scalability:** Stateless containers backed by an external state store, bounded jitter retries + circuit breakers on downstream HR APIs, idempotency keys on draft writes, and async queue workers for heavy document ingestion.

---

## 4. Phased Rollout Strategy

| Wave | Domain | Scope & Guardrails |
| :--- | :--- | :--- |
| **Wave 1** | **Employee Self-Service (Policy Q&A)** | Zero-PII bilingual (**DE / EN**) policy RAG + direct portal form links. Lowest privacy/compliance friction; proves retrieval & eval pipeline first. |
| **Wave 2** | **Personal ESS & Case Assist** | Delegated personal reads + internal HR ticket summarization & reply drafts (**human-in-the-loop**: HR specialist always reviews & sends). |
| **Wave 3** | **Payroll Inquiries** | Strictly read-only concept explainers & structured discrepancy intake (**zero LLM arithmetic**). |
| **Wave 4** | **Talent & Screening (Deferred)** | Candidate ranking & performance scoring deferred until Works Council (`BetrVG §§ 94/95`) and `EU AI Act Annex III` controls are established. |

---

## 5. Evaluation & Release Gates

- **Separate Retrieval from Generation:** Measure `Recall@k`, `MRR`, `nDCG`, and expired/wrong-site filter enforcement separately from `Faithfulness` (verifiable chunk IDs), `Answer Relevance`, and `Abstention`.
- **Workflow & Agent Testing:** `pytest` for deterministic routing, permissions, schemas, and math; trajectory evaluation for tool choice, loop termination, and escalation recall; **paired comparisons** across Workflow vs. Single vs. Multi-Agent on the exact same bilingual dataset.
- **3-Layer Evaluator Hierarchy:** Deterministic checks → human-calibrated LLM-as-a-judge → periodic HR specialist review on anonymized logs.
- **Zero-Tolerance Pre-Release Gates:** Separate language-slice reporting (**DE** vs. **EN**), **0% cross-user data leakage**, and **0% expired policy citations**.

---

## 6. Repository Contents & Roadmap

- [`index.html`](./index.html) — Interactive 6-Pillar Production Topology Explorer (**EN / DE**)
- [`docs/Agentic_HR_Architecture_Brief.pdf`](./docs/Agentic_HR_Architecture_Brief.pdf) — 3-page Executive Architecture & Engineering Brief (PDF)
- [`docs/ARCHITECTURE_BLUEPRINT.md`](./docs/ARCHITECTURE_BLUEPRINT.md) — Full Reference Architecture, 10 ADRs, Failure-Mode Matrix & Production Readiness Gates
- [`docs/EVALUATION_GUIDE.md`](./docs/EVALUATION_GUIDE.md) — Deep dive into RAG & Agent Evaluation, Paired Testing, and CI/CD Release Gates

### Planned Implementation Roadmap
- `backend/` — FastAPI + Orchestrator + Deterministic PEP Proxy + 6-Layer Output Validator
- `eval/` — Bilingual **DE / EN** golden dataset, retrieval/faithfulness evaluators, and multi-persona security tests

---

## Author

**Mohamed Azzam** — M.Sc. Autonomy Technologies (FAU Erlangen-Nürnberg) · B.Sc. Computer & Systems Engineering  
[LinkedIn](https://www.linkedin.com/in/mohamed-azzam-61407a227/) · [GitHub](https://github.com/MohamedAzzam4) · [Email](mailto:mohammed.abd.elrhman.azzam@gmail.com)
