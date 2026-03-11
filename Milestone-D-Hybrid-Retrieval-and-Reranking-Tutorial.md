# Milestone D Tutorial (Persistence + Vector Retrieval)

Goal: move from an in-memory prototype to persistent storage and semantic retrieval.

This tutorial covers:
- Phase 7: Persistence
- Phase 8: Embeddings and vector search

## You need before starting

- Milestone C complete
- Docker installed
- a working local Postgres setup through Docker Compose
- an embeddings source, hosted or local

## Required libraries, tools, or services

- Docker Compose
- Postgres
- pgvector
- one embeddings provider or local embedding runtime

If you use a hosted embeddings API, also review:
- [Secrets and Configuration](Secrets-and-Configuration)
- [OpenAI Setup and API Basics](OpenAI-Setup-and-API-Basics)

## Concepts first

### What is persistence?

Persistence means your data survives app restarts.

Without it:
- stories disappear when the process stops

With Postgres:
- stories and chunks can be reused across sessions

### What is an embedding?

An embedding is a numeric representation of text meaning.

You use embeddings so semantically similar text can be matched even when exact words differ.

### What is vector search?

Vector search compares the embedding of the question against stored chunk embeddings.

This is different from keyword retrieval:
- keyword retrieval matches words
- vector retrieval matches meaning approximately

### Why not start here?

Because this milestone adds:
- Docker
- Postgres
- pgvector
- embeddings

That is too much to mix into the first retrieval milestone.

## What you are learning

- persistence and schema evolution
- vector retrieval design
- embedding ingestion as a separate step from request handling

## Core principles

- Persistence should come before retrieval complexity.
- Embeddings are batch data, not per-request work.
- Keyword and vector retrieval should be compared, not assumed.

## Step-by-step

1. Add Postgres via Docker Compose.
2. Persist stories and chunks in database tables.
3. Add pgvector and embedding storage.
4. Build an embedding ingestion script.
5. Implement vector retrieval.
6. Compare keyword and vector retrieval on the same questions.

## Suggested implementation path

### Step D0: Postgres first
Get persistence working before embeddings.

### Step D1: Table design
Persist:
- stories
- chunks

Keep the first schema simple.

### Step D2: Embedding storage
Add the vector column only after stories/chunks are in the database.

### Step D3: Batch ingestion
Generate embeddings in a script, not inside the request path.

### Step D4: Vector retrieval
Only after embeddings are stored should the API begin using vector similarity.

### Step D5: Comparison
Compare the same questions using:
- keyword retrieval
- vector retrieval

That is how you learn what changed.

## Why this matters

This milestone teaches the transition from a learning prototype to a more realistic retrieval architecture.

## Common mistakes

- Trying to generate embeddings during every request
- Adding pgvector before Postgres persistence is stable
- Assuming vector retrieval is always better than keyword retrieval

## Verification targets

- Restarting the app does not lose stories/chunks.
- Embeddings can be generated for stored chunks.
- Vector retrieval returns useful results for at least some semantic questions.
- You can compare keyword and vector retrieval on the same examples.

## Related docs for this milestone

- [RAG Mechanics by Milestone](RAG-Mechanics-by-Milestone)
- [Secrets and Configuration](Secrets-and-Configuration)
- [OpenAI Setup and API Basics](OpenAI-Setup-and-API-Basics)

## Self-check before Milestone E

- Can you explain the difference between persistence and retrieval?
- Can you explain the difference between generation models and embedding models?
- Can you show one case where vector retrieval helps more than keyword retrieval?

## Read now

- PostgreSQL: https://www.postgresql.org/docs/
- pgvector: https://github.com/pgvector/pgvector
- OpenAI embeddings guide: https://platform.openai.com/docs/guides/embeddings
- Docker Compose docs: https://docs.docker.com/compose/
