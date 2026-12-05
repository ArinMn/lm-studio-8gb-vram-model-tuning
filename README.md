# 🖥️ Big Models on 8GB VRAM

**No more black screens. No more failed loads. Big Models on 8GB VRAM shows you the KV-cache and offload settings that let a 27B model run on an 8GB GPU — and the one toggle that crashes the machine when it is wrong.**

[![LM Studio](https://img.shields.io/badge/LM_Studio-orange?style=flat-square)]()
[![Bionic](https://img.shields.io/badge/Bionic-blue?style=flat-square)]()
[![RTX 3070 8GB](https://img.shields.io/badge/RTX_3070-8GB-green?style=flat-square)]()
[![Guide v1.0](https://img.shields.io/badge/Guide-v1.0-brightgreen?style=flat-square)]()
[![License](https://img.shields.io/badge/License-Apache_2.0-blue?style=flat-square)](LICENSE)

The idea in one paragraph: an 8GB GPU cannot hold a big model **and** its KV cache at a large context. So put them in different places. With **"Offload KV Cache to GPU" OFF**, the KV cache lives in system RAM and VRAM holds model weights only — that is why a 131,072-token context works with the toggle OFF and crashes with it ON. GPU offload is a manual pre-load split, not automatic overflow: you choose how many layers go on the GPU before loading, and if the layers do not fit, loading fails with `unable to allocate CUDA0 buffer` instead of spilling gracefully to RAM.

## Quickstart

**1. Put the model in the right folder.** LM Studio requires `models\<publisher>\<model-name>\<file>.gguf` — the model-name subfolder is required. New models are detected live, without a restart.

```text
C:\Users\<you>\.lmstudio\models\
├── webAI-Official\
│   └── TwIL-8B\
│       └── TwIL-8B-Q4_K_M-balanced.gguf
└── <publisher>\
    └── <model-name>\
        └── <file>.gguf
```

**2. Load it with the verified settings.** TwIL-8B is the fastest path to a working big model on 8GB VRAM:

```text
GPU offload:           40 of 40 (whole model on GPU)
Context length:        131,072
K cache / V cache:     Q8_0 / Q8_0
Offload KV Cache to GPU: OFF
CPU threads:           8
Flash Attention:       ON
MTP:                   3
Keep model loaded:     ON
mmap:                  ON
Result:                20.45 tok/s
```

**3. Verify the toggle every run.** "Offload KV Cache to GPU" can flip back ON when the model reloads. If the machine black-screens on load, that toggle is the first thing to check.

Need an API? LM Studio's local server controls are under **"Local Server"** in the left sidebar. Bionic shares the same `.lmstudio\models` folder, so a model placed once is visible in both. Full setup, folder rules, and restart rules: [docs/install.md](docs/install.md).

## Results

Live results on the reference PC — RTX 3070 8 GB, 32 GB RAM — 2026-12-04. Both models loaded in LM Studio with Offload KV Cache to GPU **OFF**.

| Model | Offload | Context | KV cache | Tok/s |
|---|---|---|---|---|
| **TwIL-8B** | 40 of 40 (whole model on GPU) | 131,072 | Q8_0 | **20.45** |
| **Qwen3.8-27B** | 30 | 120,700 | F16 | **7** |

TwIL-8B speed history across runs: 17.74 → 18.15 → 16.06 → 16.02 → **20.45 tok/s**. Run-to-run variation from temperature 1.0, system load, and GPU boost is normal. The Qwen3.8-27B speed runs were measured at context 120,700, not 8192. More results: [docs/measured-results.md](docs/measured-results.md).

## Models

| Model | Size | Offload | Context | KV cache | Tok/s |
|---|---|---|---|---|---|
| **TwIL-8B** | 8.79B dense Granite, 40 layers | 40 of 40 | 131,072 | Q8_0 | **20.45** |
| **Qwen3.8-27B** | dense 27B, best overall | 30 | 8192 | F16 | **7** |

The TwIL-8B file (4.98 GiB) reads as Q5_K_S despite the Q4_K_M filename. The first load failed with `failed to allocate buffer for kv cache` at native context 131,072 with F16 KV — Q8_0 KV is what makes the full context load.

### Qwen3.8-27B (dense 27B, Arin's best overall dense model)

```text
GPU offload:           30
Context length:        8192
K cache / V cache:     F16
Offload KV Cache to GPU: OFF
CPU threads:           8
MTP:                   3
Reasoning:             Low + /no_think
Temperature:           1.0
Flash Attention:       ON
System prompt:         removed / trimmed
Other models:          unloaded
mmproj:                off
Keep model loaded:     ON
mmap:                  ON
Runtime:               CUDA 12
```

Speeds measured at context 120,700: **5.04 tok/s** at offload 20 / KV F16 / MTP on, **7 tok/s** at offload 30 / threads 8 / KV F16 / MTP 3, **4.4 tok/s** at offload 32 / MTP 4 — more offload is not always faster. Full configs and what each setting does: [docs/example-output.md](docs/example-output.md).

Quantization speed order (slowest to fastest): F32, F16, Q8_0, Q5_1, Q5_0, Q4_K_M, Q4_0, Q4_1, IQ4_NL, Q3_K_M, IQ3_XXS, Q2_K, IQ2_XXS.

> **Do not use lmstudio-community models.** They crash on LM Studio 0.4.30 Build 1 — that was the root cause of the model-load crashes, not RAM, CPU, GPU overclock, or the drive. Use bartowski, Unsloth, ISTA-DASLab, HauhauCS, whitight, or other publishers, downloaded directly from Hugging Face.

## How it works

![Big Models on 8GB VRAM – 5 Steps](https://raw.githubusercontent.com/ArinMn/lm-studio-8gb-vram-model-tuning/main/docs/images/how-it-works.svg)

The KV cache is the working memory of a conversation: it grows with context length. VRAM is only 8,192 MB, but system RAM is 32,705 MB — so the cache goes where there is room. Full detail: [docs/architecture.md](docs/architecture.md).

## Tuning order

![Big Models on 8GB VRAM – 7 Steps](https://raw.githubusercontent.com/ArinMn/lm-studio-8gb-vram-model-tuning/main/docs/images/tuning-order.svg)

Tune in that order because each step changes what the next step can afford: offload decides how much VRAM is left, context decides how big the KV cache gets, and KV quality decides how much RAM that cache needs. Change one setting at a time and measure after each change. Full detail: [docs/architecture.md](docs/architecture.md).

## If it crashes

| Symptom | First thing to check |
|---|---|
| Machine crashes or black-screens on load | "Offload KV Cache to GPU" is ON — turn it OFF and load again. |
| `unable to allocate CUDA0 buffer` | Offload count too high — lower it and load again. |
| `failed to allocate buffer for kv cache` | KV cache does not fit — turn Offload KV OFF and drop the KV type to Q8_0. |
| Model does not appear in LM Studio | Folder layout — `models\<publisher>\<model-name>\<file>.gguf`. |
| Load is slow after raising the offload | More offload is not always faster — step it back down and measure. |

Every failure and its exact fix: [docs/troubleshooting.md](docs/troubleshooting.md).

## Works with

This is **not LM Studio-only**. The settings in this guide are llama.cpp load settings — GPU offload, context length, KV cache type, CPU threads — so they apply anywhere those settings exist. The exact toggle names and the model folder layout below are LM Studio's, and Bionic shares LM Studio's model folder.

| Host | Status |
|---|---|
| **LM Studio** | ✅ Tested — Qwen3.8-27B and TwIL-8B configs verified live |
| **Bionic** | ✅ Tested — same `.lmstudio\models` folder, same configs verified live |
| **Other llama.cpp front ends** | Should work — same offload, context, and KV cache settings |

LM Studio and Bionic are the hosts tested live. The others use the same llama.cpp settings, so the same numbers apply there too.

Using another llama.cpp front end? The same offload, context, and KV cache numbers apply — only the toggle names differ.

## Docs

1. [Install](docs/install.md) — Full setup, model folder rules, Local Server, Bionic shared folder, restart rules
2. [Architecture](docs/architecture.md) — How it works, KV cache mechanics, the tuning order, the rules that keep loads from crashing
3. [Example output](docs/example-output.md) — The full verified TwIL-8B and Qwen3.8-27B load configs
4. [Measured results](docs/measured-results.md) — Live speeds on the reference PC
5. [Troubleshooting](docs/troubleshooting.md) — Every common failure and its exact fix
6. [Fix history](docs/fix-history.md) — What broke, what changed, why the settings look the way they do
7. [Posting](docs/posting.md) — Repo layout and pre-push checklist

---

*Guide v1.0. Built 2026-12-05 for a single RTX 3070 workstation (i9-9900K, 32 GB RAM) running LM Studio and Bionic, after one too many black screens. Weights on the GPU, KV cache in RAM.*
