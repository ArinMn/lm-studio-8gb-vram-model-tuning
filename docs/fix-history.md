# Fix history

[← Back to README](../README.md)

What broke, what changed, and why the settings look the way they do.

---

| Date | What happened |
|---|---|
| 2026-12-02 | **The model-load crash root cause found.** The model-load crash is **not** hardware. All lmstudio-community models crash on LM Studio 0.4.30 (Build 1) Stable — the same build that had the beta bug with lmstudio-community models. The files were verified intact via SHA-256. RAM, CPU, GPU overclock, and the drive were all cleared by evidence. Arin is done with lmstudio-community models: "they always break." The fix is to use other publishers — bartowski, Unsloth, ISTA-DASLab, HauhauCS, whitight — downloaded directly from Hugging Face. |
| 2026-12-03 | **Qwen3.8-27B offload sweep.** Speeds measured at context 120,700: 5.04 tok/s at offload 20 / KV F16 / MTP on, 7 tok/s at offload 30 / threads 8 / KV F16 / MTP 3, 4.4 tok/s at offload 32 / MTP 4. The regression at offload 32 showed that more offload is not always faster — the combined setup keeps offload 30. Qwen3.8-27B 2-bit Q2_K was ruled out (PPL 7.44, 83.5% same top-p, vs Q4_K_M 6.76/95%). If smaller than Q4_K_M is needed, Q3_K_M (about 13.4 GB) is the alternative. |
| 2026-12-04 | **TwIL-8B max-stable config confirmed.** TwIL-8B reached its confirmed max-stable config: GPU offload 40/40, context 131,072, K cache Q8_0, V cache Q8_0, Offload KV to GPU OFF, CPU threads 8, Flash Attention ON, MTP 3, Keep model loaded ON, mmap ON — **20.45 tok/s**. Speed history across the runs: 17.74 → 18.15 → 16.06 → 16.02 → 20.45 tok/s. Run-to-run variation from temperature 1.0, system load, and GPU boost is normal. The first load failed with `failed to allocate buffer for kv cache` at native context 131,072 with F16 KV. Dropping the KV type to Q8_0 is what made the full context load. |
| 2026-12-05 | **v1.0 — the guide.** First version. The verified configs for TwIL-8B (20.45 tok/s at full 131,072 context) and Qwen3.8-27B (7 tok/s), the KV-cache-in-RAM rule, the tuning order, and the lmstudio-community warning — everything in this repo. |
| — | **The KV cache discovery.** The core insight of this guide: with "Offload KV Cache to GPU" OFF, the KV cache lives in system RAM and VRAM holds model weights only. That is why a huge context works with the toggle OFF and crashes with it ON — and why the toggle flipping back ON when the model reloads is the first thing to check after any crash. |

---

[← Back to README](../README.md)
