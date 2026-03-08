# Milestone D Tutorial (Hybrid Retrieval + Reranking)

Goal: evolve retrieval from baseline to realistic pipeline behavior.

## What you are learning

- persistence and metadata modeling
- vector retrieval + hybrid retrieval design
- candidate retrieval versus reranking

## Core principles

- Lexical and semantic retrieval complement each other.
- Metadata is a first-class retrieval signal.
- First-pass retrieval is often noisy; reranking improves final context.

## Step-by-step

1. Add Postgres via Docker Compose.
2. Persist stories/chunks plus metadata:
   - `title`, `author`, `publication_year`, `source_url`
   - `entities`, `setting`, `motifs`
3. Add pgvector and embedding storage.
4. Implement vector retrieval.
5. Implement hybrid retrieval (keyword + vector candidate union/fusion).
6. Implement metadata-aware filtering.
7. Add reranking:
   - retrieve top N
   - rerank
   - keep top K for generation
8. Compare modes:
   - lexical vs vector vs hybrid
   - before vs after reranking

## Why this matters

This milestone teaches production retrieval tradeoffs, not demo-only behavior.

## Common mistakes

- Treating embeddings as the only retrieval strategy
- Ignoring metadata fields
- Passing too many low-quality chunks to generation

## Self-check before Milestone E

- Can you explain when lexical beats vector and vice versa?
- Do filters help debug failures quickly?
- Did reranking improve measurable retrieval quality?

## Read now

- PostgreSQL: https://www.postgresql.org/docs/
- pgvector: https://github.com/pgvector/pgvector
- Hybrid retrieval intro: https://www.pinecone.io/learn/hybrid-search-intro/
- Reranking intro: https://www.pinecone.io/learn/series/rag/rerankers/
