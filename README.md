# Abhimanyu Dutta

Computer Science undergraduate at DSCE Bengaluru (`2027`) focused on reliable financial systems, resilient data pipelines, and grounded AI infrastructure.

[Portfolio](https://caravaleer.github.io) · [LinkedIn](https://www.linkedin.com/in/abhimanyudutta01) · [Email](mailto:abhimanyudutta001@gmail.com)

---

## Experience & Research

- **Full Stack Development Intern, Atlas Systems** — Built multi-tenant authentication and RBAC on `.NET 10` Azure Functions, and shipped autonomous AI orchestration workflows across 2 engineering teams.
- **Software Engineer Intern, CREDFIT** — Engineered a real-time Tally-to-Frappe/ERPNext financial and inventory synchronization pipeline processing 5,000+ daily records with bounded retries and idempotent writes.
- **Research** — Co-author of *"Confidence-Driven Backdoor Poisoning in Text Classification"* (under review at *IEEE Transactions on Information Forensics and Security (T-IFS)*).
- **Education** — B.E. in Computer Science & Engineering, Dayananda Sagar College of Engineering (DSCE), Bengaluru (`2027`).

---

## Flagship Engineering Repositories

| Project | Domain & Stack | Architectural Guarantees | Links |
| :--- | :--- | :--- | :--- |
| **[Metric](https://github.com/Caravaleer/metric)** | Peer-to-peer fair lending & private credit network<br/>`Next.js` · `TypeScript` · `MongoDB` | Double-entry ledger written inside MongoDB transactions with a balance verifier, integer minor-unit money, `Idempotency-Key` protection on every money movement, and an explainable 300–850 credit score from a reproducible, calibrated logistic-regression pipeline (evaluation report included). | [Repository](https://github.com/Caravaleer/metric)<br/>[Architecture](https://github.com/Caravaleer/metric/blob/main/docs/ARCHITECTURE.md) |
| **[Axiom](https://github.com/Caravaleer/finance-analysis-tool)** | Personal finance ledger & cashflow analytics<br/>`FastAPI` · `PostgreSQL (Supabase)` · `React` · `Vercel` | Exact `Decimal` money (`NUMERIC(12,2)`, SQL-side exact aggregation), `Idempotency-Key` replay with client-side retry, SHA-256 statement dedup that never drops genuine repeat purchases, and per-visitor demo sandboxes. CI runs the suite on SQLite and PostgreSQL. | [Repository](https://github.com/Caravaleer/finance-analysis-tool)<br/>[Live App](https://finance-analysis-tool.vercel.app)<br/>[Architecture](https://github.com/Caravaleer/finance-analysis-tool/blob/main/docs/ARCHITECTURE.md) |
| **[AETOS](https://github.com/Caravaleer/Aetos)** | Automated technology & patent intelligence engine<br/>`Python` · `JavaScript` | Strict deterministic vs. LLM boundary: quantitative analytics run deterministically, while LLM synthesis is gated by source-grounding safeguards and retry-safe ingestion. | [Repository](https://github.com/Caravaleer/Aetos)<br/>[Architecture](https://github.com/Caravaleer/Aetos/blob/main/docs/ARCHITECTURE.md) |

---

## Engineering Principles

- **Correctness over cleverness** — Financial state demands hard invariants: balanced double-entry ledgers, exact minor-unit/`Decimal` arithmetic, and schema constraints enforced at the persistence layer rather than by convention.
- **Design for retries** — Networks drop, webhooks duplicate, and third-party ERPs time out. Every write path should assume at-least-once delivery and remain safe under replay via explicit idempotency keys and transactional boundaries.
- **Deterministic boundaries around AI** — Keep scoring, math, and state transitions in deterministic, testable code. Treat LLMs as bounded synthesis layers wrapped with source-grounding checks and structured validation.
- **Written clarity** — Architecture documents, failure modes, and trade-offs should be legible before anyone reads the implementation. Clear writing exposes fuzzy system design early.

---

## Technical Toolkit

| Area | Technologies |
| :--- | :--- |
| **Languages** | Python, TypeScript, JavaScript, C#, SQL, C, C++ |
| **Backend & Cloud** | FastAPI, .NET 10, Azure Functions, Flask, Node.js, Frappe / ERPNext, Multi-Tenant Auth & RBAC |
| **Data & Storage** | PostgreSQL, Supabase, MongoDB, SQLite, MySQL, Microsoft SQL Server |
| **Frontend & Delivery** | React, Next.js, Tailwind CSS, Vite, HTML5 / CSS3, Vercel |
| **ML & Applied AI** | scikit-learn, Pandas, NumPy, Calibrated Risk Modeling, Autonomous AI Orchestration |
| **Tooling** | Git, GitHub Actions, pytest, Vitest, Docker, Postman |
