# Example output

[← Back to README](../README.md)

The full verified load configs for both models, as they run in LM Studio on the reference PC.

---

## Both configs at a glance

| Model | File | Offload | Context | KV cache | Tok/s |
|---|---|---|---|---|---|
| **TwIL-8B** | `TwIL-8B-Q4_K_M-balanced.gguf` (4.98 GiB) | 40 of 40 | 131,072 | Q8_0 / Q8_0 | **20.45** |
| **Qwen3.8-27B** | — | 30 | 8192 | F16 | **7** |

The TwIL-8B file reads as Q5_K_S despite the Q4_K_M filename. The Qwen3.8-27B speed runs were measured at context 120,700, not 8192 — see the sweep below.

---

## TwIL-8B — the full config

File: `C:/Users/Arin-Mn/.lmstudio/models/webAI-Official/TwIL-8B/TwIL-8B-Q4_K_M-balanced.gguf`

```text
Model:    TwIL-8B (webAI-Official), 8.79B dense Granite
File:     TwIL-8B-Q4_K_M-balanced.gguf — 4.98 GiB
Quantization (as read): Q5_K_S (the filename says Q4_K_M)
Layers:   40
Native context: 131,072

GPU offload:              40 of 40 (whole model on GPU)
Context length:           131,072
K cache:                  Q8_0
V cache:                  Q8_0
Offload KV Cache to GPU:  OFF
CPU threads:              8
Flash Attention:          ON
MTP:                      3
Keep model loaded:        ON
mmap:                     ON

Speed: 20.45 tok/s
```

The first load failed with `failed to allocate buffer for kv cache` at native context 131,072 with F16 KV. Q8_0 KV is what makes the full context load.

## Qwen3.8-27B — the full config

```text
Model:    Qwen3.8-27B, dense 27B — Arin's best overall dense model

GPU offload:              30
Context length:           8192
K cache / V cache:        F16
Offload KV Cache to GPU:  OFF
CPU threads:              8
MTP:                      3
Reasoning:                Low + /no_think
Temperature:              1.0
Flash Attention:          ON
System prompt:            removed / trimmed
Other models:             unloaded
mmproj:                   off
Keep model loaded:        ON
mmap:                     ON
Runtime:                  CUDA 12
```

The speed runs below were measured at context 120,700, not 8192:

| Offload | Threads | KV | MTP | Tok/s |
|---|---|---|---|---|
| 20 | — | F16 | on | **5.04** |
| 30 | 8 | F16 | 3 | **7** |
| 32 | — | — | 4 | **4.4** |

More offload is not always faster: offload 32 with MTP 4 regressed to 4.4 tok/s after 7 tok/s at offload 30 with MTP 3.

---

## What each setting does

| Setting | What it does |
|---|---|
| GPU offload | How many layers run on the GPU. More is faster until the layers stop fitting — then the load fails. |
| Context length | How many tokens the model can see at once. Longer context means a bigger KV cache. |
| K / V cache type | The precision of the KV cache. Smaller types (Q8_0) use less memory than F16, which is what makes a 131,072 context fit. |
| Offload KV Cache to GPU | Where the KV cache lives. OFF puts it in system RAM — the setting this whole guide turns on. |
| CPU threads | How many CPU threads work on the layers that stay on the CPU. 8 on the reference machine. |
| MTP | Multi-token prediction — predicts several tokens per step. Higher is not always faster. |
| Flash Attention | Faster attention computation. ON in both verified configs. |
| Keep model loaded | Keeps the model in memory between chats instead of unloading it. ON in both verified configs. |
| mmap | Memory-maps the model file instead of reading it fully into RAM. ON in both verified configs. |

---

[← Back to README](../README.md)
