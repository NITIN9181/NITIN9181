<!-- Banner: Create a 1280x320 dark banner with monospace font: 
     "sub-μs trading systems in modern C++" 
     Use: https://github.com/kyechan99/capsule-render or custom SVG -->

<p align="center">
  <img src="https://capsule-render.vercel.app/api?type=waving&color=0:1a1a2e,50:16213e,100:0f3460&height=200&section=header&text=Nitin%20Savio%20Bada&fontSize=42&fontColor=e94560&animation=fadeIn&fontAlignY=35&desc=Quantitative%20Developer%20%7C%20Sub-%CE%BCs%20Trading%20Infrastructure&descAlignY=55&descSize=18"/>
</p>

<h3 align="center">
  <samp>
    <a href="mailto:nitinsaviobada@gmail.com">contact</a> ·
    <a href="https://linkedin.com/in/nitinsaviobada">linkedin</a> ·
    <a href="https://leetcode.com/u/nitinsaviobada">leetcode</a> ·
    <a href="https://nitinsaviobada.github.io/resume.pdf">cv</a>
  </samp>
</h3>

<p align="center">
  <img src="https://img.shields.io/badge/C++-17/20-00599C?logo=c%2B%2B&logoColor=white&style=flat-square"/>
  <img src="https://img.shields.io/badge/Python-3.11-3776AB?logo=python&logoColor=white&style=flat-square"/>
  <img src="https://img.shields.io/badge/Focus-Low_Latency-e94560?style=flat-square"/>
  <img src="https://img.shields.io/badge/Domain-HFT_/_Prop_Trading-0f3460?style=flat-square"/>
  <img src="https://img.shields.io/badge/Status-Open_to_Work-success?style=flat-square"/>
</p>

---

## ⚡ Sub-Microsecond Systems Engineer

**M.Sc Mathematics & Computing** · CGPA 8.89/10 (Top 3) · **LeetCode Guardian** (Global Top 2%, Rating 2000+)

I design and implement **production trading infrastructure** in modern C++ with measured wire-to-wire latencies under 500ns. Specialized in lock-free concurrency, cache-aware data structures, and kernel-bypass networking for systematic strategies.

> **Currently:** Implementing LSM-tree tick storage with nanosecond-order temporal indexing.  
> **Reading:** *Inside the Black Box* (Rishi K. Narang) · *The Linux Programming Interface* (Michael Kerrisk)

---

## 🎯 Systems I Have Built

| System | Latency | Throughput | Architecture | Verification |
|--------|---------|------------|--------------|--------------|
| **Lock-Free Order Book** | **<450ns** wire-to-wire | 1.2M events/sec | SPSC lock-free queues, cache-line padding, dense price-level arrays, branchless hot-path | `rdtsc` on Intel Xeon Gold 6248R, `perf stat` cache-miss profiling, 98% branch prediction accuracy |
| **Derivatives Pricer** | **<12ms** per 10M paths | 833K paths/ms | AVX-512 vectorized Monte Carlo, Sobol quasi-random sequences, pybind11 zero-copy bindings | Convergence vs. analytical BS (RMSE < 1e-4), `perf` SIMD utilization > 92% |
| **Market Replay Engine** | **<2µs** replay tick-to-strategy | 50GB+ PCAP ingestion | DPDK kernel-bypass, custom flat-binary serialization, sequential mmap I/O | Deterministic replay: identical strategy outputs across 1000 runs |
| **jemalloc Hot-Path** | **-4%** L1/L2 cache misses | — | Concurrent thread-caching arena optimization, false-sharing elimination | `perf stat` before/after on `malloc` microbenchmark, merged PR #2967 |

---

## 🧮 Quant Models Implemented

