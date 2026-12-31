# 🍉 Arbuzer.gpt

**Arbuzer.gpt** — локальна спеціалізована LLM-модель, донавчена для системного програмування (**C**, **Rust**, **x86/x86_64 Assembly**), реверс-інжинірингу, захисної кібербезпеки (**InfoSec / SOC / Threat Hunting**) та розвідки з відкритих джерел (**OSINT**).

Підтримує **українську**, **англійську** та **російську** мови, оптимізована для повністю локального офлайн-запуску через **Ollama** та **llama.cpp** у форматі **GGUF**.

---

## 📦 Лінійка моделей

| Модель | Базова модель (Apache-2.0) | Параметри | Статус | Квантизація GGUF | Ваги |
| :--- | :--- | :---: | :---: | :--- | :--- |
| **Arbuzer.gpt-40B** | [`DavidAU/Qwen3.8-40B-Ultimate-Heretic-Uncensored-Build2`](https://huggingface.co/DavidAU/Qwen3.8-40B-Ultimate-Heretic-Uncensored-Build2) | 39.8B | ✅ Навчена та експортована | `Q4_K_M` (22.56 ГБ, 4.96 BPW)<br>`Q3_K_M` (18.12 ГБ, 3.98 BPW) | *[Додати посилання на Hugging Face]* |
| **Arbuzer.gpt-14B** | [`RootMonsteR/Qwen3-14B-Abliterated`](https://huggingface.co/RootMonsteR/Qwen3-14B-Abliterated) | 14.9B | 🚧 Компактна конфігурація | `Q4_K_M` / `Q3_K_M` | *[У процесі]* |

> **Примітка:** Файли ваг `.gguf` (18–23 ГБ) перевищують ліміти GitHub (100 МБ на файл), тому публікуються окремо на **Hugging Face Hub**.

---

## 🎯 Спеціалізація

- **C та системне програмування:** аудит роботи з пам'яттю, пошук UB / buffer overflow / use-after-free, системні виклики та низькорівнева оптимізація.
- **Rust:** безпечна системна розробка, ownership/lifetimes, FFI, асинхронний та мережевий код.
- **x86 / x86_64 Assembly:** написання та розбір коду (NASM/GAS), аналіз декомпільованого x64-коду (`-O2`).
- **Кібербезпека та InfoSec:** написання правил **Sigma**, SIEM-тріаж логів, класифікація поведінки шкідливого ПЗ, threat hunting (MITRE ATT&CK).
- **OSINT:** методології розвідки з відкритих джерел, півотінг, аналіз телеметрії та підбір спеціалізованих інструментів.
- **Математичне й алгоритмічне мислення:** збереження загального reasoning завдяки math-retention підмножині.

---

## 🧪 Деталі навчання (`Arbuzer.gpt-40B`)

### Метод і гіперпараметри
- **Метод:** 4-bit **QLoRA** (NF4, double quantization, `bfloat16` compute, `paged_adamw_8bit`, SDPA)
- **LoRA-адаптер:** `r = 32`, `lora_alpha = 64`, `lora_dropout = 0.05`
- **Цільові шари:** `q_proj`, `k_proj`, `v_proj`, `o_proj`, `gate_proj`, `up_proj`, `down_proj` (візуальний енкодер виключено: `exclude_modules=".*visual.*"`)
- **Навчані параметри:** `239,075,328` із `39,772,402,160` (`0.6011%`)
- **Маскування loss:** assistant-only masking (ChatML, loss обчислюється лише на токенах відповіді)
- **Контекст навчання (`max_seq_len`):** `1536` токенів
- **Розмір батча:** `batch_size = 2`, `grad_accum = 8` (ефективний batch = `16`)
- **Розклад LR:** `1.0e-4`, cosine decay, `weight_decay = 0.01`, `1.0` епоха
- **Обладнання:** NVIDIA G4 (96 ГБ VRAM)

### Метрики навчання
- **Тренувальна вибірка:** `12,000` відібраних прикладів (включно з `570` пріоритетними прикладами дистиляції та ідентичності)
- **Оціночна вибірка:** `600` прикладів
- **Початковий `eval_loss` (epoch 0.27):** `0.9379`
- **Фінальний `train_loss` (epoch 1.0):** `0.8542`
- **Фінальний `eval_loss` (epoch 1.0):** `0.8563`
- **Експорт:** злиття LoRA в BF16 + конвертація через `llama.cpp` у `F16` → квантизація в `Q4_K_M` (`22.56 ГБ`) та `Q3_K_M` (`18.12 ГБ`)

---

## 📚 Джерела датасету

Навчальна вибірка зібрана, очищена та дедуплікована з відкритих датасетів Hugging Face (`gated=False`) у форматі ChatML:

| Домен | Джерела |
| :--- | :--- |
| **x86/x64 Assembly** | `NickIBrody/x86-asm-instructions-23k`, `atul10/reverse_engineering_code_dataset_O2_x64_O2` |
| **C (розробка та аудит)** | `matis35/cf-synt_V2`, `Mxode/StackOverflow-QA-C-Language-40k` |
| **Rust** | `Neloy262/rust_instruction_dataset` |
| **Кібербезпека / InfoSec** | `Trendyol/Trendyol-Cybersecurity-Instruction-Tuning-Dataset`, `pAILabs/infosec-security-qa` |
| **SOC / Detection / Sigma / SIEM** | `LoveAiPeace/sigma_rule`, `beatsprom/cybersecurity-soc-threat-hunting-sft-dpo-2026`, `infosec4tc/malware-behaviour-family-classification`, `infosec4tc/siem-log-triage-synthetic`, `darkknight25/Advanced_SIEM_Dataset` |
| **OSINT** | `crazyizzy/jihaz-1b-telemetry-dataset`, `tomvaillant/osint-tool-database` |
| **Math & Reasoning Retention** | `nvidia/OpenMathInstruct-2`, `meta-math/MetaMathQA`, `openai/gsm8k` |
| **Дистиляція та ідентичність** | Синтетичні технічні діалоги та багатомовна ідентичність `Arbuzer.gpt` (UA / EN / RU) |

---

## 🚀 Як запустити локально

### Варіант 1: Через Ollama (із локальним файлом `.gguf`)

1. Завантажте файл моделі `Arbuzer.gpt-40B-Q4_K_M.gguf` у папку з відповідним `Modelfile` (із каталогу [`modelfiles/`](modelfiles/)).
2. Створіть та запустіть модель в Ollama:

```bash
ollama create arbuzer-gpt-40b -f modelfiles/Modelfile.40B-Q4_K_M
ollama run arbuzer-gpt-40b
```

### Варіант 2: Напряму з Hugging Face через Ollama *(після публікації ваг на HF)*

```bash
ollama run hf.co/<your-hf-username>/Arbuzer.gpt-40B-GGUF:Q4_K_M
```

### Варіант 3: Через `llama.cpp`

```bash
llama-cli \
  -m Arbuzer.gpt-40B-Q4_K_M.gguf \
  -c 8192 \
  -ngl 99 \
  --temp 0.4 \
  -sys "You are Arbuzer.gpt, an expert AI assistant specializing in C, Rust, and x86/x86_64 Assembly systems programming, reverse engineering, defensive cybersecurity, information security, and open-source intelligence (OSINT)."
```

---

## 💻 Системні вимоги (орієнтовні)

| Квантизація | Розмір файлу | Рекомендована VRAM / Unified RAM |
| :--- | :---: | :---: |
| `Arbuzer.gpt-40B-Q4_K_M.gguf` | ~22.6 ГБ | 24–32 ГБ VRAM (або 32+ ГБ RAM із частковим offload на CPU) |
| `Arbuzer.gpt-40B-Q3_K_M.gguf` | ~18.1 ГБ | 20–24 ГБ VRAM (або 24+ ГБ RAM із CPU offload) |

---

## 📁 Структура репозиторію

```text
Arbuzer.gpt/
├── README.md                     # Опис проєкту, метрики, інструкції запуску
├── LICENSE                       # Ліцензія Apache-2.0
├── .gitignore                    # Захист від випадкового коміту ваг (.gguf) та ключів
└── modelfiles/
    ├── Modelfile.40B-Q4_K_M      # Ollama Modelfile для 40B Q4_K_M
    ├── Modelfile.40B-Q3_K_M      # Ollama Modelfile для 40B Q3_K_M
    └── Modelfile.14B-Q4_K_M      # Ollama Modelfile для 14B Q4_K_M
```

---

## ⚠️ Відповідальне використання

Проєкт створено виключно для системної розробки, освіти, захисної кібербезпеки, авторизованого аудиту та досліджень OSINT. Використовуйте модель відповідально та відповідно до чинного законодавства.

## 📄 Ліцензія

Поширюється за ліцензією **Apache License 2.0** (див. [`LICENSE`](LICENSE)), успадкованою від базових моделей Qwen3 / Qwen3.8.
