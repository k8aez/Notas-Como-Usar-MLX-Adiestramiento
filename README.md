# Ollama + Qwen Lab (M1 Max 32GB)

Notas, recetas de entorno y scripts de utilidad para correr, evaluar y experimentar con modelos **Qwen** de forma local usando **Ollama** (y referencia a **MLX** / `mlx-lm`) en Apple Silicon.

## Entorno de hardware
* **Equipo:** MacBook Pro / Mac Studio — Apple **M1 Max**
* **Memoria unificada:** **32 GB** (~22–23 GB útiles para GPU sin *swap* agresivo)
* **Sistema:** macOS (flujo por terminal + Python + SQLite)

## Estructura del repositorio
```text
ollama-qwen-lab/
├── README.md                  # Este archivo
├── docs/
│   ├── 01-ambiente-ollama.md  # Instalación, variables y límites en M1 Max
│   ├── 02-flujo-scripts.md    # Scripts de ayuda, extracción y SQLite
│   └── 03-qwen-notas.md       # Pruebas, cuantizaciones, prompts y fallos
├── modelfiles/                # Modelfiles y presets personalizados
├── scripts/                   # Utilidades Python / CLI
└── .gitignore                 # Excluye pesos, cachés y bases de datos pesadas
