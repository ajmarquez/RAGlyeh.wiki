# Expanded Learning Path

This page is the teaching-first version of the project plan.

It is more granular than the public roadmap because the goal here is learning, not just milestone tracking.

## Why this exists

The older grouped structure was useful for project planning, but some of those steps were too large for a beginner.

In particular:
- going from CRUD API work to retrieval plus LLM integration is a big jump
- adding persistence, embeddings, and vector search is another big jump

So this page breaks the project into smaller learning phases.

## The expanded path

### Phase 1: Python and environment basics

Learn:
- virtual environments
- installing packages
- how to run Python code locally
- what `requirements.txt` is for

Build:
- `.venv`
- reproducible dependency install

### Phase 2: FastAPI startup basics

Learn:
- what FastAPI is
- what Uvicorn is
- what a route is
- what `app.main:app` means

Build:
- `GET /health`

### Phase 3: Request/response thinking

Learn:
- JSON request bodies
- path parameters
- status codes
- Pydantic schemas as DTOs

Build:
- `POST /stories`
- `GET /stories`
- `GET /stories/{id}`

### Phase 4: Ingestion and local data handling

Learn:
- how local text becomes application data
- why in-memory storage is okay at first
- why persistence can wait

Build:
- story ingestion flow
- in-memory story store
- clear validation behavior

### Phase 5: Retrieval without any LLM

Learn:
- chunking
- chunk IDs
- keyword retrieval
- why retrieval should be debugged separately

Build:
- chunk structure
- chunking function
- `POST /search`

### Phase 6: Secrets and hosted model setup

Learn:
- `.env`
- API keys
- why secrets must not be hardcoded
- generation model versus embedding model

Build:
- local secret handling
- OpenAI or another provider config

### Phase 7: First grounded answer

Learn:
- prompt construction
- grounding
- refusal behavior
- answer plus citations

Build:
- `POST /ask`
- strict context-based prompting
- "I don't know" behavior

### Phase 8: Persistence

Learn:
- why in-memory data disappears
- what Postgres gives you
- why storage should come before vector retrieval

Build:
- Docker Compose
- Postgres integration
- stories/chunks stored in DB

### Phase 9: Embeddings and vector search

Learn:
- embeddings
- vector similarity
- batch ingestion of embeddings
- keyword versus vector tradeoffs

Build:
- embedding ingestion script
- vector retrieval

### Phase 10: Evaluation

Learn:
- eval datasets
- retrieval metrics
- answer metrics
- baselines

Build:
- eval question file
- retrieval eval
- full answer eval

### Phase 11: Traces and observability

Learn:
- request IDs
- traces
- debugging retrieval versus generation

Build:
- trace storage
- trace inspection

### Phase 12: Demo and product behavior

Learn:
- uncertainty UX
- citation presentation
- explainability
- how to make a backend project shareable

Build:
- small demo UI
- README polish
- reuse guide for other document sets

## Recommended order if learning is the priority

Use this order:
1. Phase 1
2. Phase 2
3. Phase 3
4. Phase 4
5. Phase 5
6. Phase 6
7. Phase 7
8. Phase 8
9. Phase 9
10. Phase 10
11. Phase 11
12. Phase 12

## Phase groupings used by the tutorial pages

- Phases 1-2: FastAPI Foundations
- Phases 3-4: First Usable API
- Phases 5-7: Retrieval MVP
- Phases 8-9: Persistence and Vector Search
- Phases 10-11: Evaluation and Tracing
- Phase 12: Demo and Product Behavior
