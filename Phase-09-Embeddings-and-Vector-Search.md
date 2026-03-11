# Phase 09 Tutorial: Embeddings and Vector Search

Goal: add embeddings and vector retrieval so the system can search by semantic similarity as well as keywords.

## Before you start

- Phase 08 complete
- Postgres already working locally
- stories and chunks already stored persistently

## Tools, libraries, and services required

Required:
- `pgvector`
- one embedding source

Good beginner default if you are already using OpenAI:
- embedding model such as `text-embedding-3-small`

## Concepts first

### What is an embedding?

An embedding is a vector representation of text meaning.

### What is vector search?

Vector search compares the embedding of a query to the embeddings of stored chunks.

### Why should chunk embeddings be batch work?

Because document embeddings usually change much less often than user questions.

Good rule:
- chunk embeddings: generate in a script or ingestion job
- query embedding: generate per search request

## What you are learning

- the difference between generation models and embedding models
- pgvector storage and similarity search
- keyword versus vector retrieval tradeoffs

## Step-by-step

1. Enable the `vector` extension in Postgres.
2. Add a vector column for chunk embeddings.
3. Create an embedding ingestion script for stored chunks.
4. Pick one embedding model and configure it clearly.
5. Generate and store embeddings for the existing chunk set.
6. Add vector retrieval mode to the application.
7. Compare results for the same query using:
   - keyword retrieval
   - vector retrieval

## Verification

- embeddings are stored in Postgres
- semantic queries work even when exact keywords differ
- you can show at least one example where vector search improves retrieval

## Common mistakes

- regenerating every chunk embedding on every request
- confusing chat-model configuration with embedding-model configuration
- assuming vector retrieval is always better without comparison data

## Done when

- vector retrieval works locally
- keyword and vector retrieval can be compared side by side
- embedding generation is separate from the request handler

## Read now

- pgvector docs: https://github.com/pgvector/pgvector
- OpenAI embeddings guide: https://platform.openai.com/docs/guides/embeddings
- Sentence Transformers docs: https://www.sbert.net/

## Next phase

Move to [Phase 10 Tutorial: Evaluation](Phase-10-Evaluation).
