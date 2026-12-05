# Posting

[← Back to README](../README.md)

Repo layout and pre-push checklist for this project.

---

## Repo layout

```text
lm-studio-8gb-vram-model-tuning/
├── README.md               ← this repo's front page (quickstart first, results up front)
├── LICENSE                 ← Apache 2.0, Copyright 2026 Arin Menasakanian
├── SECURITY.md             ← supported versions, private vulnerability reporting
├── social-preview.png      ← 1280x640 banner (title + tagline, dark background, chevron strip)
├── .github/
│   ├── dependabot.yml      ← weekly pip + github-actions updates
│   └── ISSUE_TEMPLATE/
│       ├── bug_report.md
│       └── feature_request.md
├── .devcontainer/
│   └── devcontainer.json   ← Codespaces prebuilds
└── docs/
    ├── install.md          ← full setup, model folder rules, Local Server, Bionic, restart rules
    ├── architecture.md     ← how it works, KV cache mechanics, tuning order, rules
    ├── example-output.md   ← the full verified TwIL-8B and Qwen3.8-27B load configs
    ├── measured-results.md ← live speeds on the reference PC
    ├── troubleshooting.md  ← every common failure and its exact fix
    ├── fix-history.md      ← what broke, what changed, why the settings look this way
    ├── posting.md          ← this page
    └── images/
        ├── how-it-works.svg    ← chevron diagram, 5 steps
        └── tuning-order.svg    ← chevron diagram, 7 steps
```

GitHub renders the tables and callouts in these files natively. The chevron diagrams are standalone SVG files under `docs/images/`, linked from the README and `docs/architecture.md`.

---

## Checklist before pushing

1. Verify every file is non-empty and correct — README line count, byte size, and MD5 recorded after the final edit.
2. Verify every link in the README and docs resolves to a real file in the repo.
3. Check US spelling throughout (maximizes, not maximises; behavior, not behaviour).
4. Check that no lmstudio-community model is recommended anywhere in the repo.
5. Check that "Local Server" is named correctly — never a "Developer tab".
6. Check that paths given to a local model use forward slashes.
7. Check that models are called by name and size, never "Recipe A/B/C".
8. Check that only LM Studio and Bionic carry a ✅ in the Works with table.
9. Confirm the social preview is 1280x640 with the exact title and tagline.
10. Confirm the chevron diagrams carry the repo name and the real step count, with no watermark, footer, or placeholder text.

Suggested repo description:

```text
Load big models on an 8GB GPU without black screens — the KV-cache and offload settings that actually work. Verified live in LM Studio and Bionic on an RTX 3070 8GB.
```

Suggested topics: `lm-studio`, `bionic`, `llm`, `gpu`, `vram`, `gguf`

---

## Limitations

- **Tested on one hardware profile.** Every number in this guide was measured on the reference PC (i9-9900K, RTX 3070 8 GB, 32 GB RAM). The settings apply to other machines, but the exact offload count that fits will differ.
- **Windows + LM Studio first.** Paths, the Local Server location, and the toggle names come from a Windows LM Studio setup. Bionic shares the same model folder. Other llama.cpp front ends use the same settings under different names.
- **A guide, not a tool.** There is no code in this repo. The configs are hand-verified load settings — if a config works and you want to push, change one setting at a time and measure after each change.

---

[← Back to README](../README.md)
