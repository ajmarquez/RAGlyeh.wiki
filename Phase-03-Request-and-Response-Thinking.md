# Phase 03 Tutorial: Request and Response Thinking

Goal: define the API contract for stories and build the first create/list behavior in memory.

## Before you start

- Phase 02 complete
- `/health` running locally

## Tools, libraries, and services required

- FastAPI
- Pydantic models
- no external service or account required

## Concepts first

### What is a schema here?

In this project, a schema is a Pydantic model that acts as an API DTO.

It defines:
- what the client is allowed to send
- what the server promises to return
- what FastAPI can validate automatically

### Why separate request and response models?

Because they have different jobs.

Example:
- request model: what the caller sends
- response model: what the server returns after adding fields like `id` or `created_at`

### Why in-memory first?

Because this phase is about API behavior, not persistence.

## What you are learning

- request DTOs versus response DTOs
- FastAPI validation through type hints
- the difference between `200`, `201`, and `422`

## Step-by-step

1. Create story schemas such as:
   - `StoryCreate`
   - `Story`
2. Keep them in the current repo layout. If the repo already uses `app/models/story.py` for Pydantic, that is acceptable for now.
3. Add an in-memory store, for example a dictionary keyed by story ID.
4. Implement `POST /stories` using pasted text.
5. Return `201 Created` on success.
6. Implement `GET /stories` to return a list.
7. Keep `GET /stories/{id}` for the next phase.

## Suggested shape to aim for now

### Request
- `title`
- optional `author`
- optional `source_url`
- `text`

### Response
- `id`
- `title`
- optional `author`
- optional `source_url`
- `text`
- `created_at`

## Verification

Create one story:

```bash
curl -X POST http://127.0.0.1:8000/stories \
  -H "Content-Type: application/json" \
  -d '{
    "title": "The Call of Cthulhu",
    "author": "H. P. Lovecraft",
    "text": "The most merciful thing in the world..."
  }'
```

List stories:

```bash
curl http://127.0.0.1:8000/stories
```

## Common mistakes

- using one model for both input and output without thinking about contract boundaries
- returning `200` instead of `201` for create
- introducing database code before the API contract is stable

## Done when

- `POST /stories` creates a story in memory
- `GET /stories` returns a list
- you can explain why request and response models are separate

## Read now

- Request bodies/models: https://fastapi.tiangolo.com/tutorial/body/
- Response models: https://fastapi.tiangolo.com/tutorial/response-model/
- Pydantic models: https://docs.pydantic.dev/latest/concepts/models/

## Next phase

Move to [Phase 04 Tutorial: Ingestion and Local Data Handling](Phase-04-Ingestion-and-Local-Data-Handling).
