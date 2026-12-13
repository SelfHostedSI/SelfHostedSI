# SelfHostedSI — Open-Weights Verification Lab

Solo founder open-weights verification and local inference lab operated by **Steven Kramp** ([stevenkramp.de/lab/](https://stevenkramp.de/lab/) · [@SelfHostedSI](https://x.com/SelfHostedSI)).

**Receipts, not vibes.** Every public claim ships with raw measurement artifacts, deterministic self-tests, or explicit failure boundaries.

---

## Lab Hardware

- **2× Apple Mac Studio M5 Ultra** (512 GB unified memory per node, connected via Thunderbolt 5 RDMA — two separate 512 GB nodes, not a single 1 TB pool)
- **NVIDIA RTX 4080** (16 GB VRAM) for CUDA quantization and cross-backend verification

---

## Public Repositories

### Inference Verification, Formal Proofs & Model Integrity (Apache-2.0)

| Repository | Purpose | Verification Surface |
|---|---|---|
| [**ZeroULP**](https://github.com/SelfHostedSI/ZeroULP) | Verification, batch-invariant Metal 4 / MLX kernels, and Lean 4 formal-proof toolkit for local LLM inference on Apple Silicon | 176 Lean 4.36.0 theorems (`0` `sorry`, `0` custom axioms), AIR-Cert LLVM-IR check across 26 kernels, C99 CPU == GPU replay (`--cpu-only`), KV-cache page hashing |
| [**ModelReceipt**](https://github.com/SelfHostedSI/ModelReceipt) | Zero-dependency streaming C99 + ARM64 NEON integrity, Merkle-bundle, and integer-only BF16/FP16 float-audit checker for `safetensors` checkpoints | 139,456-byte stripped binary (`libSystem` only), 8.67–8.83 GiB/s measured on a 17.18 GiB 4-bit checkpoint, Merkle proofs for weights + tokenizer/chat-template companion files |
| [**bf16-metadata-wall-repro**](https://github.com/SelfHostedSI/bf16-metadata-wall-repro) | Standalone CPU-only (`numpy`, `< 0.05 s`) reproducer for BF16 vs. FP16 scale/bias precision ceilings, frozen-code post-cast behavior, and `.safetensors` header inspection | Deterministic NumPy reproducer (`repro_bf16_metadata_wall.py`), captured JSON output, unit test suite |
| [**r53-nvfp4-soscale-repro**](https://github.com/SelfHostedSI/r53-nvfp4-soscale-repro) | Standalone CPU-verifiable reproduction pack for R53 NVFP4 SoScale attribution on Qwen3.5-9B (`−57.35 %` worst-domain KL vs. absmax) | `make reproduce` (`28/28` checks), 20,000-draw paired bootstrap replay, McNemar-Holm checks, `19/19` unit tests, documented errata & scope boundaries |

### Hardware Measurements & Automation Examples (MIT)

| Repository | Purpose |
|---|---|
| [**m5-ultra-benchmarks**](https://github.com/SelfHostedSI/m5-ultra-benchmarks) | Raw JSON measurement runs and documented caveats on 2× Mac Studio M5 Ultra (TB5 RDMA), plus `verify_post_numbers.py` to audit published figures against raw logs |
| [**app-review-monitoring-examples**](https://github.com/SelfHostedSI/app-review-monitoring-examples) | Minimal Python and Node.js client examples for automated Google Play and App Store review tracking with cost caps and CSV formula-injection neutralization |
| [**news-and-website-monitoring-examples**](https://github.com/SelfHostedSI/news-and-website-monitoring-examples) | Minimal Python and Node.js client examples for media monitoring and SEO page audits |

---

## Upcoming Releases (Staging & Verification)

- **Quantization Damage Index (QDI):** Deterministic 10,000-pair synthetic evaluation suite across five error classes (price tiers, decimal shifts, packaging units, quantities, delivery dates) with log-likelihood binary scoring (`OK` vs. `ERROR`), exact McNemar-Holm tests, and paired bootstrap confidence intervals.

---

## Verification & Release Policy

- **No unverified claims:** Published benchmark numbers trace to committed JSON files or are explicitly labeled when derived from external runs.
- **Zero-PII & license hygiene:** Public repositories ship without private data, model weights, or copyrighted corpus texts.
- **Write-ups & lab notes:** [stevenkramp.de/lab/](https://stevenkramp.de/lab/)
