# Milestone C Tutorial (Retrieval MVP)

Goal: ship the first grounded answer flow with citations and refusal behavior.

## What you are learning

- chunking and citation discipline
- lexical retrieval fundamentals
- grounded prompting and uncertainty handling

## Core principles

- Every answer should be traceable to retrieved text.
- "I don't know" is a quality behavior, not failure.
- Keep first retrieval simple; tune later.

## Step-by-step

1. Chunk stories (start fixed size, then iterate).
2. Assign stable chunk IDs (`story_id:chunk_index`).
3. Build lexical retrieval endpoint (`POST /search`).
4. Build `POST /ask`:
   - retrieve context
   - pass context to model
   - return `answer` + `citations`
5. Add refusal when support is weak or missing.

## Why this matters

This is where your project becomes grounded QA instead of plain text generation.

## Common mistakes

- Returning answers without citations
- Letting model answer unsupported questions confidently
- Over-optimizing chunk strategy too early

## Self-check before Milestone D

- Can you inspect exactly which chunks supported an answer?
- Do unsupported queries refuse appropriately?
- Can you reproduce the same answer context twice?

## Read now

- BM25 overview: https://en.wikipedia.org/wiki/Okapi_BM25
- RAG paper: https://arxiv.org/abs/2005.11401
