# Expanded Learning Path

This page is the teaching-first version of the project plan.

It is more granular than the public roadmap because the goal here is learning, not just milestone tracking.

## Why this exists

The original `A-F` structure is useful for project planning, but some of those steps are too large for a beginner.

In particular:
- going from CRUD API work to retrieval plus LLM integration is a big jump
- adding persistence, embeddings, and vector search is another big jump

So this page breaks the project into smaller learning phases.

## The expanded path

### Phase 0: Python and environment basics

Learn:
- virtual environments
- installing packages
- how to run Python code locally
- what `requirements.txt` is for

Build:
- `.venv`
- reproducible dependency install

Maps to:
- before Milestone A

### Phase 1: FastAPI startup basics

Learn:
- what FastAPI is
- what Uvicorn is
- what a route is
- what `app.main:app` means

Build:
- `GET /health`

Maps to:
- Milestone A

### Phase 2: Request/response thinking

Learn:
- JSON request bodies
- path parameters
- status codes
- Pydantic schemas as DTOs

Build:
- `POST /stories`
- `GET /stories`
- `GET /stories/{id}`

Maps to:
- first half of Milestone B

### Phase 3: Ingestion and local data handling

Learn:
- how local text becomes application data
- why in-memory storage is okay at first
- why persistence can wait

Build:
- story ingestion flow
- in-memory story store
- clear validation behavior

Maps to:
- second half of Milestone B

### Phase 4: Retrieval without any LLM

Learn:
- chunking
- chunk IDs
- keyword retrieval
- why retrieval should be debugged separately

Build:
- chunk structure
- chunking function
- `POST /search`

Maps to:
- first half of Milestone C

### Phase 5: Secrets and hosted model setup

Learn:
- `.env`
- API keys
- why secrets must not be hardcoded
- generation model versus embedding model

Build:
- local secret handling
- OpenAI or another provider config

Maps to:
- middle of Milestone C

### Phase 6: First grounded answer

Learn:
- prompt construction
- grounding
- refusal behavior
- answer plus citations

Build:
- `POST /ask`
- strict context-based prompting
- "I don't know" behavior

Maps to:
- second half of Milestone C

### Phase 7: Persistence

Learn:
- why in-memory data disappears
- what Postgres gives you
- why storage should come before vector retrieval

Build:
- Docker Compose
- Postgres integration
- stories/chunks stored in DB

Maps to:
- first half of Milestone D

### Phase 8: Embeddings and vector search

Learn:
- embeddings
- vector similarity
- batch ingestion of embeddings
- keyword versus vector tradeoffs

Build:
- embedding ingestion script
- vector retrieval

Maps to:
- second half of Milestone D

### Phase 9: Evaluation

Learn:
- eval datasets
- retrieval metrics
- answer metrics
- baselines

Build:
- eval question file
- retrieval eval
- full answer eval

Maps to:
- first half of Milestone E

### Phase 10: Traces and observability

Learn:
- request IDs
- traces
- debugging retrieval versus generation

Build:
- trace storage
- trace inspection

Maps to:
- second half of Milestone E

### Phase 11: Demo and product behavior

Learn:
- uncertainty UX
- citation presentation
- explainability
- how to make a backend project shareable

Build:
- small demo UI
- README polish
- reuse guide for other document sets

Maps to:
- Milestone F

## Recommended order if learning is the priority

Use this order:
1. Phase 0
2. Phase 1
3. Phase 2
4. Phase 3
5. Phase 4
6. Phase 5
7. Phase 6
8. Phase 7
9. Phase 8
10. Phase 9
11. Phase 10
12. Phase 11

## Recommended order if shipping the project is the priority

Use the original milestone groups:
- A
- B
- C
- D
- E
- F

## Best interpretation for this wiki

Use:
- the expanded phases to learn
- the `A-F` milestones to track the project

That combination gives you smoother learning without losing the higher-level structure.
