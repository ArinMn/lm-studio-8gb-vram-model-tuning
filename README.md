# 🖥️ Big Models on 8GB VRAM

**No more black screens. No more failed loads. Big Models on 8GB VRAM shows you the KV-cache and offload settings that let a 27B model run on an 8GB GPU — and the one toggle that crashes the machine when it is wrong.**

[![LM Studio](https://img.shields.io/badge/LM_Studio-orange?style=flat-square)]()
[![Bionic](https://img.shields.io/badge/Bionic-blue?style=flat-square)]()
[![RTX 3070 8GB](https://img.shields.io/badge/RTX_3070-8GB-green?style=flat-square)]()
[![Guide v1.0](https://img.shields.io/badge/Guide-v1.0-brightgreen?style=flat-square)]()
[![License](https://img.shields.io/badge/License-Apache_2.0-blue?style=flat-square)](LICENSE)

---

## Works with

This is **not LM Studio-only**. The settings in this guide are llama.cpp load settings — GPU offload, context length, KV cache type, CPU threads — so they apply anywhere those settings exist. The exact toggle names and the model folder layout below are LM Studio's, and Bionic shares LM Studio's model folder.

| Host | Status |
|---|---|
| **LM Studio** | ✅ Tested — Qwen3.8-27B and TwIL-8B configs verified live |
| **Bionic** | ✅ Tested — same `.lmstudio\models` folder, same configs verified live |
| **Other llama.cpp front ends** | Should work — same offload, context, and KV cache settings |

LM Studio and Bionic are the hosts tested live. The others use the same llama.cpp settings, so the same numbers apply there too.

## What it does

The problem: an 8GB GPU cannot hold a big model **and** its KV cache at a large context. The fix is not a smaller model — it is putting the two things in different places. With **"Offload KV Cache to GPU" OFF**, the KV cache lives in system RAM and VRAM holds model weights only. That is why a 131,072-token context works with the toggle OFF and crashes with it ON.

> **One thing to know:** GPU offload is a manual pre-load split, not automatic overflow. You choose how many layers go on the GPU before loading. If the layers do not fit, loading fails with `unable to allocate CUDA0 buffer` instead of spilling gracefully to RAM.

| | Verified config | What you get |
|---|---|---|
| 🟢 | **TwIL-8B** — offload 40/40, context 131,072, Q8_0 KV, Offload KV OFF | **20.45 tok/s** at full native context |
| 🟡 | **Qwen3.8-27B** — offload 30, context 8192, F16 KV, Offload KV OFF | **7 tok/s** on a dense 27B model |

**Weights on the GPU, KV cache in RAM, verify the toggle every run.**

---

## How it works

![Big Models on 8GB VRAM – 5 Steps](https://raw.githubusercontent.com/ArinMn/lm-studio-8gb-vram-model-tuning/main/docs/images/how-it-works.svg)

1. **You** — pick a model.
2. **Settings** — offload + KV.
3. **LM Studio** — loads the model.
4. **VRAM** — weights only.
5. **System RAM** — holds the KV cache.

The KV cache is the working memory of a conversation: it grows with context length. VRAM is only 8,192 MB, but system RAM is 32,705 MB — so the cache goes where there is room. Full detail: [docs/architecture.md](docs/architecture.md).

---

## The tuning order

![Big Models on 8GB VRAM – 7 Steps](https://raw.githubusercontent.com/ArinMn/lm-studio-8gb-vram-model-tuning/main/docs/images/tuning-order.svg)

1. **GPU Offload** — first.
2. **Context Length** — second.
3. **KV Quality** — third.
4. **CPU Threads** — fourth.
5. **MTP** — then tune.
6. **Measure Tok/s** — verify.
7. **One Change** — at a time.

Tune in that order because each step changes what the next step can afford: offload decides how much VRAM is left, context decides how big the KV cache gets, and KV quality decides how much RAM that cache needs. Full detail: [docs/architecture.md](docs/architecture.md).

---

## Results at a glance

Live results on the reference PC — RTX 3070 8 GB, 32 GB RAM — 2026-12-04. Both models loaded in LM Studio with Offload KV Cache to GPU **OFF**.

| Model | Offload | Context | KV cache | Tok/s |
|---|---|---|---|---|
| **TwIL-8B** | 40 of 40 (whole model on GPU) | 131,072 | Q8_0 | **20.45** |
| **Qwen3.8-27B** | 30 | 120,700 | F16 | **7** |

TwIL-8B speed history across runs: 17.74 → 18.15 → 16.06 → 16.02 → **20.45 tok/s**. Run-to-run variation from temperature 1.0, system load, and GPU boost is normal. The Qwen3.8-27B speed runs were measured at context 120,700, not 8192. More results: [docs/measured-results.md](docs/measured-results.md).

---

## Quick start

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

**2. Set the load settings for your model** — the verified configs are in [How to load](#how-to-load) below. The one setting that matters most: **"Offload KV Cache to GPU" OFF**.

**3. Verify the toggle every run.** It can flip back ON when the model reloads. If the machine black-screens on load, that toggle is the first thing to check.

**4. Serve it locally if you need an API.** LM Studio's local server controls are under **"Local Server"** in the left sidebar. Bionic shares the same `.lmstudio\models` folder, so a model placed once is visible in both.

Using another llama.cpp front end? The same offload, context, and KV cache numbers apply — only the toggle names differ. See the [Works with](#works-with) table above.

Full setup, folder rules, and restart rules: [docs/install.md](docs/install.md).

---

## How to load

### TwIL-8B (webAI, 8.79B dense Granite, 40 layers, native context 131,072)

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

The file reads as Q5_K_S despite the Q4_K_M filename. The first load failed with `failed to allocate buffer for kv cache` at native context 131,072 with F16 KV — Q8_0 KV is what makes the full context load.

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

> **Do not use lmstudio-community models.** They crash on LM Studio 0.4.30 Build 1 — that was the root cause of the model-load crashes, not RAM, CPU, GPU overclock, or the drive. Use bartowski, Unsloth, ISTA-DASLab, HauhauCS, whitight, or other publishers, downloaded directly from Hugging Face.

---

## Example output

The verified TwIL-8B load, as it runs in LM Studio — 2026-12-04:

```text
Model:    TwIL-8B-Q4_K_M-balanced.gguf (4.98 GiB, reads as Q5_K_S)
Layers:   40, all on GPU
Context:  131,072 tokens
KV cache: Q8_0 / Q8_0, in system RAM (Offload KV to GPU OFF)
Threads:  8 · Flash Attention ON · MTP 3
Speed:    20.45 tok/s
```

If **Offload KV Cache to GPU is ON at a large context, expect a crash, not a slowdown.** Full configs: [docs/example-output.md](docs/example-output.md).

---

## Docs

| Page | What's in it |
|---|---|
| [📥 Install](docs/install.md) | Full setup, model folder rules, Local Server, Bionic shared folder, restart rules |
| [🏗️ Architecture](docs/architecture.md) | How it works, KV cache mechanics, the tuning order, the rules that keep loads from crashing |
| [📋 Example output](docs/example-output.md) | The full verified TwIL-8B and Qwen3.8-27B load configs |
| [📊 Measured results](docs/measured-results.md) | Live speeds on the reference PC |
| [🛠️ Troubleshooting](docs/troubleshooting.md) | Every common failure and its exact fix |
| [🕘 Fix history](docs/fix-history.md) | What broke, what changed, why the settings look the way they do |
| [🚀 Posting](docs/posting.md) | Repo layout and pre-push checklist |

---

*Guide v1.0. Built 2026-12-05 for a single RTX 3070 workstation (i9-9900K, 32 GB RAM) running LM Studio and Bionic, after one too many black screens. Weights on the GPU, KV cache in RAM.*
