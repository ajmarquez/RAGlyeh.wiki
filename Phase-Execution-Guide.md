# Phase Execution Guide

Use this guide to know what your current phase is, what it depends on, and which page should be open while you work.

## Session loop

1. Identify your current phase.
2. Open that phase page.
3. Implement one small vertical slice.
4. Verify it locally.
5. Only then continue.

If you are blocked for more than 45-60 minutes, reduce scope instead of adding more tools.

## Before you start the project

### Core tools used across the project
- Python
- `.venv`
- FastAPI
- Uvicorn
- Git
- `curl` or Bruno for endpoint testing

### Read once before coding
- [Expanded Learning Path](Expanded-Learning-Path)
- [RAG Mechanics by Phase](RAG-Mechanics-by-Phase)
- [Secrets and Configuration](Secrets-and-Configuration)

### Tools you do not need on day one
- Docker
- Postgres
- pgvector
- embeddings
- an LLM API key

These are introduced later on purpose.

## Phase map

### Phase 01 - Python and environment basics

Focus: reproducible local Python setup.
Main page: [Phase 01 Tutorial](Phase-01-Python-and-Environment-Basics)
External services required: none.

### Phase 02 - FastAPI startup basics

Focus: first running API endpoint.
Main page: [Phase 02 Tutorial](Phase-02-FastAPI-Startup-Basics)
External services required: none.

### Phase 03 - Request and response thinking

Focus: API contracts, schemas, and first create/list flows.
Main page: [Phase 03 Tutorial](Phase-03-Request-and-Response-Thinking)
External services required: none.

### Phase 04 - Ingestion and local data handling

Focus: reading local text, retrieving by ID, and intentional errors.
Main page: [Phase 04 Tutorial](Phase-04-Ingestion-and-Local-Data-Handling)
External services required: none.

### Phase 05 - Retrieval without an LLM

Focus: chunking and `POST /search` without model calls.
Main page: [Phase 05 Tutorial](Phase-05-Retrieval-without-an-LLM)
External services required: none.

### Phase 06 - Secrets and hosted model setup

Focus: `.env`, API keys, config, and isolated provider connectivity.
Main page: [Phase 06 Tutorial](Phase-06-Secrets-and-Hosted-Model-Setup)
External services required: one model provider or a local model runtime.
Reference pages: [Secrets and Configuration](Secrets-and-Configuration), [OpenAI Setup and API Basics](OpenAI-Setup-and-API-Basics)

### Phase 07 - First grounded answer

Focus: `POST /ask` with context, citations, and refusal behavior.
Main page: [Phase 07 Tutorial](Phase-07-First-Grounded-Answer)
External services required: same provider or local model runtime from Phase 06.

### Phase 08 - Persistence

Focus: Postgres and data surviving restarts.
Main page: [Phase 08 Tutorial](Phase-08-Persistence)
External services required: Docker, Postgres.

### Phase 09 - Embeddings and vector search

Focus: embedding storage and semantic retrieval.
Main page: [Phase 09 Tutorial](Phase-09-Embeddings-and-Vector-Search)
External services required: pgvector and one embedding source.

### Phase 10 - Evaluation

Focus: measurable quality with repeatable datasets and reports.
Main page: [Phase 10 Tutorial](Phase-10-Evaluation)
External services required: none for the first version.

### Phase 11 - Traces and observability

Focus: request IDs, structured logs, and trace inspection.
Main page: [Phase 11 Tutorial](Phase-11-Traces-and-Observability)
External services required: none for the first version.

### Phase 12 - Demo and product behavior

Focus: shareable UI, uncertainty UX, and reuse guidance.
Main page: [Phase 12 Tutorial](Phase-12-Demo-and-Product-Behavior)
External services required: one UI tool such as Gradio or Streamlit.

## Prioritization rule when unsure what to do next

1. Make behavior correct.
2. Make it inspectable.
3. Make it persistent.
4. Make it polished.

Correctness before convenience.
