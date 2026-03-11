# Phase 08 Tutorial: Persistence

Goal: move stories and chunks from in-memory storage into Postgres so data survives restarts.

## Before you start

- Phase 07 complete
- Docker installed
- retrieval flow working in memory

## Tools, libraries, and services required

Required:
- Docker Compose
- Postgres
- a PostgreSQL driver such as `psycopg`

Choose one data-access style and stay consistent:
- recommended common path: SQLAlchemy 2.0 plus Alembic
- simpler lower-level path: `psycopg` plus SQL files or plain SQL helpers

Do not mix multiple persistence styles in the same small project unless you have a clear reason.

## Concepts first

### What is persistence?

Persistence means your data still exists after the app process stops.

### Why do this before vectors?

Because vector search still needs a stable place to store chunks and later embeddings.

### What is a repository boundary?

It is the part of the code that reads and writes data so routes do not need to know storage details.

## What you are learning

- Postgres as application storage
- repository boundaries
- how to replace in-memory state with persistent state

## Step-by-step

1. Add `docker-compose.yml` for Postgres.
2. Add `DATABASE_URL` to `.env` and `.env.example`.
3. Start the database locally.
4. Create tables for:
   - stories
   - chunks
5. Move story and chunk reads/writes behind a repository layer.
6. Switch the API to use the database-backed repository.
7. Restart the app and verify the data is still there.

## Verification

- creating a story stores it in Postgres
- retrieving a story still works after an app restart
- chunks are also persisted, not regenerated only in memory

## Common mistakes

- starting with embeddings before basic DB persistence works
- mixing route logic and SQL directly in many files
- changing retrieval behavior while also replacing the storage layer

## Done when

- stories and chunks survive restarts
- the API behavior remains the same from the client’s point of view
- you can explain where the repository boundary is in your code

## Read now

- PostgreSQL docs: https://www.postgresql.org/docs/
- Docker Compose docs: https://docs.docker.com/compose/
- SQLAlchemy 2.0 tutorial: https://docs.sqlalchemy.org/en/20/tutorial/
- psycopg docs: https://www.psycopg.org/psycopg3/docs/

## Next phase

Move to [Phase 09 Tutorial: Embeddings and Vector Search](Phase-09-Embeddings-and-Vector-Search).
