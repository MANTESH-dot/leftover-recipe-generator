# 🍳 Leftover Food Recipe Generator

An AI-powered recipe recommendation tool that transforms everyday refrigerator leftovers into practical, tasty, and balanced meals. Users input whatever surplus ingredients they have on hand, and the system synthesizes realistic preparation steps, suggested cooking methods, and optional flavor enhancers.

This repository features both cloud-based LLM generation and local, privacy-first inference using **Ollama** (Llama 3.2).

---

## 📌 Features

- **Dynamic Ingredient Parsing:** Accepts freeform or comma-separated lists of leftover food items.
- **Pantry Staple Assumption:** Sensibly assumes common basic staples (oil, salt, pepper, water) to produce actionable cooking instructions.
- **Dual Engine Architecture:**
  - **Cloud Inference:** Connect to cutting-edge models (e.g., GPT-5.4 / GPT-4o) for high-reasoning, chef-level culinary instructions.
  - **Local Inference:** Run 100% offline and free via [Ollama](https://ollama.com/) using lightweight local models such as `llama3.2:3b`.
- **Structured Output:** Enforces clear breakdowns: Prep/Cook times, Servings, Ingredient List, Step-by-Step Directions, and Chef's Tips.

---

## 🔬 Model Benchmarking: GPT-5.4 vs. Llama 3.2 (Local)

During testing with the prompt:  
> *"Leftovers: bread, tomato, cheese, salmon"*

| Evaluation Criteria | GPT-5.4 | Llama 3.2 (3B via Ollama) |
| :--- | :--- | :--- |
| **Culinary Realism** | **High:** Correctly reasoned that salmon must be reheated/cooked and flaked, and melted cheese requires low heat with a lid. | **Basic:** Assembled a cold sandwich. Mentioned melted cheese in description but omitted cooking steps in the method. |
| **Ingredient Discipline** | Cleanly integrated common pantry staples (cooking oil, salt, pepper). | Leaked negative artifact: included `"Milk - not needed"` in the ingredient list. |
| **Edge Readiness** | Requires cloud API access, token cost, and network connectivity. | Runs completely local on low-resource machines with near-zero latency. |
| **Overall Score** | **9 / 10** | **5 / 10** (can be improved with stronger system prompting or stepping up to an 8B model). |

---

## 🛠️ Project Structure


# Leftover Food Dishes: Recipe Generator

An intelligent recipe generation pipeline that takes available leftover ingredients and produces structured, practical, and delicious meal ideas. This project explores and benchmarks output quality between cloud LLMs (OpenAI GPT) and local small language models (Llama 3.2 via Ollama).

---

## Project Structure

```text
LEFTOVER_RECIPE_PROJECT/
├── .venv/                         # Virtual environment
├── src/
│   └── leftover_recipe_project/
│       └── __init__.py            # Core package module
├── .env                           # Environment variables (API keys)
├── .gitignore                     # Git ignore rules
├── .python-version                # Python runtime pin
├── main.ipynb                     # Main notebook: prompt testing, API calls, comparisons
├── pyproject.toml                 # uv/Python project metadata and dependencies
├── README.md                      # Project documentation
└── uv.lock                        # Locked dependencies (managed via uv)
```

---

## 🚀 Quickstart

### Prerequisites

1. **Python 3.10+**
2. *(Optional for local inference)* **[Ollama](https://ollama.com/download)** installed and running.

### 1. Clone the Repository

```bash
git clone https://github.com/your-username/leftover-recipe-generator.git
cd leftover-recipe-generator
```

### 2. Environment Setup

```bash
python -m venv venv
# On macOS/Linux:
source venv/bin/activate
# On Windows:
# venv\Scripts\activate

pip install -r requirements.txt
```

### 3. Running with Ollama (Llama 3.2)

1. Make sure the Ollama daemon is running:
   ```bash
   ollama serve
   ```
2. Pull the Llama 3.2 model:
   ```bash
   ollama pull llama3.2
   ```
3. Set your engine mode to `ollama` in your configuration or launch the app:
   ```bash
   python app.py --model ollama
   ```

### 4. Running with Cloud Models (GPT)

1. Copy `.env.example` to `.env`:
   ```bash
   cp .env.example .env
   ```
2. Add your API key:
   ```env
   OPENAI_API_KEY=your_api_key_here
   ```
3. Launch the app:
   ```bash
   python app.py --model gpt
   ```

---

## 💡 Prompt Engineering Tips for Small Models (Llama 3.2)

Small edge models ($1\text{B} - 3\text{B}$ parameters) are prone to hallucinating negative constraints (e.g., `"Milk - not needed"`). To get the best recipe generation out of local models:

1. **Avoid negative instruction lists:** Instead of *"Do not include ingredients the user didn't mention"*, use positive constraints: *"List ONLY ingredients that are actively used in the preparation steps."*
2. **Explicit Cooking Enforcements:** Include: *"If any protein is raw or cold, provide explicit heating and cooking steps before assembly."*
3. **Upgrade when possible:** If you have 8GB+ RAM/VRAM, try running `ollama run llama3.1:8b` or `ollama run qwen2.5:7b` for significantly better culinary coherence.

---