| Model | Method | Convergence | Implementation Detail |
|-------|--------|-------------|----------------------|
| **Black-Scholes** | Closed-form + Greeks | Exact | Analytical delta/gamma/vega/theta/rho, verified against QuantLib |
| **Monte Carlo** | Quasi-random Sobol, antithetic variates | O(1/N) variance decay | AVX-512 batch path generation, Box-Muller normal transform, early-exercise boundary for American options |
| **Stochastic Volatility** | Heston model, Milstein scheme | Δt = 1/252, 1M paths | Full truncation scheme for Feller condition, characteristic function pricing for benchmark |

---

## 🏗️ Architecture Depth

**Lock-Free Concurrency**
- SPSC/MPSC queues via `std::atomic` with acquire-release semantics
- Cache-line padding (`alignas(64)`) to eliminate false sharing
- Memory ordering: `memory_order_relaxed` where safe, `acquire/release` on synchronization points

**Cache-Aware Design**
- Dense arrays for O(1) price-level access (no hash maps on hot path)
- Branch prediction: `__builtin_expect` on order-type dispatch, 98%+ accuracy measured
- NUMA-aware thread pinning via `sched_setaffinity`

**Kernel-Bypass Networking**
- DPDK poll-mode driver, zero-copy packet processing
- TCP/UDP multicast tuning: `SO_BUSY_POLL`, `SO_TIMESTAMPING`, disabled NAPI
- Custom binary serialization: fixed-size structs, no heap allocation on decode

---

## 📂 Pinned Repositories

| Repo | Metric | Stack | Topics |
|------|--------|-------|--------|
| [`cpp-lockfree-orderbook`](https://github.com/nitinsaviobada/cpp-lockfree-orderbook) | **<450ns** wire-to-wire | C++17, Boost.Lockfree, `alignas(64)` | `high-frequency-trading` `low-latency` `cpp17` `lock-free` `matching-engine` |
| [`simd-derivatives-pricer`](https://github.com/nitinsaviobada/simd-derivatives-pricer) | **10M paths <12ms** | C++20, AVX-512, pybind11, Python | `quantitative-finance` `monte-carlo` `simd` `pybind11` `options-pricing` |
| [`dpdk-market-replay`](https://github.com/nitinsaviobada/dpdk-market-replay) | **50GB+ PCAP, 300% faster** | C++, DPDK, flatbuffers | `hft` `backtesting` `kernel-bypass` `pcap` `market-data` |
| [`jemalloc-cache-optimization`](https://github.com/nitinsaviobada/jemalloc-cache-optimization) | **-4% cache misses** | C, jemalloc, `perf` | `memory-allocator` `performance-engineering` `cache-optimization` `open-source` |

---

## 🏆 Signals & Social Proof

**Competitive Programming**
- **LeetCode Guardian** — [Rating 2000+](https://leetcode.com/u/nitinsaviobada) · Global Top 2% · 500+ problems
- Consistent top 3% in weekly contests under strict time constraints

**Open Source**
- **jemalloc** — [PR #2967](https://github.com/jemalloc/jemalloc/pull/2967): 4% L1/L2 cache miss reduction in concurrent allocation hot-path
- Methodology: `perf stat` cache-miss profiling, arena false-sharing elimination

**Education**
- **M.Sc Mathematics and Computing** — Stochastic Calculus · Numerical Linear Algebra · Convex Optimization

---

## 📬 Hire Me

**Target Roles:** Quantitative Developer · Low-Latency C++ Engineer · HFT Systems Engineer  
**Locations:** London · Singapore · Hong Kong · Dubai · Remote  
**Visa:** Available for sponsorship (Indian passport)  
**Email:** [nitinsaviobada@gmail.com](mailto:nitinsaviobada@gmail.com)  
**CV:** [nitinsaviobada.github.io/resume.pdf](https://nitinsaviobada.github.io/resume.pdf)

<p align="center">
  <img src="https://capsule-render.vercel.app/api?type=waving&color=0:1a1a2e,50:16213e,100:0f3460&height=100&section=footer"/>
</p>
