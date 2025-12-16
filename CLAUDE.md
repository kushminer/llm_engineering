# CLAUDE.md

This file provides guidance to Claude Code (claude.ai/code) when working with code in this repository.

## Repository Overview

This is an 8-week LLM Engineering course repository by Ed Donner. It teaches AI/LLM concepts through hands-on Jupyter notebooks, progressing from basic API usage to autonomous agentic AI systems.

## Development Environment

### Package Management with uv
This project uses **uv** (not pip or conda) for package management:
```bash
uv sync                    # Install all dependencies from pyproject.toml
uv add <package>           # Add a new dependency (instead of pip install)
uv run <script>            # Run a Python script (instead of python <script>)
uv run jupyter notebook    # Run Jupyter
```

### Environment Setup
- Python 3.11+ required (specified in `.python-version`)
- Dependencies defined in `pyproject.toml`
- API keys stored in `.env` file (not committed to git)
- Required environment variables:
  - `OPENAI_API_KEY` - for OpenAI API access
  - Additional keys as needed: `ANTHROPIC_API_KEY`, `GOOGLE_API_KEY`

### Running Notebooks
Open notebooks in Cursor or VS Code with the Jupyter extension. Select the `.venv` Python interpreter as the kernel.

## Repository Structure

```
week1/         # Intro to LLMs, API basics, web scraping, prompt engineering
week2/         # Agentic AI, tool use, multi-model conversations
week3/         # HuggingFace, tokenizers, local models (uses Google Colab)
week4/         # Code generation, optimization
week5/         # RAG (Retrieval Augmented Generation), vector databases (ChromaDB)
week6/         # Fine-tuning frontier models
week7/         # Fine-tuning open-source models (uses Google Colab)
week8/         # Autonomous agentic AI systems with Modal deployment
guides/        # Supplementary tutorials (Python, Git, APIs, async, etc.)
setup/         # Installation instructions for different platforms
community-contributions/  # Student project submissions
```

### Week Content Pattern
Each week folder contains:
- `day1.ipynb` through `day5.ipynb` - Daily lessons
- `week* EXERCISE.ipynb` - Weekly challenge
- `community-contributions/` - Student solutions
- Supporting Python files for that week's projects

## Key Technologies Used

- **LLM APIs**: OpenAI, Anthropic (Claude), Google Gemini, Ollama (local)
- **Frameworks**: LangChain, Gradio (for UIs)
- **Vector DB**: ChromaDB for RAG implementations
- **ML/DL**: PyTorch, Transformers, Sentence-Transformers
- **Deployment**: Modal (serverless), Google Colab (for GPU work)
- **Other**: BeautifulSoup (scraping), WandB (experiment tracking)

## API Cost Considerations

The course is designed for minimal API spend. For budget-conscious development:
- OpenAI: Use `gpt-4.1-nano` instead of larger models
- Anthropic: Use `claude-3-haiku-20240307`
- Free alternatives: Ollama (local), OpenRouter, Gemini free tier

See `guides/09_ai_apis_and_ollama.ipynb` for detailed free alternatives.

## Code Conventions

- Notebooks are the primary development medium
- Each notebook is self-contained with its own imports
- `.pkl` files are generated during exercises (gitignored)
- Vector databases stored in `vector_db/` directories (gitignored)
- Model caches stored in `model_cache/` (gitignored)
