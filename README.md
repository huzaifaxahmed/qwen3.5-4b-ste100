# Qwen 3.5 (4B) — ASD-STE100 Simplified Technical English Maintenance Assistant

[![Open In Colab](https://colab.research.google.com/assets/colab-badge.svg)](https://colab.research.google.com/github/huzaifaxahmed/qwen3.5-4b-ste100/blob/main/Qwen3.5_(4B).ipynb)
[![Hugging Face GGUF](https://img.shields.io/badge/%F0%9F%A4%97%20Hugging%20Face-GGUF%20Weights-yellow)](https://huggingface.co/huzaifaxahmed/qwen3.5-4b-ste100-gguf)
[![License: Apache 2.0](https://img.shields.io/badge/License-Apache%202.0-blue.svg)](https://opensource.org/licenses/Apache-2.0)

An offline-first aerospace and industrial maintenance assistant fine-tuned from **`unsloth/Qwen3.5-4B`** using 4-bit QLoRA to enforce strict **ASD-STE100 (Simplified Technical English)** compliance. Exported to **`Q4_K_M` GGUF (2.82 GB)** for zero-latency local inference via **Ollama** in air-gapped hangars, workshops, and field environments.

Built by **Huzaifa Ahmed** and **Abdullah Subhan** for the **Qwen Local Hackathon 2026**.

---

## Why ASD-STE100 Locally?

* **Air-Gapped Security:** Aviation and heavy industrial maintenance facilities prohibit sending proprietary fault logs or equipment queries to external cloud APIs.
* **Zero Ambiguity ("One Word, One Meaning"):** General-purpose LLMs routinely violate ASD-STE100 by generating multi-clause passive prose, contractions, and unapproved synonyms (`verify`, `ensure`, `check`, `disconnect`) that introduce translation and technician comprehension risks.
* **Safety & OEM Spec Discipline:** The fine-tuned model enforces active imperative steps, strict sentence length limits ($\le 20$ words for procedural steps, $\le 25$ words for descriptive text), and refuses to hallucinate equipment torque, pressure, or voltage limits—deferring to approved OEM maintenance manuals.

---

## Model & Training Configuration

| Parameter | Value |
| :--- | :--- |
| **Base Model** | `unsloth/Qwen3.5-4B` |
| **Fine-Tuning Method** | 4-bit QLoRA (`r = 16`, `lora_alpha = 16`, `lora_dropout = 0`) |
| **Target Modules** | `q_proj`, `k_proj`, `v_proj`, `o_proj`, `gate_proj`, `up_proj`, `down_proj` |
| **Dataset Splits** | `train.jsonl` & `val.jsonl` across 8 engineering domains & 4 task types |
| **Training Schedule** | 2 epochs (170 optimizer steps, cosine LR schedule, peak LR `2e-4`) |
| **Training Hardware** | Google Colab NVIDIA T4 GPU (~10 minutes) |
| **Export & Quantization** | Merged 16-bit weights quantized to `Q4_K_M` GGUF (`2.82 GB`) |

---

## Training Progress

![Qwen 3.5 4B ASD-STE100 Training and Validation Curves](training_curves.png)

* **Training Loss:** Decreased smoothly from **`2.3142`** to **`0.8505`** over 170 steps.
* **Validation Loss (`val.jsonl`):** Converged steadily from **`1.27`** to **`1.15`** across evaluation checkpoints with zero overfitting.

---

## Benchmark & Qualitative Comparison

Evaluated on 20 held-out validation prompts (`eval_comparison_results.json`) testing automated ASD-STE100 compliance rules (banned vocabulary detection, zero contractions, active imperative voice, and $\le 20/25$-word sentence limits):

| Metric | Base Qwen 3.5 4B | Fine-Tuned Qwen 3.5 4B (STE100) |
| :--- | :---: | :---: |
| **STE100 Compliance Pass Rate** | **[Base %]** | **[Fine-Tuned %]** |
| **Sentence Length Discipline ($\le 20/25$ words)** | Fails (long multi-clause prose) | Passes |
| **Banned Word & Contraction Avoidance** | Fails | Passes |
| **Unknown OEM Spec Handling** | Guesses generic values | Defers to approved OEM manual |

Full prompt-by-prompt outputs are logged in [`eval_comparison_results.json`](eval_comparison_results.json).

---

## Run Locally with Ollama

### 1. Download the Quantized GGUF
Download the `Q4_K_M` GGUF weights (~2.82 GB) from Hugging Face:
```bash
curl -L -o Qwen3.5-4B.Q4_K_M.gguf "[https://huggingface.co/huzaifaxahmed/qwen3.5-4b-ste100-gguf/resolve/main/Qwen3.5-4B.Q4_K_M.gguf](https://huggingface.co/huzaifaxahmed/qwen3.5-4b-ste100-gguf/resolve/main/Qwen3.5-4B.Q4_K_M.gguf)"
