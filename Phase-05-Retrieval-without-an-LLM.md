# Phase 05 Tutorial: Retrieval without an LLM

Goal: build chunking and `POST /search` so retrieval can be debugged independently from generation.

## Before you start

- Phase 04 complete
- at least one ingested story with enough text to split into multiple chunks

## Tools, libraries, and services required

- FastAPI
- in-memory chunk storage
- no external service or account required

## Concepts first

### What is a chunk?

A chunk is a smaller piece of a larger document that can be retrieved independently.

### Why do chunk IDs matter?

Because later answers need citations. Stable chunk IDs give you traceable support.

A good first format is:
- `story_id:chunk_index`

### Why build retrieval before model calls?

Because if `POST /search` is wrong, `POST /ask` will also be wrong. You need to isolate failures.

## What you are learning

- chunking as a preprocessing step
- lexical retrieval fundamentals
- how citations start before any LLM is involved

## Step-by-step

1. Define a chunk shape with fields such as:
   - `chunk_id`
   - `story_id`
   - `chunk_index`
   - `text`
2. Implement a simple fixed-size chunker.
3. Generate chunks whenever a story is ingested, or add a separate chunking step if that is easier to debug.
4. Create request and response schemas for `POST /search`.
5. Implement lexical retrieval first using simple word overlap or another transparent scoring method.
6. Return the top results with chunk IDs and text.
7. Add a score field if it helps you reason about ranking.

## Verification

Test search:

```bash
curl -X POST http://127.0.0.1:8000/search \
  -H "Content-Type: application/json" \
  -d '{"query": "Innsmouth", "top_k": 3}'
```

You want to see:
- relevant chunk text
- stable chunk IDs
- ranking that is explainable

## Common mistakes

- jumping to embeddings before lexical retrieval works
- changing chunk strategy and retrieval logic at the same time
- returning only answer-like text instead of actual retrieved chunks

## Done when

- `POST /search` works without any model call
- you can explain why a chunk was returned
- each result has a stable citation ID

## Read now

- Okapi BM25 overview: https://en.wikipedia.org/wiki/Okapi_BM25
- RAG paper: https://arxiv.org/abs/2005.11401

## Next phase

Move to [Phase 06 Tutorial: Secrets and Hosted Model Setup](Phase-06-Secrets-and-Hosted-Model-Setup).
