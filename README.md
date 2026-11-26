# qwen3.5-4b-ste100

[![Open In Colab](https://colab.research.google.com/assets/colab-badge.svg)](https://colab.research.google.com/github/YOUR_USERNAME/qwen3.5-4b-ste100/blob/main/YOUR_NOTEBOOK.ipynb)

A locally runnable **Qwen 3.5 4B** model fine-tuned with Unsloth to answer technical maintenance and troubleshooting queries strictly in **ASD-STE100 Simplified Technical English (STE)**.

## Why ASD-STE100?
Field technicians need unambiguous, direct instructions—not verbose LLM filler. This model enforces STE rules (approved vocabulary, active voice, short sentences, one instruction per step) while running completely offline on consumer hardware.

## Example Output

**Prompt:**
> How do I inspect a hydraulic pump for leaks before startup?

**Model Response (ASD-STE100):**
> 1. Clean the outer surface of the hydraulic pump with a lint-free cloth.
> 2. Examine the housing, seals, and fluid lines for cracks or wetness.
> 3. Confirm that all fitting connections are tight.
> 4. If you find a leak, do not start the pump. Replace the damaged seal or tighten the fitting first.

## Training & Quantization
- **Base Model:** `Qwen/Qwen3.5-4B`
- **Method:** QLoRA via Unsloth (Google Colab T4 GPU)
- **Dataset:** ~3,000 instruction-response pairs formatted in ASD-STE100
- **Export:** Quantized to `Q4_K_M` GGUF for local inference

## Run Locally with Ollama

1. Download the `.gguf` file and `Modelfile` from the releases/files.
2. Create the local model:
   ```bash
   ollama create qwen-ste100 -f Modelfile
