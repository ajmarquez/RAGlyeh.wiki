# Phase 02 Tutorial: FastAPI Startup Basics

Goal: boot the application locally and expose the first endpoint.

## Before you start

- Phase 01 complete
- `.venv` activated
- `fastapi` and `uvicorn` installed

## Tools, libraries, and services required

- FastAPI
- Uvicorn
- no external service or account required

## Concepts first

### What is FastAPI?

FastAPI is the web framework that defines your API routes and request handling.

### What is Uvicorn?

Uvicorn is the server that runs the FastAPI app locally.

### What does `uvicorn app.main:app --reload` mean?

It means:
- import the Python module `app.main`
- find the variable named `app`
- run that application with auto-reload on file changes

### What is a route?

A route is a function exposed over HTTP, such as `GET /health`.

## What you are learning

- how a FastAPI app is created
- the difference between framework and server
- how local API verification works

## Step-by-step

1. Create `app/main.py`.
2. Add a minimal FastAPI app.
```python
from fastapi import FastAPI

app = FastAPI()


@app.get("/health")
def health() -> dict[str, str]:
    return {"status": "ok"}
```
3. Start the app locally.
```bash
uvicorn app.main:app --reload
```
4. Verify `GET /health` with `curl`.
```bash
curl http://127.0.0.1:8000/health
```
5. Open `http://127.0.0.1:8000/docs` and confirm Swagger is generated.

## Verification

Expected response:

```json
{"status":"ok"}
```

## Common mistakes

- placing the FastAPI app variable under another name while still running `app.main:app`
- running Uvicorn outside the virtual environment
- mixing app setup and business logic too early

## Done when

- the app boots without errors
- `/health` returns JSON consistently
- you can explain the difference between FastAPI and Uvicorn

## Read now

- FastAPI first steps: https://fastapi.tiangolo.com/tutorial/first-steps/
- Uvicorn settings: https://www.uvicorn.org/settings/

## Next phase

Move to [Phase 03 Tutorial: Request and Response Thinking](Phase-03-Request-and-Response-Thinking).
