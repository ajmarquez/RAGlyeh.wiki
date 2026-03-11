# Phase Execution Guide

Use this guide to know which phase group you are in and which tutorial page should be your main working document.

## Session loop (use every time)

1. Pick your current phase group.
2. Open that phase group's tutorial page.
3. Use the tutorial page as your main working document.
4. Only open extra docs when the tutorial tells you to.
5. Implement one small vertical slice.
6. Verify behavior locally.
7. Mark it done.

If blocked for more than 45-60 minutes, use that milestone's fallback and keep momentum.

---

## Before you start

### Core tools used across the project
- Python
- `.venv`
- FastAPI
- Uvicorn
- Git
- `curl` or Bruno for local endpoint testing

### Foundational pages to read once
- [RAG Mechanics by Phase](RAG-Mechanics-by-Milestone)
- [Secrets and Configuration](Secrets-and-Configuration)

Read [OpenAI Setup and API Basics](OpenAI-Setup-and-API-Basics) before building `POST /ask`.

### Tools you do not need on day one
- Docker
- Postgres
- pgvector
- embeddings
- an LLM API key

These are introduced later on purpose. Do not front-load them.

---

## Phases 1-2 - Foundations

### Focus now
Get a stable FastAPI baseline with reproducible setup.
Main working doc: [Phases 1-2 Tutorial: FastAPI Foundations](Milestone-A-FastAPI-Foundations-Tutorial)

### You need before starting
- Python installed
- terminal access
- `.venv`
- `requirements.txt`

### Concepts first
- FastAPI is the web framework.
- Uvicorn runs the app locally.
- `uvicorn app.main:app --reload` means "import `app` from `app.main` and auto-restart on file changes."
- A route is a function exposed over HTTP.
- JSON is the data format your API sends and receives.

### Next actions
1. Create `.venv`, install dependencies, freeze `requirements.txt`.
2. Implement `GET /health` -> `{ "status": "ok" }`.
3. Run with hot reload: `uvicorn app.main:app --reload`.
4. Ensure structure exists: `app/`, `scripts/`, `data/`.

### Verification
- Service boots cleanly.
- `/health` returns expected JSON.
- Setup is reproducible from scratch.

### Done when
- Service boots cleanly.
- `/health` returns expected JSON.
- Setup is reproducible from scratch.

### Read now
- FastAPI first steps: https://fastapi.tiangolo.com/tutorial/first-steps/
- Uvicorn settings: https://www.uvicorn.org/settings/

### Fallback
Keep only one endpoint and one dependency set working first.

---

## Phases 3-4 - First Usable API

### Focus now
Make ingestion and story retrieval usable before database complexity.
Main working doc: [Phases 3-4 Tutorial: First Usable API](Milestone-B-FastAPI-Tutorial)

### You need before starting
- Phases 1-2 complete
- one or two local `.txt` files or pasted text samples
- in-memory storage only

### Concepts first
- Pydantic models act as your API DTOs.
- `POST` creates data and `GET` reads data.
- `404` is for missing resources.
- `422` is FastAPI/Pydantic request-shape validation.
- `400` is for business-rule failures such as empty story text.
- In-memory storage disappears when the process restarts, and that is fine here.

### Next actions
1. Define separate input/output models (`StoryCreate`, `Story`).
2. Build an in-memory story store (no database).
3. Implement `POST /stories` with ID generation and `created_at`.
4. Implement `GET /stories` and `GET /stories/{id}`.
5. Add explicit 404 and validation responses (`400/404/422`).

### Verification
- You can create a story and receive `201`.
- `GET /stories` returns a list.
- `GET /stories/{id}` returns the created story.
- Bad input returns `400`, `404`, or `422` intentionally.

### Done when
- You can ingest a text file and fetch it back through the API.
- Bad input returns clear errors.
- You can explain why each failure uses `400`, `404`, or `422`.

### Read now
- Request bodies/models: https://fastapi.tiangolo.com/tutorial/body/
- Path params: https://fastapi.tiangolo.com/tutorial/path-params/
- Error handling: https://fastapi.tiangolo.com/tutorial/handling-errors/
- Response model: https://fastapi.tiangolo.com/tutorial/response-model/

### Fallback
Stay in-memory. Do not add DB yet.

---

## Phases 5-7 - Retrieval MVP

### Focus now
Ship first grounded `POST /ask` with citations and refusal behavior.
Main working doc: [Phases 5-7 Tutorial: Retrieval MVP](Milestone-C-Retrieval-MVP-Tutorial)

### Why this milestone is a bigger jump
This phase group combines:
- chunking
- retrieval
- model integration
- grounded answer behavior

That is a real step up from CRUD. The right way to handle it is to build it in smaller slices, not to rush all parts at once.

### You need before starting
- Phases 3-4 complete
- at least one real story already ingested
- enough text to produce multiple chunks
- a decision about your first LLM provider

### Tools and accounts required
- `POST /search`: no external account required
- `POST /ask`: requires an LLM connection
- good first options:
  - OpenAI API key
  - Anthropic API key
  - local Ollama install with a pulled model

