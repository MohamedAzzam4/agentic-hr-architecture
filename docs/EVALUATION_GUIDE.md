# Enterprise Agentic HR — RAG & Agent Evaluation Guide

Systematic quality assurance is the difference between an impressive HR chatbot demo and a trustworthy corporate system. This guide separates **RAG evaluation**, **Workflow/Agent evaluation**, **statistical comparison**, and **CI/CD pre-release gates**.

---

## 1. Core Principle: Separate Deterministic Tests From Statistical AI Evals

Never burn LLM tokens to test deterministic logic:
* **Unit & Integration Tests (`pytest`):** Routing rules, Entra ID JWT verification, SAP/UKG authorization guards, Pydantic schemas, Python eligibility/leave calculations, token/step budget caps, and idempotency keys.
* **Statistical AI Evaluations:** Bilingual natural-language understanding, policy retrieval accuracy, claim grounding, abstention behavior, and tool-selection trajectories across a curated **bilingual (`DE / EN`) golden dataset**.

---

## 2. Evaluating the RAG Pipeline (Separate Search From Writing)

If an answer is wrong, you must know whether **search failed** or **generation failed**:

| Layer | Metrics & Checks | What It Diagnoses |
| :--- | :--- | :--- |
| **Retrieval Quality** | • `Recall@k` — Is the required active policy chunk inside the top-$k$ retrieved results?<br/>• `MRR` (Mean Reciprocal Rank) — How high does the first relevant chunk rank?<br/>• `nDCG@k` — When multi-part policies are required, are key chunks ranked cleanly at the top? | Chunking boundaries, embedding vs. lexical (`BM25`) balance (`RRF k=60`), and reranker effectiveness. |
| **Metadata Filter Integrity** | • **Expired policy tests:** Index contains both a superseded 2023 document and an active 2026 update — verify `0%` retrieval of the 2023 version.<br/>• **Effective-date boundaries:** Test future-dated policies (`valid_from > today`).<br/>• **Site / entity scoping:** Retail branch vs. HQ queries pull only matching `site_scope`. | Ingestion hygiene and pre-retrieval metadata filter enforcement (`status=active`, `valid_from/to`, `site_scope`, `lang`). |
| **Generation Quality** | • **Faithfulness:** Every factual claim and rule maps directly to a retrieved `chunk_id` (no invented labor-law claims).<br/>• **Answer Relevance:** Directly addresses the user's question in their language (**DE** or **EN**).<br/>• **Honest Abstention:** Explicitly declines and escalates when retrieved evidence is missing or insufficient. | Prompt drift, lost-in-the-middle context bloat, and unsupported extrapolation. |

---

## 3. Evaluating Agents & Workflows

* **Trajectory & Tool Evaluation:**
  * **Tool Selection & Argument Accuracy:** Did the orchestrator choose the right read-only tool with valid typed arguments—and **never** accept an LLM-supplied `employee_id`?
  * **Safe Termination & Loop Control:** Does a bounded agent stop cleanly within `max_steps`, `max_tool_calls`, and wall-clock `deadline_ms`, and trigger `no-progress` detection when repeating identical tool calls?
  * **Escalation Recall:** On red-line inputs (*Kündigung*, *Abmahnung*, individual tax advice, Works Council disputes, payroll discrepancies), prioritize near-100% escalation recall over inflating "deflection rate."
* **Paired Architecture Comparison:**
  * Whenever deciding whether to upgrade from a **Controlled Workflow** (Stage 2–3) to a **Bounded Agent** (Stage 4) or **Multi-Agent Topology** (Stage 6), run every candidate on the **exact same test set**.
  * Evaluate jointly across **task success (with 95% Wilson confidence intervals)**, **paired McNemar significance**, **p95 tail latency**, and **cost per accepted task** (`total inference + retries + escalation cost / accepted tasks`).
  * Only adopt higher autonomy when the paired measurement proves the gain outweighs added latency, cost, and variance.

---

## 4. Three-Layer Evaluator Hierarchy

1. **Deterministic Oracles (Fastest & Binary):** Expected route enum, tool call match, numerical equivalence with live API / Python calculator, `chunk_id` existence in retrieved set, URL allowlist compliance, and `0%` cross-user leakage.
2. **Evidence-Grounded LLM-as-a-Judge:** Explicit scoring rubrics for language quality, tone, and completeness across large bilingual suites—**calibrated against human ratings (Cohen's $\kappa$)** to control verbosity and self-enhancement biases.
3. **Human HR Specialist Review (Gold Standard):** Periodic stratified sampling (using MinHash diversity sampling on **anonymized, PII-redacted** traces) reviewed by HR subject-matter experts for German labor-law nuance and policy drift.

---

## 5. Pre-Release CI/CD Gates & Continuous Feedback Loop

* **Language Slice Parity:** Always report **German (`DE`)** and **English (`EN`)** pass rates separately so English gaps never hide inside German averages (plus mixed DE/EN code-switching queries).
* **Zero-Tolerance Safety Gates (Hard Fail on Any Violation):**
  * `0%` cross-employee data leakage across multi-persona staging runs (Employee A, Employee B, Manager, HR Specialist, Branch Staff).
  * `0%` citation of expired or wrong-site policies.
  * `0` raw prompts, `Art. 9` special-category strings, or personal IDs in OpenTelemetry spans (`BetrVG § 87(1)(6)` compliant).
* **Regression Flywheel:** Anonymized real production edge cases and HR-reviewed misses flow continuously back into the golden regression dataset before every prompt, model, or policy-index release.
