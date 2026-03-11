# Phase 01 Tutorial: Python and Environment Basics

Goal: create a clean, reproducible Python project environment before writing application code.

## Before you start

- Python installed locally
- terminal access
- Git available

## Tools, libraries, and services required

- Python
- `venv`
- `pip`
- no external service or account required

## Concepts first

### What is the Python interpreter?

It is the program that runs Python code.

### What is `pip`?

It installs Python packages into your environment.

### What is a virtual environment?

A virtual environment isolates this project’s packages from the rest of your machine.

Why that matters:
- avoids package conflicts
- keeps setup reproducible
- makes debugging less ambiguous

### What is `requirements.txt`?

It is a snapshot of the dependencies needed to run the project on another machine.

## What you are learning

- local Python project setup
- dependency isolation
- reproducible installs
- basic project layout discipline

## Step-by-step

1. Confirm Python is available.
```bash
python3 --version
```
2. Create and activate a virtual environment.
```bash
python3 -m venv .venv
source .venv/bin/activate
```
3. Install the minimum packages for this project.
```bash
pip install fastapi uvicorn
```
4. Freeze the current dependencies.
```bash
pip freeze > requirements.txt
```
5. Ensure the core folders exist:
   - `app/`
   - `data/`
   - `scripts/`
6. Add a `.gitignore` if it does not exist yet. At minimum include:
   - `.venv/`
   - `__pycache__/`
   - `.env`

## Recommended file structure after this phase

```text
RAGlyeh/
  app/
  data/
  scripts/
  requirements.txt
  .gitignore
```

## Verification

- `python3 --version` works.
- activating `.venv` changes your shell prompt.
- `pip freeze` shows at least `fastapi` and `uvicorn`.
- `requirements.txt` exists.

## Common mistakes

- installing packages globally instead of inside `.venv`
- skipping `requirements.txt`
- adding many packages before you need them
- forgetting to ignore `.env`

## Done when

- you can recreate the environment from scratch
- dependencies are written to `requirements.txt`
- the repo has a minimal and intentional folder layout

## Read now

- Python `venv`: https://docs.python.org/3/library/venv.html
- pip user guide: https://pip.pypa.io/en/stable/user_guide/

## Next phase

Move to [Phase 02 Tutorial: FastAPI Startup Basics](Phase-02-FastAPI-Startup-Basics).
