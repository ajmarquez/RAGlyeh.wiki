# Expanded Learning Path

This page is the teaching-first version of the project plan.

It is more granular than the public roadmap because the goal here is learning, not just roadmap tracking.

## Why this exists

The public roadmap is useful for pacing, but the actual learning work is smoother when you break the project into smaller phases.

The steep transitions are real:
- going from a basic CRUD API to retrieval is a jump
- going from retrieval to model integration is another jump
- going from in-memory data to Postgres plus vectors is another jump

So this wiki uses 12 numbered phases and gives each phase its own working page.

## The expanded path

### Phase 01: Python and environment basics

Learn:
- virtual environments
- package installation
- reproducible dependencies
- basic project layout

Build:
- `.venv`
- `requirements.txt`
- `.gitignore`
- root folders for `app/`, `data/`, and `scripts/`

### Phase 02: FastAPI startup basics

Learn:
- what FastAPI is
- what Uvicorn is
- what `app.main:app` means
- what a route is

Build:
- `GET /health`
- local server startup with reload
- first check through `curl` or `/docs`

### Phase 03: Request and response thinking

Learn:
- request DTOs versus response DTOs
- FastAPI validation via type hints and Pydantic
- when to use `200`, `201`, and `422`

Build:
- story schemas
- in-memory store
- `POST /stories`
- `GET /stories`

### Phase 04: Ingestion and local data handling

Learn:
- how local text files become application data
- when to use `400` versus `404`
- why in-memory storage is still acceptable here

Build:
- local file ingestion
- `GET /stories/{id}`
- explicit validation and error handling

### Phase 05: Retrieval without an LLM

Learn:
- chunking
- stable chunk IDs
- lexical retrieval
- why retrieval should be debugged before generation

Build:
- chunk structure
- chunking function
- `POST /search`

### Phase 06: Secrets and hosted model setup

Learn:
- `.env`
- API key handling
- model configuration
- generation models versus embedding models

Build:
- local configuration layer
- OpenAI or alternative provider setup
- isolated model connectivity test

### Phase 07: First grounded answer

Learn:
- prompt construction
- grounding
- citations
- refusal behavior

Build:
- `POST /ask`
- answer plus citations
- explicit “I don’t know” behavior

### Phase 08: Persistence

Learn:
- why in-memory data disappears
- what Postgres gives you
- repository boundaries
- why persistence should come before vector retrieval

Build:
- Docker Compose for Postgres
- stories and chunks in the database
- retrieval backed by persistent data

### Phase 09: Embeddings and vector search

Learn:
- embeddings
- vector similarity
- batch ingestion versus request-time work
- keyword versus vector tradeoffs

Build:
- embedding ingestion script
- pgvector storage
- vector retrieval mode

### Phase 10: Evaluation

Learn:
- eval datasets
- retrieval metrics
- answer checks
- baselines before tuning

Build:
- `eval_questions.json`
- retrieval eval script
- full answer eval script
- first baseline report

### Phase 11: Traces and observability

Learn:
- request IDs
- structured logging
- traces versus metrics
- debugging retrieval versus generation

Build:
- request IDs
- trace records
- simple inspection flow for failed requests

### Phase 12: Demo and product behavior

Learn:
- uncertainty UX
- citation presentation
- failure handling
- how to make a backend project demoable and reusable

Build:
- small demo UI
- README polish
- architecture notes
- reuse notes for other document sets

## Recommended order if learning is the priority

Use the numbered order exactly:
1. Phase 01
2. Phase 02
3. Phase 03
4. Phase 04
5. Phase 05
6. Phase 06
7. Phase 07
8. Phase 08
9. Phase 09
10. Phase 10
11. Phase 11
12. Phase 12

## Working method

For each phase:
1. Read the phase page.
2. Implement only that phase’s scope.
3. Run the verification steps.
4. Stop and explain the system back to yourself.
5. Move on only when the phase is clear and stable.
