# Milestone A Tutorial (FastAPI Foundations)

Goal: build a reliable local baseline so every later milestone is easier.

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

## Why this matters

If setup is unstable now, every later bug will be harder to diagnose. Milestone A removes environment noise.

## Common mistakes

- Installing globally instead of `.venv`
- Adding many dependencies early
- Skipping `requirements.txt`

## Self-check before Milestone B

- Can you recreate the setup from scratch in a clean shell?
- Does `/health` always return expected JSON?
- Can you explain what `app.main:app` means?

## Read now

- FastAPI first steps: https://fastapi.tiangolo.com/tutorial/first-steps/
- Uvicorn settings: https://www.uvicorn.org/settings/
