# Phases 1-2 Tutorial (FastAPI Foundations)

Goal: build a reliable local baseline so every later milestone is easier.

This tutorial covers:
- Phase 1: Python and environment basics
- Phase 2: FastAPI startup basics

## You need before starting

- Python installed
- terminal access
- a project folder

## Concepts first

### What is FastAPI?

FastAPI is a Python web framework for building APIs.

An API is a program interface exposed over HTTP.

In this project, FastAPI will expose endpoints like:
- `GET /health`
- `POST /stories`
- `POST /ask`

### What is Uvicorn?

Uvicorn is the server that runs your FastAPI app locally.

FastAPI defines the application.
Uvicorn actually serves it.

### What is a virtual environment?

A virtual environment isolates project dependencies from the rest of your machine.

Why it matters:
- avoids dependency conflicts
- keeps the project reproducible
- makes debugging much easier

### What does `app.main:app` mean?

It means:
- import the module `app.main`
- then find the variable named `app`

If that variable is a FastAPI application object, Uvicorn can run it.

## What you are learning

- how FastAPI app startup works
- dependency isolation with `.venv`
- reproducible environment setup
- basic API verification discipline

## Core principles

- Keep the surface area tiny first.
- Reproducibility beats speed.
- Verify behavior before adding features.

## Step-by-step

1. Create and activate environment.
```bash
python3 -m venv .venv
source .venv/bin/activate
```
2. Install minimum dependencies and freeze.
```bash
pip install fastapi uvicorn
pip freeze > requirements.txt
```
3. Ensure root folders exist: `app/`, `scripts/`, `data/`.
4. Create `app/main.py` with one endpoint: `GET /health` -> `{ "status": "ok" }`.
5. Run server with reload.
```bash
uvicorn app.main:app --reload
```
6. Verify endpoint in browser or curl.

## Expected first file structure

```text
RAGlyeh/
  app/
    main.py
  scripts/
  data/
  requirements.txt
```

## What each file/folder is for

- `app/`: the running backend application
- `scripts/`: helper scripts you do not expose as API routes
- `data/`: local story files and later eval datasets
- `requirements.txt`: reproducible Python dependencies

## Why this matters

If setup is unstable now, every later bug will be harder to diagnose. These first phases remove environment noise.

## Common mistakes

- Installing globally instead of `.venv`
- Adding many dependencies early
- Skipping `requirements.txt`
- Not understanding whether a startup failure is a Python import problem or a FastAPI problem

## Verification commands

### Health check

```bash
curl http://127.0.0.1:8000/health
```

Expected response:

```json
{"status":"ok"}
```

## Self-check before Phase 3

- Can you recreate the setup from scratch in a clean shell?
- Does `/health` always return expected JSON?
- Can you explain what `app.main:app` means?
- Can you explain the difference between FastAPI and Uvicorn?

## Read now

- FastAPI first steps: https://fastapi.tiangolo.com/tutorial/first-steps/
- Uvicorn settings: https://www.uvicorn.org/settings/
- Python virtual environments: https://docs.python.org/3/library/venv.html
