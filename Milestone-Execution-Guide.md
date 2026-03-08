# Milestone Execution Guide

Use this guide every work session to know exactly what to focus on next.

## Session loop (use every time)

1. Pick your current milestone.
2. Take the first unfinished action.
3. Read only the "Read now" links for that action.
4. Implement one small vertical slice.
5. Verify behavior locally.
6. Mark it done.

If blocked for more than 45-60 minutes, use that milestone's fallback and keep momentum.

---

## Milestone A - Foundations

### Focus now
Get a stable FastAPI baseline with reproducible setup.
First-time walkthrough: [Milestone A Tutorial](Milestone-A-FastAPI-Foundations-Tutorial)

### Next actions
1. Create `.venv`, install dependencies, freeze `requirements.txt`.
2. Implement `GET /health` -> `{ "status": "ok" }`.
3. Run with hot reload: `uvicorn app.main:app --reload`.
4. Ensure structure exists: `app/`, `scripts/`, `data/`.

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

## Milestone B - First Usable API

### Focus now
Make ingestion and story retrieval usable before database complexity.
If this is your first FastAPI project, follow: [Milestone B FastAPI Tutorial](Milestone-B-FastAPI-Tutorial)

### Next actions
1. Define separate input/output models (`StoryCreate`, `Story`).
2. Build an in-memory story store (no database).
3. Implement `POST /stories` with ID generation and `created_at`.
4. Implement `GET /stories` and `GET /stories/{id}`.
5. Add explicit 404 and validation responses (`400/404/422`).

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

## Milestone C - Retrieval MVP (Grounded)

### Focus now
Ship first grounded `POST /ask` with citations and refusal behavior.
First-time walkthrough: [Milestone C Tutorial](Milestone-C-Retrieval-MVP-Tutorial)

### Next actions
1. Chunk stories and assign stable chunk IDs (`story_id:chunk_index`).
2. Implement lexical/BM25-style retrieval (`POST /search`).
3. Implement `POST /ask` using retrieved context.
4. Return `{ answer, citations }`.
5. Enforce "I don't know" when support is insufficient.

### Done when
- Answers include citations.
- Unsupported questions refuse or show uncertainty.

### Read now
- BM25 overview: https://en.wikipedia.org/wiki/Okapi_BM25
- RAG paper: https://arxiv.org/abs/2005.11401

### Fallback
Use fixed-size chunks first; tune later.

---

## Milestone D - Persistence + Hybrid Retrieval + Reranking

### Focus now
Move to realistic retrieval behavior: lexical + vector + hybrid + reranking.
First-time walkthrough: [Milestone D Tutorial](Milestone-D-Hybrid-Retrieval-and-Reranking-Tutorial)

### Next actions
1. Add Postgres in Docker Compose.
2. Persist stories/chunks with metadata:
   - `title`, `author`, `publication_year`, `source_url`
   - `entities`, `setting`, `motifs`
3. Enable pgvector and store embeddings.
4. Implement vector retrieval.
5. Implement hybrid retrieval by combining keyword + vector candidate sets.
6. Add metadata-aware filtering.
7. Add reranking flow:
   - retrieve candidate set
   - rerank candidates
   - pass top reranked chunks to generation
8. Compare lexical vs vector vs hybrid, before and after reranking.

### Done when
- All retrieval modes run (`lexical`, `vector`, `hybrid`).
- Metadata filters help debugging/exact lookup.
- Reranking gives measurable improvement on some queries.

### Read now
- PostgreSQL docs: https://www.postgresql.org/docs/
- pgvector docs: https://github.com/pgvector/pgvector
- Hybrid retrieval intro: https://www.pinecone.io/learn/hybrid-search-intro/
- Reranking intro: https://www.pinecone.io/learn/series/rag/rerankers/

### Fallback
Start with simple hybrid score fusion (weighted lexical + vector).

---

## Milestone E - Evaluation + Observability

### Focus now
Measure quality and system behavior with evidence.
First-time walkthrough: [Milestone E Tutorial](Milestone-E-Evaluation-and-Observability-Tutorial)

### Next actions
1. Build eval set split by question type:
   - factual
   - comparative
   - interpretive
   - refusal/unsupported
2. Add retrieval eval metrics (`hit@k`, etc.).
3. Add full answer eval with citation-grounding checks.
4. Save baseline report before tuning.
5. Add request IDs and traces.
6. Log per-request ops metrics:
   - retrieval time
   - generation time
   - chunks retrieved
   - prompt tokens
   - completion tokens
   - refusal rate
7. Add a trace inspection endpoint/view.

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

## Milestone F - Product Behavior + Demo Polish

### Focus now
Make the system trustworthy when retrieval is weak or questions are ambiguous.
First-time walkthrough: [Milestone F Tutorial](Milestone-F-Product-Behavior-and-Demo-Tutorial)

### Next actions
1. Build minimal demo UI connected to `POST /ask`.
2. Improve citation UX so support is easy to verify.
3. Add weak-retrieval fallback behavior.
4. Handle ambiguity with clarification or explicit uncertainty.
5. Polish README quickstart + architecture notes.

### Done when
- Demo exposes uncertainty clearly.
- Citation support is easy to inspect.
- Failure behavior is graceful, not overconfident.

### Read now
- Gradio docs: https://www.gradio.app/docs
- Streamlit docs: https://docs.streamlit.io/
- Grounded agent behavior: https://www.anthropic.com/engineering/building-effective-agents

### Fallback
Keep one provider and one UI path until behavior is stable.

---

## Prioritization rule (when unsure what to do next)

1. Improve grounding correctness first.
2. Improve retrieval quality second.
3. Improve observability/latency visibility third.
4. Improve UX polish last.

Choose tasks that improve measurable grounding before adding features.
