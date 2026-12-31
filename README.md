# Arbuzer.gpt

**Arbuzer.gpt-40B** is a local open-weights LLM fine-tuned for C, Rust, x86/x86_64 Assembly, reverse engineering, defensive cybersecurity (InfoSec / SOC / Threat Hunting), and OSINT. Supports Ukrainian, English, and Russian. Distributed in GGUF format for Ollama and `llama.cpp`.

## Overview

| Parameter | Value |
| :--- | :--- |
| **Model** | `Arbuzer.gpt-40B` |
| **Base Model** | [`DavidAU/Qwen3.8-40B-Ultimate-Heretic-Uncensored-Build2`](https://huggingface.co/DavidAU/Qwen3.8-40B-Ultimate-Heretic-Uncensored-Build2) (Apache-2.0) |
| **Parameters** | 39.8B |
| **Weights (GGUF)** | [`Orbizer/Arbuzer.gpt-40B-GGUF`](https://huggingface.co/Orbizer/Arbuzer.gpt-40B-GGUF) |
| **Format** | GGUF (`Q4_K_M`, `Q3_K_M`) |
| **File Size** | `Q4_K_M`: 22.56 GB (4.96 BPW)<br>`Q3_K_M`: 18.12 GB (3.98 BPW) |
| **Recommended Memory** | `Q4_K_M`: 24-32 GB VRAM (or 32+ GB RAM with CPU offload)<br>`Q3_K_M`: 20-24 GB VRAM (or 24+ GB RAM with CPU offload) |

## Specialization

- **C:** systems programming, memory safety auditing, UB / buffer overflow / use-after-free analysis, low-level debugging.
- **Rust:** systems development, ownership and lifetimes, FFI, async and networking.
- **x86 / x86_64 Assembly:** NASM/GAS code generation and analysis, `-O2` x64 decompilation.
- **Cybersecurity / InfoSec:** Sigma detection rules, SIEM log triage, behavioral malware classification, SOC threat hunting (MITRE ATT&CK).
- **OSINT:** open-source intelligence workflows, pivoting, telemetry analysis, OSINT tooling.
- **Math & Reasoning:** math retention subset included to preserve general quantitative reasoning.

## Training Details

### Configuration
- **Method:** 4-bit QLoRA (NF4, double quantization, `bfloat16` compute, `paged_adamw_8bit`, SDPA)
- **LoRA:** `r = 32`, `lora_alpha = 64`, `lora_dropout = 0.05`
- **Target modules:** `q_proj`, `k_proj`, `v_proj`, `o_proj`, `gate_proj`, `up_proj`, `down_proj` (`exclude_modules=".*visual.*"`)
- **Trainable parameters:** `239,075,328` / `39,772,402,160` (`0.6011%`)
- **Loss masking:** assistant-only (ChatML)
- **Sequence length:** `1536`
- **Batch size:** `2` x `8` grad accumulation (effective batch `16`)
- **LR schedule:** `1.0e-4`, cosine decay, `weight_decay = 0.01`, `1.0` epoch
- **Hardware:** NVIDIA G4 (96 GB VRAM)

### Metrics & Export
- **Samples:** `12,000` train (including `570` distillation and identity rows) / `600` eval
- **Eval loss (epoch 0.27 -> 1.0):** `0.9379` -> `0.8563`
- **Final train loss (epoch 1.0):** `0.8542`
- **Quantization:** BF16 LoRA merge -> `llama.cpp` F16 GGUF -> `Q4_K_M` (22.56 GB) and `Q3_K_M` (18.12 GB)

## Datasets

Curated, cleaned, and deduplicated from public Hugging Face datasets (`gated=False`) in ChatML format:

| Domain | Sources |
| :--- | :--- |
| **x86/x64 Assembly** | `NickIBrody/x86-asm-instructions-23k`, `atul10/reverse_engineering_code_dataset_O2_x64_O2` |
| **C** | `matis35/cf-synt_V2`, `Mxode/StackOverflow-QA-C-Language-40k` |
| **Rust** | `Neloy262/rust_instruction_dataset` |
| **Cybersecurity / InfoSec** | `Trendyol/Trendyol-Cybersecurity-Instruction-Tuning-Dataset`, `pAILabs/infosec-security-qa` |
| **SOC / Detection / Sigma / SIEM** | `LoveAiPeace/sigma_rule`, `beatsprom/cybersecurity-soc-threat-hunting-sft-dpo-2026`, `infosec4tc/malware-behaviour-family-classification`, `infosec4tc/siem-log-triage-synthetic`, `darkknight25/Advanced_SIEM_Dataset` |
| **OSINT** | `crazyizzy/jihaz-1b-telemetry-dataset`, `tomvaillant/osint-tool-database` |
| **Math Retention** | `nvidia/OpenMathInstruct-2`, `meta-math/MetaMathQA`, `openai/gsm8k` |
| **Distillation & Identity** | Synthetic technical dialogues and multilingual `Arbuzer.gpt` identity (UA / EN / RU) |

## Usage

### Ollama (direct from Hugging Face)

```bash
ollama run hf.co/Orbizer/Arbuzer.gpt-40B-GGUF:Q4_K_M
```

Or with the smaller `Q3_K_M` quantization:

```bash
ollama run hf.co/Orbizer/Arbuzer.gpt-40B-GGUF:Q3_K_M
```

### Ollama (local GGUF)

Place `Arbuzer.gpt-40B-Q4_K_M.gguf` (or `Q3_K_M`) alongside the corresponding file from [`modelfiles/`](modelfiles/) and run:

```bash
ollama create arbuzer-gpt-40b -f modelfiles/Modelfile.40B-Q4_K_M
ollama run arbuzer-gpt-40b
```

### `llama.cpp`

```bash
llama-cli \
  -m Arbuzer.gpt-40B-Q4_K_M.gguf \
  -c 8192 \
  -ngl 99 \
  --temp 0.4 \
  -sys "You are Arbuzer.gpt, an expert AI assistant specializing in C, Rust, and x86/x86_64 Assembly systems programming, reverse engineering, defensive cybersecurity, information security, and open-source intelligence (OSINT)."
```

## License

Apache License 2.0. See [`LICENSE`](LICENSE).
