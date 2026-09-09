# Nitin Savio Bada
**Full-Stack AI Engineer** • India (Remote) • Open to Work

🔗 **Portfolio:** [nitinsaviobada.github.io](https://nitinsaviobada.github.io)  
📧 **Email:** nitinsaviobada@gmail.com  
💼 **LinkedIn:** [in/nitinsaviobada](https://linkedin.com/in/nitinsaviobada)  
🏆 **LeetCode:** [Guardian (2000+, Top 2%)](https://leetcode.com/u/savio0000000000/)

![Python](https://img.shields.io/badge/Python-3.12-3776AB?logo=python&logoColor=white)
![FastAPI](https://img.shields.io/badge/FastAPI-0.115-009688?logo=fastapi&logoColor=white)
![Next.js](https://img.shields.io/badge/Next.js-16-000000?logo=next.js&logoColor=white)
![TypeScript](https://img.shields.io/badge/TypeScript-5-3178C6?logo=typescript&logoColor=white)
![C++](https://img.shields.io/badge/C%2B%2B-20-00599C?logo=c%2B%2B&logoColor=white)
![PostgreSQL](https://img.shields.io/badge/PostgreSQL-15-4169E1?logo=postgresql&logoColor=white)
![Docker](https://img.shields.io/badge/Docker-2496ED?logo=docker&logoColor=white)

---

## 👋 About Me

**Full-stack AI Engineer** building production ML/LLM systems for finance & accounting. I combine **modern AI application development** (FastAPI, Next.js, LLMs, RAG, agentic workflows) with **deep systems engineering** (C++20, lock-free concurrency, sub-microsecond latency) — enabling me to build AI systems that are not just smart, but *fast, reliable, and production-grade*.

**Education:** M.Sc Mathematics & Computing (CGPA 8.89/10, Top 3%)  
**Target:** Junior Full-Stack AI Engineer · India-Remote · Visa sponsorship open

---

## 🚀 Flagship AI Projects

| Project | Demo | Stack | Highlight |
|---------|------|-------|-----------|
| [**Receipt → Journal Entry Generator**](https://github.com/NITIN9181/Artificial-Intelligence-Receipt-to-Journal-Entry-Generator) | 🌐 [Live](https://artificial-intelligence-receipt-to.vercel.app) · 📖 [API](https://ai-receipt-journal.onrender.com/docs) | FastAPI, Next.js 16, NVIDIA NIM, Supabase, Prisma | **Multimodal LLM → balanced double-entry journal entries** with strict validation, quarantine, and human-in-loop review |
| [**AP Workflow AI Agent**](https://github.com/NITIN9181/Accounts-Payable-Workflow-AI-Agent) | 🌐 [Live](https://ap-workflow-frontend.vercel.app) | FastAPI, React 18, Tesseract OCR, scikit-learn, Redis | **End-to-end invoice automation**: ingestion → OCR → 3-way matching → ensemble anomaly detection (Z-Score + Isolation Forest) → LLM explanations |
| [**Bank Anomaly Detection Engine**](https://github.com/NITIN9181/Bank-Anomaly-Detection-Engine) | 🌐 [Live](https://bank-anomaly-detection-engine.vercel.app/) · 📖 [API](https://bank-anomaly-engine-latest.onrender.com/api/v1) | FastAPI, React, Isolation Forest, D3.js, Plaid API | **Real-time fraud detection** with explainability (confidence gauges, feature contributions, what-if simulator) + cross-account fraud ring detection |
| [**Flight Price Volatility Engine**](https://github.com/NITIN9181/farecast-apac-APAC-Flight-Price-Volatility-Engine) | 💻 Local (GCP required) | BigQuery ML, FastAPI, React, dbt | **MLOps pipeline**: synthetic fare data → BQML boosted trees → BUY/WAIT/WATCH verdicts → CFAR insurance pricing |
| [**LearnForge AI Course Player**](https://github.com/NITIN9181/LearnForge-AI-Course-Player-Live-Workspace) | 💻 Local (`npm run dev` → `localhost:3000`) | Next.js 16, NVIDIA NIM/Groq, SSE streaming, LangChain | **Split-pane AI tutor**: MDX lessons + live streaming chat with per-lesson personas, task validation, hint system |
| [**TieOut Reconciliation Agent**](https://github.com/NITIN9181/TieOut-AI-assisted-reconciliation-agentic-month-end-close) | 💻 Local (`uvicorn tieout.api:app --reload`) | FastAPI, SQLAlchemy, Pydantic, Hypothesis | **Agentic month-end close**: deterministic matching (1:1, 1:many, many:many) + AI semantic matching suggestions + approval workflows |

> **Legend:** 🌐 = Live deployed · 💻 = Local demo (run commands shown) · 📖 = API documentation

---

## ⚙️ Systems Engineering Depth (My Differentiator)

> *Why a "systems" background matters for AI Engineering:* Building production AI systems requires more than model prompting — it demands **latency optimization, memory management, concurrency correctness, and infrastructure awareness**. My C++/quant background gives me this foundation.

| Project | Systems Skill | AI Engineering Relevance |
|---------|---------------|--------------------------|
| [**Ultra-Low Latency LOB**](https://github.com/NITIN9181/ultra-low-latency-lob) | Lock-free SPSC, slab allocator, 270ns latency, 2.5M msg/sec | **LLM serving optimization**: zero-allocation hot paths, cache-line alignment, lock-free queues → directly applicable to high-throughput inference servers |
| [**Derivatives Pricing Engine**](https://github.com/NITIN9181/high-perf-derivatives-api) | C++20, Pybind11, AVX2, 39.5x vs QuantLib | **Model serving architecture**: batch pre-computation, vectorized inference, fallback chains → pattern for efficient LLM batching & caching |
| [**Market Data Pipeline**](https://github.com/NITIN9181/hft-market-replay) | SBE codec, Parquet/Arrow, deterministic replay >1.5M events/sec | **Data engineering for ML**: binary serialization, columnar storage, reproducible replay → feature store / training pipeline patterns |
| **jemalloc Contributor** | Memory allocator internals, lock-rank debugging | **Production infrastructure**: understanding allocator behavior → debugging OOM, latency spikes in GPU/CPU inference workloads |

**Key Insight:** The same engineering discipline that achieves **270ns order-book latency** (cache-line alignment, zero allocations, correct memory ordering) translates directly to **optimizing LLM inference pipelines, building custom model servers, and debugging production AI latency issues**.

---

## 🛠 Technical Competencies

### AI / ML Engineering
- **LLM Applications**: NVIDIA NIM, Groq, OpenAI-compatible APIs, LangChain, SSE streaming, RAG, agentic workflows
- **ML Models**: Isolation Forest, Z-Score ensembles, XGBoost, BQML, scikit-learn, feature engineering
- **Computer Vision**: Tesseract OCR, multimodal vision LLMs (Llama-4-Maverick, Qwen2.5-VL)
- **Evaluation & Guardrails**: Confidence scoring, fallback chains, adversarial testing, what-if analysis

### Full-Stack Development
- **Backend**: FastAPI (async, WebSocket, background tasks), Pydantic v2, SQLAlchemy 2.0, Alembic
- **Frontend**: Next.js 16 (App Router), React 19, TypeScript strict, Tailwind CSS, TanStack Query, shadcn/ui
- **Database**: PostgreSQL (Supabase), SQLite (local), Prisma ORM, Redis (caching, queues, pub/sub)
- **DevOps**: Docker, GitHub Actions CI/CD, Vercel, Render, BigQuery, GCP Pub/Sub

### Systems & Infrastructure (The "Senior" Signal)
- **C++20**: Templates, concepts, `std::execution`, atomics (`acquire/release`), lock-free data structures
- **Performance**: Custom allocators (slab, arena), cache-line optimization, SIMD (AVX2), `perf` profiling
- **Concurrency**: SPSC/MPSC queues, sole-writer architectures, false-sharing elimination
- **Build Systems**: CMake, vcpkg, FetchContent, cross-platform (MSVC, GCC, Clang)

---

## 🏆 Signals & Recognition

### Open Source Contributions
- **jemalloc** — Merged PRs [#2815](https://github.com/jemalloc/jemalloc/pull/2815) (memory leak fix) + [#2892](https://github.com/jemalloc/jemalloc/pull/2892) (lock-rank fix) — allocator used by Meta, Firefox, Redis
- **seastar** (ScyllaDB), **folly** (Meta), **pydantic**, **quickfix**, **concurrentqueue** — Active forks for learning/contributing

### Competitive Programming
- **LeetCode Guardian** — Rating 2000+ · Global Top 2% · 500+ problems solved
- Consistent Top 3% in weekly contests under strict time constraints

### Education
- **M.Sc Mathematics & Computing** — Stochastic Calculus, Numerical Linear Algebra, Convex Optimization, CGPA 8.89/10 (Top 3)

---

## 🎯 Seeking: Junior Full-Stack AI Engineer (India-Remote)

**Ideal Role:** Building production AI/ML features end-to-end — from data pipelines and model serving to React/Next.js interfaces and developer experience.

**What I Bring:**
- ✅ **Full-stack AI delivery**: 6+ shipped projects with live demos (FastAPI + Next.js + LLMs)
- ✅ **Systems thinking**: Can optimize inference latency, debug memory issues, design scalable APIs
- ✅ **Finance domain**: Accounting workflows, anomaly detection, reconciliation, pricing models
- ✅ **Production habits**: CI/CD, testing (pytest, Vitest, Playwright), type safety, observability
- ✅ **Learning velocity**: Self-taught C++20, Rust, Scala, ZIO, modern React — all via building real systems

**Visa:** Indian passport · Open to sponsorship for international remote roles  
**Availability:** Immediate · Notice period: 30 days

---

> *"The best AI engineers are systems engineers who understand that models are just one component in a production pipeline."*

**Let's connect:** [Email](mailto:nitinsaviobada@gmail.com) · [LinkedIn](https://linkedin.com/in/nitinsaviobada) · [LeetCode](https://leetcode.com/u/savio0000000000/)
