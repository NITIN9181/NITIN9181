8RRASSZQ
# Nitin Savio Bada — Low-Latency Systems & Quantitative Developer

🔗 [Portfolio](https://nitinsaviobada.github.io/) • 📧 nitinsaviobada@gmail.com • 💼 [LinkedIn](https://linkedin.com/in/nitinsaviobada) • 🏆 [LeetCode Knight (Top 3%)](https://leetcode.com/u/savio0000000000/)

![C++20](https://img.shields.io/badge/C%2B%2B-20-00599C?logo=c%2B%2B) ![Lock-free](https://img.shields.io/badge/Lock--free-%E2%9C%93-success) ![SIMD](https://img.shields.io/badge/SIMD-AVX2-blue) ![jemalloc](https://img.shields.io/badge/jemalloc-contributor-FFD21E?logo=gnu) ![LeetCode](https://img.shields.io/badge/LeetCode-Knight-brightgreen)

I design and build the **core systems behind quantitative trading**: lock-free matching engines, zero-allocation market-data ingestion, and fast derivatives pricing — with the latency discipline HFT demands (cache-line alignment, correct memory ordering, no heap on the hot path).

> My edge: a **systems-engineering foundation + a quantitative background**. The same discipline that yields a 270 ns order book (cache alignment, zero allocs, acquire/release ordering) is what makes ML/analytics pipelines fast and reliable.

---

## 🚀 Flagship Low-Latency & Quant Systems (C++20)

| Project | What it shows | Key numbers |
| --- | --- | --- |
| [**Quant-Data / hft-market-replay**](https://github.com/NITIN9181/hft-market-replay) | Market-data ingestion + **deterministic replay** (Binance/OKX → SBE → lock-free SPSC → Arrow/Parquet). Eliminates look-ahead bias for backtests. | Sub-µs hot path · zero-alloc SBE · pybind11 replay |
| [**Ultra-Low-Latency LOB**](https://github.com/NITIN9181/ultra-low-latency-lob) | Lock-free limit order book: limit/market/stop/iceberg, FIFO & pro-rata. Documented memory model. | **~270 ns** median add · 2.5M msg/s · slab allocator |
| [**High-Perf Derivatives API**](https://github.com/NITIN9181/high-perf-derivatives-api) | C++20 options pricing + Greeks, Pybind11 bindings, AVX2. | **39.5×** vs QuantLib · SIMD-vectorized |

---

## 🎓 Quantitative & Systems Background

- **M.Sc Mathematics & Computing** — Stochastic Calculus, Numerical Linear Algebra, Convex Optimization. CGPA **8.89/10 (Top 3%)**.
- **Open-source contributor — [jemalloc](https://github.com/jemalloc/jemalloc)** (memory allocator used by Meta, Firefox, Redis): merged PRs [#2815](https://github.com/jemalloc/jemalloc/pull/2815) (leak fix) + [#2892](https://github.com/jemalloc/jemalloc/pull/2892) (lock-rank fix).
- **LeetCode Knight (Top 3%)** — strong algorithmic fundamentals.

---

## 🛠️ Tech Stack (deepest first)

- **Systems / C++:** C++20 (concepts, atomics, lock-free), custom allocators (slab/arena), cache-line optimization, SIMD (AVX2), `perf`, Google Benchmark, CMake, vcpkg.
- **Quant / Math:** stochastic calculus, numerical methods, options pricing & Greeks, market microstructure, backtesting.
- **Data & Interop:** Apache Arrow, Parquet (Zstd), Simple Binary Encoding (SBE), pybind11 (GIL-released).
- **Applied ML (secondary):** FastAPI, Next.js, LLMs/RAG, anomaly detection — used to build the analytics/ML layer on top of systems work.

---

## 🤖 Production & Applied AI (secondary)

End-to-end shipped products in fintech/accounting (showcase execution, not my primary focus):
- [Receipt → Journal Entry AI](https://github.com/NITIN9181/Artificial-Intelligence-Receipt-to-Journal-Entry-Generator) · [AP Workflow AI Agent](https://github.com/NITIN9181/Accounts-Payable-Workflow-AI-Agent) · [Bank Anomaly Detection Engine](https://github.com/NITIN9181/Bank-Anomaly-Detection-Engine)

---

## 🎯 Current Status

**Open to HFT / quantitative systems / low-latency infrastructure roles** (junior → mid). Visa sponsorship open (Indian passport), Immediate. Remote/global.

💬 Let's talk: nitinsaviobada@gmail.com
