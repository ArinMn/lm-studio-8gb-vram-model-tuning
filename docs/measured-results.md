# Measured results

[← Back to README](../README.md)

Live speeds from the reference PC — RTX 3070 8 GB, 32 GB RAM, LM Studio 0.4.30 (Build 1) Stable. These are LM Studio's own stats lines, not estimates.

---

## TwIL-8B — speed history (2026-12-04)

Config for every run: GPU offload 40/40, context 131,072, K cache Q8_0, V cache Q8_0, Offload KV to GPU OFF, CPU threads 8, Flash Attention ON, MTP 3, Keep model loaded ON, mmap ON.

| Run | Tok/s |
|---|---|
| 2026-12-04 | 17.74 |
| 2026-12-04 | 18.15 |
| 2026-12-04 | 16.06 |
| 2026-12-04 | 16.02 |
| 2026-12-04 | **20.45** |

Run-to-run variation from temperature 1.0, system load, and GPU boost is normal. The speed settled around 16 tok/s for two runs (16.06 → 16.02), then measured 20.45 tok/s on the confirmed max-stable config.

The first load attempt failed with `failed to allocate buffer for kv cache` at native context 131,072 with F16 KV. The confirmed max-stable config uses Q8_0 KV.

## Qwen3.8-27B — offload sweep (context 120,700)

| Offload | Threads | KV | MTP | Tok/s |
|---|---|---|---|---|
| 20 | — | F16 | on | **5.04** |
| 30 | 8 | F16 | 3 | **7** |
| 32 | — | — | 4 | **4.4** |

The 5.04, 7, and 4.4 runs were at context 120,700, not 8192. The combined setup in [Example output](example-output.md) uses context 8192 with offload 30, threads 8, KV F16, MTP 3.

The lesson: more offload is not always faster. Offload 32 with MTP 4 regressed to 4.4 tok/s after 7 tok/s at offload 30 with MTP 3.

## Quantization speed order

Slowest to fastest: F32, F16, Q8_0, Q5_1, Q5_0, Q4_K_M, Q4_0, Q4_1, IQ4_NL, Q3_K_M, IQ3_XXS, Q2_K, IQ2_XXS.

The major jump is whether the model fits fully on GPU. A model that fits entirely in VRAM runs much faster than one split across GPU and CPU.

## What not to use

| Do not use | Why |
|---|---|
| **Qwen3.8-27B 2-bit Q2_K** | Not recommended (PPL 7.44, 83.5% same top-p, vs Q4_K_M 6.76/95%). If smaller than Q4_K_M is needed, use Q3_K_M (about 13.4 GB). |
| **lmstudio-community models** | Not recommended at all. They crash on LM Studio 0.4.30 Build 1 — files verified intact by SHA-256. See [Fix history](fix-history.md). |

---

[← Back to README](../README.md)
