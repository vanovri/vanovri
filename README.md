# Ardhya Novri Ramadhan

Electrical Engineering graduate (S.T., Diponegoro University, GPA 3.43/4.00) and **Electrical Staff Intern at PT Denki Engineering** (MagangHub Kemnaker Batch 3, since Nov 2026), based in Bekasi, Indonesia. I build zero-wrapper **Rust/WebAssembly systems engines**, **4 GB VRAM AI/ML pipelines**, **deterministic CAD & security verification toolkits**, and **STM32/DSP embedded software**. Every benchmark links directly to reproducible tests, CI runs, and machine-readable JSON ledgers.

[![Portfolio](https://img.shields.io/badge/Portfolio-ardhyanovri.my.id-0B5FC4?style=flat-square)](https://ardhyanovri.my.id)
[![Live WASM Labs](https://img.shields.io/badge/Rust_WASM_Labs-7%2F7_VERIFIED_LIVE-0B6B46?style=flat-square)](https://ardhyanovri.my.id/labs)
[![Curated Projects](https://img.shields.io/badge/Curated_Cards-20_(66_Indexed)-111317?style=flat-square)](https://ardhyanovri.my.id/projects)
[![CI Status](https://img.shields.io/badge/Flagship_CI-GREEN-0B6B46?style=flat-square)](https://github.com/vanovri?tab=repositories)
[![LinkedIn](https://img.shields.io/badge/LinkedIn-in%2Fdhya-0A66C2?style=flat-square)](https://www.linkedin.com/in/dhya/)

---

## Try Live in Your Browser (Zero Install, COOP/COEP Isolated)

All **7 pure-Rust systems engines** (`61` crates, `142,077` Rust LOC, `v1.0.0-verified-live`) run directly inside your browser via WebAssembly at **[ardhyanovri.my.id/labs](https://ardhyanovri.my.id/labs)** with SHA-256 verified telemetry manifests:

| Live Studio | Engine Domain | Verified Canonical Metric | Launch Live | Source Repo |
| --- | --- | --- | --- | --- |
| **VoltKernel** | Industrial Power Systems, Custom Topology & IEC 60617 CAD | `64,662` Polar NR solves/s (`15.46 us`), `1,000/1,000` invariants, `12/12` Python oracle (`7 mW` residual), `0` deps, `#![forbid(unsafe_code)]` (`386.89 KB` WASM) | [Open Studio](https://ardhyanovri.my.id/labs/volt-kernel) | [`volt-kernel`](https://github.com/vanovri/volt-kernel) |
| **KronosLOB** | Lock-Free L3 Matching Engine & FIX/ITCH/OUCH | `4,135,087 orders/s`, `206 ns` p50 / `616 ns` p99, `87 ns` cancel, `0` hot-path allocs (`381.98 KB` WASM) | [Open Studio](https://ardhyanovri.my.id/labs/kronos) | [`kronos-lob`](https://github.com/vanovri/kronos-lob) |
| **VectraDB** | Vectorized Columnar OLAP SQL & PGWire v3 | `22/22` TPC-H vs SQLite (`SF=0.01`), `6.96x` comp, `261.53 ms` geomean, `25,000` SQLsmith (`2,035.14 KB` WASM) | [Open Studio](https://ardhyanovri.my.id/labs/vectradb) | [`vectradb`](https://github.com/vanovri/vectradb) |
| **AegisBox** | Linux Micro-Sandbox (`userfaultfd` CoW + cBPF) | `0.009 ms` p50 CoW restore (`867.09x`), `97.77%` PSS savings, `44/44` red-team + `100k` fuzz (`326.52 KB` WASM) | [Open Studio](https://ardhyanovri.my.id/labs/aegis) | [`aegis-box`](https://github.com/vanovri/aegis-box) |
| **NovaServe** | PagedAttention & RadixAttention LLM Engine | `11.17x` Radix TTFT (`95.8%` hit), `4.27x` ITL p99, `1.61x` Spec K=4, `5,000/5,000` JSON-DFA (`1,244.87 KB` WASM) | [Open Studio](https://ardhyanovri.my.id/labs/novaserve) | [`novaserve`](https://github.com/vanovri/novaserve) |
| **SpectreMesh** | Pure-Rust eBPF XDP & Zero-MITM TLS 1.3 | `10.10 Mpps` XDP (`99.00 ns/pkt`), `1,094.9k req/s` L7, `+48.99 us` TLS 1.3, `8/10` `#![deny(unsafe_code)]` (`256.03 KB` WASM) | [Open Studio](https://ardhyanovri.my.id/labs/spectre) | [`spectre-mesh`](https://github.com/vanovri/spectre-mesh) |
| **DST-KV** | Sans-I/O Raft KV & Time-Travel Simulator | `10,000` Wing-Gong seeds (`533,348` ops, `0` violations), `98,286` WAL cuts, `822 ms` SIGKILL failover (`546.72 KB` WASM) | [Open Studio](https://ardhyanovri.my.id/labs/dst-kv) | [`dst-kv`](https://github.com/vanovri/dst-kv) |

---

## Flagship Open-Source Repositories

| Repository | Release / CI | Verified Engineering Proof | Case Study |
| --- | --- | --- | --- |
| [**`dl-portfolio-suite`**](https://github.com/vanovri/dl-portfolio-suite) | `v1.0.0` · MIT · CI Green | **13 cross-domain PyTorch Deep Learning systems** trained on a 4 GB GTX 1650 Ti (`149/149` pytest PASS, peak VRAM `17.4-2,635.5 MB`): Landslide4Sense 14-Band (`0.9771` AUC), WESAD Bi-LSTM (`89.33%` Acc), IceCube 3D Neutrino (`5.65 deg` MAE), 4-Qubit Quantum-DL (`0.9350` BBBP AUC), IndoBERT SmSA (`90.00%` Acc), Corrosion U-Net (`197 FPS`). | [13 DL Domains](https://ardhyanovri.my.id/blog/13-dl-domains-4gb-vram) |
| [**`ai-systems-4gb-vram`**](https://github.com/vanovri/ai-systems-4gb-vram) | `v1.0.0` · MIT · CI Green | **10 end-to-end AI/ML systems on 4 GB VRAM** (`151/151` pytest PASS): Neural Pong World Model (`101.2 FPS`, `0` game engine imports), Pure NumPy INT4 + GPTQ-lite (`-67.70%` Layer-10 L2 err), `Qwen3-0.6B` LoRA (`84.59%` Banking77), Two-Tower RecSys (`4.23x` Recall@10), Hybrid RAG (`1.00` MRR/Refusal). | [10 AI Systems](https://ardhyanovri.my.id/blog/10-ai-systems-4gb-vram) |
| [**`prompt-shield-eval`**](https://github.com/vanovri/prompt-shield-eval) | `v1.2.0` · MIT · 3-Job CI | **Hybrid TypeScript LLM prompt injection & MCP guardrail** (`42/42` Vitest): `0`-dep Core (`0.024 ms` p50 / `0.086 ms` p99 on `v1.2` suite), `PI-15` Cross-Agent Confused Deputy & `PI-16` Indonesian colloquial rules, optional `104.2 KB` ONNX INT8 Cascade (`100%` TPR / `0.00%` FPR), and MCP Middleware (`20/20` hijacks blocked). | [LLM Security](https://ardhyanovri.my.id/projects/prompt-shield-eval) |
| [**`dwg-live-takeoff`**](https://github.com/vanovri/dwg-live-takeoff) | `v0.2.0` · MIT · CI | **Local DWG/DXF CAD & PUIL 2020 / IEC 60364 MEP takeoff studio** (`98/98` pytest PASS): `ezdxf` R2018 parser, IEC/PUIL feeder & soil `k1` sizer, JIS Type E / PVC HI conduit fill & Band I/II segregation, zip-bomb/XXE-hardened BOQ formula linter, `16`-tool stdio MCP server, and `4` CLI subcommands. | [DWG Takeoff](https://ardhyanovri.my.id/projects/dwg-live-takeoff) |
| [**`openbot-usage-monitor`**](https://github.com/vanovri/openbot-usage-monitor) | `v0.1.0` · MIT · 3-OS CI | **Zero-dependency multi-LLM quota, token analytics & ACP sidebar monitor** (`59/59` hermetic pytest PASS, stdlib-only Python 3.11+): cross-OS Windows/macOS/Linux, strict read-only SQLite, `--redact-emails` default ON, self-contained HTML+SVG dashboard, and JSON-RPC 2.0 ACP server. | [Projects](https://ardhyanovri.my.id/projects) |
| [**`hyperion-omega`**](https://github.com/vanovri/hyperion-omega) | `20/20` CI Green | **20-channel (`CH01`-`CH20`) institutional exchange & verified systems monorepo** (Rust, Go, Python/Z3, TS/Next.js, Solidity, Wasmtime, eBPF/XDP): `98.52%` mutation kill, `0 B/cycle` 500k soak, `1,441.4 req/s` chaos crucible (`p99 9.93 ms`), `21/21` Wave 6 PASS. | [HYPERION](https://ardhyanovri.my.id/projects/hyperion-omega) |
| [**`maganghub-nextjs-seo-blueprint`**](https://github.com/vanovri/maganghub-nextjs-seo-blueprint) | `v1.0.0` · MIT · CI Green | **Next.js App Router SEO, Google for Jobs JSON-LD, 410 Guard & GEO blueprint**: `83/83` tests PASS, `1,518` fuzz runs (`6.00 ms` max 50 KB ReDoS), `15/15` STRIDE mitigated (`0` OPEN), `p99 15.99 ms` (10k), `k6 4.53 ms`. | [SEO Teardown](https://ardhyanovri.my.id/blog/teardown-maganghub-kemnaker-nextjs-seo) |
| [**`token-burn-verifier`**](https://github.com/vanovri/token-burn-verifier) | `24/24` Tests | **5-chain zero-float `BigInt` burn verifier & anti-theater auditor**: Ethereum EIP-1559, Avalanche C-Chain, XRP Ledger (XRPL), BNB Auto-Burn/BEP-95, and Helium BME (Solana), plus `4` compiled Solidity `0.8.28` contracts & live RPC proofs. | [Burn Verifier](https://ardhyanovri.my.id/projects/token-burn-verifier) |
| [**`maganghub-logbook-ops`**](https://github.com/vanovri/maganghub-logbook-ops) | MIT · `c719f34` | **Zero-dependency Indonesian daily logbook compiler & compliance Delivery Gate** (`21/21` pytest PASS, synthetic fixtures only, cross-platform `install.ps1` / `install.sh` skill package). | [Logbook Ops](https://ardhyanovri.my.id/projects/maganghub-logbook-ops) |
| [**`ferrum-kv`**](https://github.com/vanovri/ferrum-kv) | `v1.0.0` · CI Green | **Zero-dependency safe Rust (`#![forbid(unsafe_code)]`) RESP3 KV server**: 3-node TCP Raft, HNSW SQ8 (`173,007 VSEARCH/s`), BM25, Gorilla XOR, and LSM-Tree (`564,993 MIXED ops/s`). | [FerrumKV](https://ardhyanovri.my.id/projects/ferrum-kv) |

---

## Core Engineering Stack & Experience Scope

- **Systems, WebAssembly & Protocols:** Pure Rust (`#![deny(unsafe_code)]`, Raft, LSM, OLAP, Linux `userfaultfd`/cBPF, eBPF/XDP, `wasm-bindgen` COOP/COEP), Go, Solidity `0.8.28` + Ethers.js v6, TypeScript 5.7 strict, Next.js App Router, Node.js 24 LTS.
- **Constrained-VRAM AI/ML:** PyTorch CUDA (4 GB GTX 1650 Ti, selective FP16/FP32), 14-Band HDF5 Geospatial ResUNet, 1D Biosignal DSP Bi-LSTM, 3D Sparse Transformers, Differentiable 4-Qubit QNN, Pure NumPy INT4/GPTQ-lite, PEFT LoRA, ONNX INT8, MCP Security Guardrails.
- **Electrical & Embedded Engineering:** Electrical Staff Intern at **PT Denki Engineering** (MagangHub Kemnaker Batch 3, Nov 2026 - present); prior internship exposure to airport UPS/converter systems & protection relays at **PT Angkasa Pura Indonesia (Soekarno-Hatta Int'l Airport, Jul - Aug 2025)**; undergraduate **STM32F411CEU6** EMG acquisition & Butterworth Biquad IIR DSP thesis ([scope breakdown](https://ardhyanovri.my.id/projects/emg-thesis)); **ISAST 2026 Honorable Mention, Finalist Rank 8** with [Nusantara SolarWing](https://github.com/vanovri/nusantara-solarwing) ([certificate](https://ardhyanovri.my.id/credentials#nusasentinel-isast-2026)).

> Browse all **20 curated gallery cards** (`9` flagships + `11` collections organizing `66` indexed projects, `82` GitHub repositories = `75` public + `7` private) at **[ardhyanovri.my.id/projects](https://ardhyanovri.my.id/projects)**. All public metrics reflect measured test suites and JSON telemetry ledgers verified on **2 December 2026**.
