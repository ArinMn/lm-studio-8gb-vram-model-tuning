# Install in LM Studio

[← Back to README](../README.md)

Full setup for loading big models on 8GB VRAM: the model folder rules, the load settings, the Local Server, Bionic, and restart rules.

**Not LM Studio-only.** This guide covers LM Studio (the host tested live). Bionic shares LM Studio's model folder, so a model placed once is visible in both. Other llama.cpp front ends use the same offload, context, and KV cache settings — only the toggle names differ. See the [Works with](../README.md#works-with) table in the README.

---

## Reference machine

| | |
|---|---|
| CPU | Intel i9-9900K |
| Motherboard | MSI MPG Z390 GAMING PLUS |
| GPU | Gigabyte AORUS RTX 3070 MASTER 8G |
| VRAM | 8,192 MB (via `nvidia-smi`) |
| System RAM | 32,705 MB (via GlobalMemoryStatusEx — some RAM is reserved, which is normal) |

Every number in this guide was measured on this machine. On different hardware the same settings apply, but the exact offload that fits will differ.

---

## 1. Put the model in the right folder

LM Studio requires `models\<publisher>\<model-name>\<file>.gguf` — the model-name subfolder is required. New models are detected live, without a restart.

```text
C:\Users\<you>\.lmstudio\models\
└── webAI-Official\
    └── TwIL-8B\
        └── TwIL-8B-Q4_K_M-balanced.gguf
```

The `mmproj` file, if the model has one, must sit in the same folder as the model GGUF.

Bionic shares the same `.lmstudio\models` folder, so a model placed once is visible in both hosts — no copying, no second download.

Always use **forward slashes** in paths given to a local model, for example `C:/Users/<you>/.lmstudio/models/webAI-Official/TwIL-8B/TwIL-8B-Q4_K_M-balanced.gguf`.

---

## 2. Pick a model by name and size

Call models by name and size, never "Recipe A/B/C". The verified models in this guide:

- **TwIL-8B** — webAI, 8.79B dense Granite, 40 layers, native context 131,072. File: `TwIL-8B-Q4_K_M-balanced.gguf`, 4.98 GiB, reads as Q5_K_S despite the Q4_K_M filename.
- **Qwen3.8-27B** — dense 27B, Arin's best overall dense model. Dense 26B+ in Q4 needs partial offload on 8GB VRAM.

Preference: dense models with all parameters active, 26B or higher — **not** MoE models like Gemma 4 26B A4B (26B total, only about 4B active per token).

**Do not use lmstudio-community models.** They crash on LM Studio 0.4.30 Build 1 — that was the root cause of the model-load crashes, not RAM, CPU, GPU overclock, or the drive. The files were verified intact by SHA-256 and still crashed. Use bartowski, Unsloth, ISTA-DASLab, HauhauCS, whitight, or other publishers, downloaded directly from Hugging Face.

---

## 3. Set the load settings

The verified configs are in [Example output](example-output.md). The short version:

| Model | Load settings |
|---|---|
| **TwIL-8B** | GPU offload 40/40, context 131,072, K cache Q8_0, V cache Q8_0, Offload KV Cache to GPU **OFF**, CPU threads 8, Flash Attention ON, MTP 3, Keep model loaded ON, mmap ON — 20.45 tok/s. |
| **Qwen3.8-27B** | GPU offload 30, context 8192, KV F16, Offload KV Cache to GPU **OFF**, CPU threads 8, MTP 3, Reasoning Low + `/no_think`, temperature 1.0, Flash Attention ON, system prompt removed/trimmed, unload other models, mmproj off, Keep model loaded ON, mmap ON, CUDA 12 runtime. |

The one setting that matters most: **"Offload KV Cache to GPU" OFF**. With it ON at a large context and F16 KV, the machine crashes or black-screens.

**Verify the toggle every run.** It can flip back ON when the model reloads.

---

## 4. Serve it locally (optional)

LM Studio's local server controls are under **"Local Server"** in the left sidebar — do not call it a "Developer tab". Start the server there to expose the loaded model on the local API.

---

## 5. Restart rules

| Situation | What to do |
|---|---|
| New model placed in the models folder | Nothing — new models are detected live, no restart needed. |
| Load settings changed | Unload the model and load it again for the new settings to take effect. |
| Load crashed the machine | Check the Offload KV toggle first, then the offload count — a load that does not fit fails with `unable to allocate CUDA0 buffer` rather than spilling gracefully. |

---

[← Back to README](../README.md)