### Concepts first
- Chunking breaks long text into retrievable units.
- Retrieval finds candidate chunks for a question.
- Grounding means the answer should come from retrieved text, not general model memory.
- Citations are stable chunk IDs proving where the answer came from.
- Refusal is a feature, not a bug, when context is weak.
- `POST /search` and `POST /ask` should be thought of as separate learning steps.

### Next actions
1. Chunk stories and assign stable chunk IDs (`story_id:chunk_index`).
2. Implement keyword or lexical retrieval (`POST /search`).
3. Implement `POST /ask` using retrieved context.
4. Return `{ answer, citations }`.
5. Enforce "I don't know" when support is insufficient.

### Verification
- `POST /search` returns sensible chunks without using any LLM.
- `POST /ask` returns an answer with citations for supported questions.
- Unsupported questions refuse or show uncertainty.

### Done when
- Answers include citations.
- Unsupported questions refuse or show uncertainty.

### Read now
- BM25 overview: https://en.wikipedia.org/wiki/Okapi_BM25
- RAG paper: https://arxiv.org/abs/2005.11401

### Fallback
Use fixed-size chunks first; tune later.

---

## Phases 8-9 - Persistence + Vector Search

### Focus now
Move from in-memory retrieval to persistent storage and vector search.
Main working doc: [Phases 8-9 Tutorial: Persistence and Vector Search](Milestone-D-Hybrid-Retrieval-and-Reranking-Tutorial)

### You need before starting
- Phases 5-7 complete
- Docker installed
- an embeddings source, hosted or local

### Concepts first
- Postgres gives you persistence.
- pgvector lets Postgres store and compare embeddings.
- Vector retrieval finds semantically similar chunks instead of relying only on keywords.
- Embeddings are numeric representations of text meaning.

### Next actions
1. Add Postgres in Docker Compose.
2. Persist stories and chunks.
3. Enable pgvector and store embeddings.
4. Implement vector retrieval.
5. Compare keyword vs vector retrieval on the same questions.

### Verification
- Stories and chunks survive app restarts.
- Vector retrieval works for at least a few semantic queries.
- You can compare keyword vs vector results side by side.

### Done when
- Vector retrieval works and can be compared against keyword retrieval.

### Read now
- PostgreSQL docs: https://www.postgresql.org/docs/
- pgvector docs: https://github.com/pgvector/pgvector
- OpenAI embeddings guide: https://platform.openai.com/docs/guides/embeddings

### Fallback
Keep the schema simple. Persist only stories and chunks first, then add embeddings.

---

## Phases 10-11 - Evaluation + Tracing

### Focus now
Measure quality and system behavior with evidence.
Main working doc: [Phases 10-11 Tutorial: Evaluation and Tracing](Milestone-E-Evaluation-and-Observability-Tutorial)

### You need before starting
- Phases 8-9 complete
- a small stable question set
- the ability to run scripts locally

### Concepts first
- Retrieval quality and answer quality are different.
- A baseline report is necessary before tuning.
- Traces help you inspect why one answer happened.
- Evaluation is what prevents "it feels better" from replacing evidence.

### Next actions
1. Build an eval set.
2. Add retrieval eval metrics (`hit@k`, etc.).
3. Add full answer eval with citation-grounding checks.
4. Save baseline report before tuning.
5. Add request IDs and traces.
6. Add a trace inspection endpoint/view.

### Verification
- You can run an eval script and get a report.
- You can inspect one failed answer and see enough information to debug it.

### Done when
- You can explain regressions with metrics/traces.
- You can locate failures in retrieval, ranking, or generation.

### Read now
- RAGAs paper: https://arxiv.org/abs/2401.01313
- OpenTelemetry traces: https://opentelemetry.io/docs/concepts/signals/traces/
- Lost in the Middle: https://arxiv.org/abs/2307.03172

### Fallback
Start with 8-12 eval questions and expand later.

---

## Phase 12 - Demo + Product Behavior

### Focus now
Make the system trustworthy when retrieval is weak or questions are ambiguous.
Main working doc: [Phase 12 Tutorial: Demo and Product Behavior](Milestone-F-Product-Behavior-and-Demo-Tutorial)

### You need before starting
- Phases 10-11 complete
- one UI choice: Gradio or Streamlit

### Concepts first
- A demo should make answers easy to inspect.
- Citations and uncertainty handling are part of the product.
- Optional provider switching should stay optional.
- The user experience is part of system quality.

### Next actions
1. Build minimal demo UI connected to `POST /ask`.
2. Show answer plus citations clearly.
3. Optionally add provider switching.
4. Polish README quickstart + architecture notes.
5. Explain how to reuse the system with another document set.

### Verification
- Someone can run the demo locally without reading much code.
- The demo makes answers and citations easy to inspect.

### Done when
- A small demo UI makes the project easy to show to others.

### Read now
- Gradio docs: https://www.gradio.app/docs
- Streamlit docs: https://docs.streamlit.io/
- Grounded agent behavior: https://www.anthropic.com/engineering/building-effective-agents

### Fallback
Keep one provider and one UI path until the demo is solid.

---

## Prioritization rule (when unsure what to do next)

1. Improve grounding correctness first.
2. Improve retrieval quality second.
3. Improve observability/latency visibility third.
4. Improve UX polish last.

Choose tasks that improve measurable grounding before adding features.
