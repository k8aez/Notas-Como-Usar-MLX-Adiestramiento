


<img width="831" height="494" alt="Screenshot 2026-12-22 at 10 48 25 AM" src="https://github.com/user-attachments/assets/384886cd-f26c-4b3f-9eaa-c935abc43ae5" />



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
______________________________________________________________________________________________
```text
python3 -m venv .venv
source .venv/bin/activate
pip install -U mlx-lm
```
______________________________________________________________________________________________

<img width="831" height="494" alt="Screenshot 2026-12-22 at 11 00 15 AM" src="https://github.com/user-attachments/assets/576c1dcc-781c-4ddd-b6e2-6b1529a8972c" />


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
______________________________________________________________________________________________

```text

LLM inference script

options:
  -h, --help            show this help message and exit
  --model MODEL         The path to the local model directory or Hugging Face repo. If no model is
                        specified, then mlx-community/Llama-3.2-3B-Instruct-4bit is used.
  --trust-remote-code   Enable trusting remote code for tokenizer
  --adapter-path ADAPTER_PATH
                        Optional path for the trained adapter weights and config.
  --extra-eos-token EXTRA_EOS_TOKEN [EXTRA_EOS_TOKEN ...]
                        Add tokens in the list of eos tokens that stop generation.
  --system-prompt SYSTEM_PROMPT
                        System prompt to be used for the chat template
  --prompt, -p PROMPT   Message to be processed by the model ('-' reads from stdin)
  --image IMAGE [IMAGE ...]
                        Image files for the image placeholders of the prompt, in order.
  --prefill-response PREFILL_RESPONSE
                        Prefill response to be used for the chat template
  --max-tokens, -m MAX_TOKENS
                        Maximum number of tokens to generate
  --temp TEMP           Sampling temperature
  --top-p TOP_P         Sampling top-p
  --min-p MIN_P         Sampling min-p
  --top-k TOP_K         Sampling top-k
  --xtc-probability XTC_PROBABILITY
                        Probability of XTC sampling to happen each next token
  --xtc-threshold XTC_THRESHOLD
                        Threshold the probs of each next token candidate to be sampled by XTC
  --min-tokens-to-keep MIN_TOKENS_TO_KEEP
                        Minimum tokens to keep for min-p sampling.
  --seed SEED           PRNG seed
  --ignore-chat-template
                        Use the raw prompt without the tokenizer's chat template.
  --use-default-chat-template
                        Use the default chat template
  --chat-template-config CHAT_TEMPLATE_CONFIG
                        Additional config for `apply_chat_template`. Should be a dictionary of string
                        keys to values represented as a JSON decodable string.
  --verbose VERBOSE     Log verbose output when 'True' or 'T' or only print the response when 'False' or
                        'F'
  --max-kv-size MAX_KV_SIZE
                        Set the maximum key-value cache size
  --prefill-step-size PREFILL_STEP_SIZE
                        Number of prompt tokens to process at a time. Smaller values lower peak memory
                        during prefill (default: 2048)
  --prompt-cache-file PROMPT_CACHE_FILE
                        A file containing saved KV caches to avoid recomputing them
  --quantize-activations, -qa
                        Quantize activations using the same quantization config as the corresponding
                        layer.
  --kv-bits KV_BITS     Number of bits for KV cache quantization. Defaults to no quantization.
  --kv-group-size KV_GROUP_SIZE
                        Group size for KV cache quantization.
  --quantized-kv-start QUANTIZED_KV_START
                        When --kv-bits is set, start quantizing the KV cache from this step onwards.
  --draft-model DRAFT_MODEL
                        A model to be used for speculative decoding.
  --num-draft-tokens NUM_DRAFT_TOKENS
                        Number of tokens to draft when using speculative decoding.
```
<img width="831" height="494" alt="Screenshot 2026-12-22 at 11 06 44 AM" src="https://github.com/user-attachments/assets/f4944763-3d4f-4f75-9b3b-b0b0836b1fc8" />
