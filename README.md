<div align="center">

![Chirag Gupta Terminal](./assets/hero-terminal.svg)

<p>
  <a href="https://linkedin.com/in/chiraggupta1706" target="_blank">
    <img src="https://img.shields.io/badge/LinkedIn-Connect-0A66C2?style=for-the-badge&logo=linkedin&logoColor=white" alt="LinkedIn" />
  </a>
  <a href="mailto:chirag1706gupta@gmail.com">
    <img src="https://img.shields.io/badge/Email-chirag1706gupta%40gmail.com-EA4335?style=for-the-badge&logo=gmail&logoColor=white" alt="Email" />
  </a>
  <a href="https://github.com/chirag876/EduLens-AI">
    <img src="https://img.shields.io/badge/Repo-EduLens--AI-7C3AED?style=for-the-badge&logo=github&logoColor=white" alt="EduLens-AI" />
  </a>
  <a href="https://github.com/chirag876/Smart-PDF-Extractor">
    <img src="https://img.shields.io/badge/Repo-SmartPDF-0284C7?style=for-the-badge&logo=github&logoColor=white" alt="SmartPDF" />
  </a>
</p>

</div>

---

### Core Builds & Production Snapshot

<div align="center">

![Bento Overview](./assets/bento-grid.svg)

</div>

---

### System Topology & Interactive Deep-Dives

<div align="center">

![System Blueprint](./assets/system-blueprint.svg)

</div>

Click any block below to inspect how these pieces fit together in practice:

<details>
<summary><b>1. How EduLens-AI Handles 400+ Page Docs Without Hallucinations (Click to Expand)</b></summary>
<br/>

* **Ingestion & Deduplication:** Parses PDFs/videos with `PyMuPDF`, computes content hashes to skip duplicates, splits into page-aware chunks, and generates dense embeddings in batches via `Sentence-Transformers`.
* **Retrieval & Guardrails:** Indexes vectors in `ChromaDB`, filters queries with relevance thresholds + harmful content checks, and adapts answer depth to the student's grade level.
* **Citations:** Returns LLM answers paired with exact page numbers so every claim can be verified.

</details>

<details>
<summary><b>2. How SmartPDF Combines Rules + Gemini LLM Safely (Click to Expand)</b></summary>
<br/>

* **Fast Path First:** Runs `Camelot` spatial layout parsing to extract structured tables cleanly without burning LLM tokens on standard layouts.
* **Deterministic Fallback:** When layouts are multi-column or non-standard, routes extraction to `Gemini API` and validates schema + confidence before normalizing with `Pandas`.

</details>

<details>
<summary><b>3. Career Timeline (3.2+ Years Across Backend, Cloud ETL & EdTech) (Click to Expand)</b></summary>
<br/>

* **Edufusion Tech (Sept 2025 – May 2026):** Built a `FastAPI` digital assessment engine, IST-validated exam registration with dynamic PDF admit cards, and `Zoom OAuth 2.0` live class scheduling with conflict checks (`MongoDB`, `AWS S3`, `Docker`).
* **D3V Technology Solutions (Apr 2025 – Jun 2025):** Architected an event-driven `GCP Cloud Functions` + `Pub/Sub` + `Asyncio` ETL pipeline for `BigQuery` migrations with `MySQL` metadata tracking and retry/audit logging.
* **Spectral Tech AI (Jan 2023 – Mar 2025):** Built `Flask` microservices with `CQRS` for CRM and time-tracking analytics, plus a `Django` collaborative whiteboarding POC with host-locked access control and PDF export.

</details>

---

### Language Breakdown

<div align="center">

<img src="https://github-readme-stats.vercel.app/api/top-langs/?username=chirag876&layout=compact&theme=tokyonight&hide_border=true&bg_color=070b14&title_color=38bdf8&text_color=e2e8f0" alt="Top Languages" />

</div>
