# CLAUDE.md

This file provides guidance to Claude Code (claude.ai/code) when working with code in this repository.

## What this repo is

A personal learning repo (not an application): notes, code-alongs and practice on the path from Python foundations to LLM application development. Most content is Jupyter notebooks; the `.py` files are standalone lesson scripts, not a package. There is no build, lint config, or test suite.

The code is written by hand to learn from it. Files are heavily commented with *what each step does and why*, and those comments double as the user's notes — preserve them when editing, and favor explaining over silently rewriting.

## Environment

- Single root **uv** project for every folder: Python 3.12 (`.python-version`), deps in `pyproject.toml` / `uv.lock`.
- Install: `uv sync`. Add a dependency: `uv add <pkg>`.
- Run a script: `uv run python path/to/script.py` (run from the script's own directory when it imports a sibling module, e.g. `company_sales_brochure.py` imports `scraper`).
- Notebooks use the `.venv` kernel at the repo root.
- LLM scripts call `load_dotenv()` and read API keys (e.g. `OPENAI_API_KEY`) from a gitignored `.env`. Many providers (Gemini, Ollama at `http://localhost:11434/v1`, etc.) are reached through the OpenAI-compatible client with a custom `base_url`.

## Layout

- `python/` — numbered course sections (`01_intro_to_python` … `04_advanced_python_dev_part_1`); OOP lessons are under `03_object_oriented_programming/oop/NN_topic/`.
- `data/` — NumPy tutorial, organized by phase (`phase_01` … `phase_04`, plus deep dives).
- `ai_engineer_core_track/` — LLM engineering course, one folder per week (`weekNN_<theme>/`), files named `weekNN_dayNN[_practice]`. Each `dayNN_main.py` opens with a docstring listing what the lesson covered and the task spec.
- `practice/` — unaided rebuilds and exercises (by topic, plus `daily_revists/` with date-named notebooks, `DD-MM-YY.ipynb`).
- `notes/` — cleaned-up topic notes, mirroring the `python/` section structure.
- `networking/` — standalone notes (e.g. SSH).
- `archives/` — earlier repos merged in via git subtree (`python_courses/`, `llm-engineering/`); their READMEs list the source courses. Treat as read-only history.
