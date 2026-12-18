# SelfHostedSI — Independent Apple Silicon AI Lab

**Measure it. Verify it. Run it yourself.**

Bare-metal open-weight LLM benchmarks, zero-dependency CLI tools, and formal quantization/inference verification on **2× 512 GB Mac Studio M5 Ultra** (Thunderbolt 5 RDMA) + **RTX 4080** — operated by Steven Kramp ([stevenkramp.de/lab/](https://www.stevenkramp.de/lab/) · `@SelfHostedSI`).

---

## Core Tools & Raw Data

| Repository | Problem Solved | Quick Start |
|---|---|---|
| [**m5-fit**](https://github.com/SelfHostedSI/m5-fit) | Check unified memory, KV-cache & decode ceiling (64 GB–1,024 GB) before downloading a model | `python3 m5_fit.py --params-b 422.2 --active-b 24 --quant mxfp4 --ctx 32768` |
| [**llm-bench-ci**](https://github.com/SelfHostedSI/llm-bench-ci) | Fail CI when a local OpenAI-compatible server regresses in tok/s, latency, or JSON schema | `python3 llm_bench_ci.py --model mistral-5-flash-422b --min-tok-s 25` |
| [**m5-ultra-benchmarks**](https://github.com/SelfHostedSI/m5-ultra-benchmarks) | Immutable raw JSON M5 Ultra benchmark logs + stdlib claim verifier + community runs | `python3 scripts/verify_post_numbers.py --check-runs` |
| [**quant-physics-lab**](https://github.com/SelfHostedSI/quant-physics-lab) | 50-seed bootstrap 4-bit microscaling laws (`MXFP4`, `NVFP4`, Walsh-Hadamard) + folded studies | `python3 quant_crossover_repro.py 50` |

## Verification & Cluster Engineering

- [**ModelReceipt**](https://github.com/SelfHostedSI/ModelReceipt) — Zero-dependency C99 + ARM64 NEON integrity, Merkle-bundle, and integer-only BF16/FP16 float-audit checker for `safetensors` checkpoints (`8.67–8.83 GiB/s` measured).
- [**ZeroULP**](https://github.com/SelfHostedSI/ZeroULP) — Batch-invariant Metal 4 / MLX kernels and 176 Lean 4.36.0 formal proofs (`0` `sorry`, `0` custom axioms) for deterministic local inference.
- [**dual-mac-router**](https://github.com/SelfHostedSI/dual-mac-router) — Workload-aware OpenAI-compatible split router for Dual Mac Studio clusters (`3.0×` wall-time speedup on heterogeneous queues).

---

## Hardware & Verification Policy

- **Lab hardware:** Two separate 512 GB Mac Studio M5 Ultra nodes over Thunderbolt 5 RDMA (never marketed as a single 1 TB pool) plus an RTX 4080 (16 GB) for cross-backend checks.
- **No synthetic rows:** Every published benchmark traces to raw JSON; unmeasured metrics stay `null` / `"not measured"`.
- **Interactive web tools & write-ups:** [stevenkramp.de/lab/](https://www.stevenkramp.de/lab/)
- **Book & free companion kit:** [*Plausible Is Not True*](https://www.stevenkramp.de/en/book/) (10 verifiable brief templates, workbook, and local Python lab — zero sign-up).
