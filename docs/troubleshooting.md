# 🛠️ Troubleshooting

[← Back to README](../README.md)

Every common failure and its exact fix.

---

## Setup summary

- **Offload KV Cache to GPU: OFF** — verify it every run; it can flip back ON on reload.
- **TwIL-8B:** offload 40/40, context 131,072, Q8_0 KV, threads 8, Flash Attention ON, MTP 3, Keep model loaded ON, mmap ON.
- **Qwen3.8-27B:** offload 30, context 8192, F16 KV, threads 8, MTP 3, Reasoning Low + `/no_think`, temperature 1.0, Flash Attention ON, system prompt removed/trimmed, unload other models, mmproj off, Keep model loaded ON, mmap ON, CUDA 12 runtime.
- **Model folder:** `models\<publisher>\<model-name>\<file>.gguf` — the model-name subfolder is required.
- **Never use lmstudio-community models.** Use bartowski, Unsloth, ISTA-DASLab, HauhauCS, whitight, or other publishers, downloaded directly from Hugging Face.

---

## Machine crashes or black-screens on load

**Cause:** "Offload KV Cache to GPU" is ON at a large context with F16 KV. The KV cache and the weights together do not fit in 8,192 MB of VRAM.

**Fix:** Turn **Offload KV Cache to GPU OFF** and load again. Then verify it is still OFF — the toggle can flip back ON when the model reloads.

If the crash happened with a lmstudio-community model, the model itself is the cause: those models crash on LM Studio 0.4.30 Build 1 regardless of settings. Delete the model and download the same model from bartowski, Unsloth, ISTA-DASLab, HauhauCS, whitight, or another publisher directly from Hugging Face.

## `unable to allocate CUDA0 buffer`

**Cause:** The GPU offload count is too high — the chosen layers do not fit in VRAM.

**Fix:** Lower the GPU offload count and load again. GPU offload is a manual pre-load split, not automatic overflow: the loader does not spill the extra layers to RAM, it fails. Unload any other loaded model first — it eats the VRAM this load needs.

## `failed to allocate buffer for kv cache`

**Cause:** The KV cache does not fit where the toggle puts it. This happened on the first TwIL-8B load at native context 131,072 with F16 KV.

**Fix:** Turn **Offload KV Cache to GPU OFF** so the cache lives in system RAM, and drop the KV type to Q8_0. Larger context means a smaller KV type.

## The Offload KV toggle is ON again after a reload

**Cause:** The toggle can flip back ON when the model reloads.

**Fix:** Check it before every load. There is no setting that locks it — verification is part of the load routine.

## Model does not appear in LM Studio

**Cause:** The folder layout is wrong. LM Studio requires `models\<publisher>\<model-name>\<file>.gguf` — the model-name subfolder is required.

**Fix:** Move the file into `models\<publisher>\<model-name>\`. New models are detected live, without a restart. If the model has an `mmproj` file, put it in the same folder as the GGUF.

## Load is slow after raising the offload

**Cause:** More offload is not always faster. Qwen3.8-27B went 5.04 → 7 → 4.4 tok/s as offload went 20 → 30 → 32 (with MTP 4 at offload 32).

**Fix:** Step the offload back down and measure after each change. Change one setting at a time — see [Architecture](architecture.md) for the tuning order.

## Model loads but answers badly

**Cause (Qwen3.8-27B):** The system prompt is too long, or reasoning is running at full length.

**Fix:** Remove or trim the system prompt, and use Reasoning Low + `/no_think`. Keep temperature at 1.0.

---

[← Back to README](../README.md)
