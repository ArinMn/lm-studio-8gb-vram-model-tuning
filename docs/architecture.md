# Architecture

[← Back to README](../README.md)

How loading a big model on 8GB VRAM works, what the KV cache is, the tuning order, and the rules that keep loads from crashing.

---

## How it works

![Big Models on 8GB VRAM – 5 Steps](https://raw.githubusercontent.com/ArinMn/lm-studio-8gb-vram-model-tuning/main/docs/images/how-it-works.svg)

There is no code in this repo — it is a guide, not a tool. What it describes is the load path inside LM Studio (llama.cpp): the model file is read from disk, the chosen number of layers is placed on the GPU, the rest stays on the CPU, and the KV cache is allocated where the toggle says to put it.

---

## The KV cache

The KV cache is the working memory of a conversation. It grows with context length: every token in the context window adds entries to the cache. At a 131,072-token context, that cache is far too big to share 8,192 MB of VRAM with the model weights.

With **"Offload KV Cache to GPU" OFF**, the KV cache lives in system RAM (32,705 MB on the reference machine) and VRAM holds model weights only. That is why a huge context works with the toggle OFF and crashes with it ON.

With the toggle ON at a large context and F16 KV, the machine crashes or black-screens — the cache and the weights together do not fit in 8,192 MB, and there is no graceful fallback.

The toggle can flip back ON when the model reloads. Verify it is OFF every run.

---

## GPU offload is a manual split

GPU offload is a manual pre-load split, not automatic overflow. You choose how many layers go on the GPU before loading. If the layers do not fit, loading fails with `unable to allocate CUDA0 buffer` rather than spilling gracefully to RAM.

That is why the tuning order matters: the offload count is a budget you set, not a target the loader finds for you. If a load fails, lower the offload count and try again.

Quantization speed order (slowest to fastest): F32, F16, Q8_0, Q5_1, Q5_0, Q4_K_M, Q4_0, Q4_1, IQ4_NL, Q3_K_M, IQ3_XXS, Q2_K, IQ2_XXS. The major jump is whether the model fits fully on GPU — a model that fits entirely in VRAM runs much faster than one split across GPU and CPU.

---

## The tuning order

![Big Models on 8GB VRAM – 7 Steps](https://raw.githubusercontent.com/ArinMn/lm-studio-8gb-vram-model-tuning/main/docs/images/tuning-order.svg)

| Step | Setting | When |
|---|---|---|
| 1 | GPU Offload | First |
| 2 | Context Length | Second |
| 3 | KV Quality | Third |
| 4 | CPU Threads | Fourth |
| 5 | MTP | Then tune |
| 6 | Measure Tok/s | Verify |
| 7 | One Change | At a time |

Tune in that order because each step changes what the next step can afford: offload decides how much VRAM is left, context decides how big the KV cache gets, and KV quality decides how much RAM that cache needs. Change one setting at a time and measure after each change — more offload is not always faster (Qwen3.8-27B went 5.04 → 7 → 4.4 tok/s as offload went 20 → 30 → 32).

---

## The rules that keep loads from crashing

| Rule | Why |
|---|---|
| **Offload KV Cache to GPU stays OFF.** Verify it every run — it can flip back ON when the model reloads. | With it ON at a large context and F16 KV, the cache and the weights together do not fit in 8,192 MB and the machine crashes. |
| **Offload is a budget, not a target.** If loading fails with `unable to allocate CUDA0 buffer`, lower the offload count. | The loader does not spill extra layers to RAM — it fails. |
| **KV quality follows context.** At native context 131,072, F16 KV failed to allocate and Q8_0 KV loaded. | Larger context means a smaller KV type. |
| **Unload other models first.** | A second loaded model eats the VRAM the first one needs. |
| **Never use lmstudio-community models.** They crash on LM Studio 0.4.30 Build 1 regardless of settings — the files were verified intact by SHA-256. Use bartowski, Unsloth, ISTA-DASLab, HauhauCS, whitight, or other publishers. | The model itself is the cause, not the settings. |
| **Qwen3.8-27B 2-bit Q2_K is not recommended** (PPL 7.44, 83.5% same top-p, vs Q4_K_M 6.76/95%). If smaller than Q4_K_M is needed, use Q3_K_M (about 13.4 GB). | Quality drops too far for the size saved. |

---

## Reference machine state (context, not a recommendation)

The reference PC runs an Afterburner overclock of +155 core / +1000 memory, Power Limit 111%. Core +155 is confirmed applied via the GPU-Z Boost Curve. Memory +1000 is still unverified. Do not try +200 core. This is the machine the numbers were measured on — not a setting to copy.

---

[← Back to README](../README.md)
