# MLX + Qwen Lab (M1 Max 32GB)

Notas, recetas de entorno y scripts de utilidad para correr, cuantizar y hacer *fine-tuning* (**LoRA / QLoRA**) con modelos **Qwen** de forma nativa en Apple Silicon usando **MLX** (`mlx-lm`), con **Ollama** como opción secundaria.

## Entorno de hardware
* **Equipo:** Apple **M1 Max**
* **Memoria unificada:** **32 GB** (~22–23 GB útiles para GPU sin *swap* agresivo)
* **Sistema:** macOS (flujo por terminal + Python + SQLite)

## Estructura del repositorio
```text
mlx-qwen-lab/
├── README.md                  # Este archivo
├── docs/
│   ├── 01-ambiente-mlx.md     # Setup de Python, mlx-lm y límites en M1 Max
│   ├── 02-flujo-scripts.md    # Scripts de extracción, limpieza y SQLite
│   ├── 03-qwen-notas.md       # Cuantizaciones, benchmarks, prompts y fallos
│   └── 04-ollama-backup.md    # Presets/Modelfiles secundarios en Ollama
├── configs/                   # Configs YAML/JSON para LoRA / QLoRA
├── scripts/                   # Utilidades Python / CLI
└── .gitignore                 # Excluye pesos, cachés y bases de datos pesadas
```

```text
python3 -m venv .venv
source .venv/bin/activate
pip install -U mlx-lm
```

```text
usage: mlx_lm [-h] [--model MODEL] [--trust-remote-code] [--adapter-path ADAPTER_PATH]
              [--extra-eos-token EXTRA_EOS_TOKEN [EXTRA_EOS_TOKEN ...]] [--system-prompt SYSTEM_PROMPT]
              [--prompt PROMPT] [--image IMAGE [IMAGE ...]] [--prefill-response PREFILL_RESPONSE]
              [--max-tokens MAX_TOKENS] [--temp TEMP] [--top-p TOP_P] [--min-p MIN_P] [--top-k TOP_K]
              [--xtc-probability XTC_PROBABILITY] [--xtc-threshold XTC_THRESHOLD]
              [--min-tokens-to-keep MIN_TOKENS_TO_KEEP] [--seed SEED] [--ignore-chat-template]
              [--use-default-chat-template] [--chat-template-config CHAT_TEMPLATE_CONFIG]
              [--verbose VERBOSE] [--max-kv-size MAX_KV_SIZE] [--prefill-step-size PREFILL_STEP_SIZE]
              [--prompt-cache-file PROMPT_CACHE_FILE] [--quantize-activations] [--kv-bits KV_BITS]
              [--kv-group-size KV_GROUP_SIZE] [--quantized-kv-start QUANTIZED_KV_START]
              [--draft-model DRAFT_MODEL] [--num-draft-tokens NUM_DRAFT_TOKENS]
```
