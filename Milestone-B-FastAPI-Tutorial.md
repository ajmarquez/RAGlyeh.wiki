# Milestone B FastAPI Tutorial (First Time)

This is a hands-on tutorial for Milestone B.
Goal: have a usable in-memory Story API before adding any database.

## What you will finish

- `POST /stories`
- `GET /stories`
- `GET /stories/{id}`
- clear 404 + validation behavior

## Step 1: Create data models

Create a small models module (for example `app/models/story.py`).

Use two models:

- `StoryCreate` (input from client)
  - `title: str`
  - `author: str | None = None`
  - `source_url: str | None = None`
  - `text: str`
- `Story` (output from API)
  - `id: str`
  - `title: str`
  - `author: str | None`
  - `source_url: str | None`
  - `text: str`
  - `created_at: datetime`

Why two models: input and output evolve differently; this keeps contracts clean.

## Step 2: Add in-memory storage

Keep a simple dictionary while learning:

- key: `story_id`
- value: `Story`

Example shape:

```python
stories: dict[str, Story] = {}
```

Do not add Postgres yet.

## Step 3: Implement `POST /stories`

Behavior:

1. Accept `StoryCreate` body.
2. Validate text is not empty/whitespace.
3. Generate `id` (UUID recommended).
4. Set `created_at`.
5. Save to in-memory store.
6. Return full `Story` with HTTP 201.

Validation rule to add now:

- if `text.strip()` is empty -> return HTTP 400 with clear detail.

## Step 4: Implement `GET /stories`

Behavior:

- Return list of all saved stories.
- Keep order simple (in insertion order is fine for now).

## Step 5: Implement `GET /stories/{id}`

Behavior:

- If story exists, return it.
- If story does not exist, return HTTP 404 with detail `"Story not found"`.

## Step 6: Verify manually in Swagger UI

1. Run server:

```bash
uvicorn app.main:app --reload
```

2. Open docs: `http://127.0.0.1:8000/docs`
3. Test in order:
   - `POST /stories`
   - `GET /stories`
   - `GET /stories/{id}` with real ID
   - `GET /stories/{id}` with fake ID

## Step 7: Expected responses

- Missing required field in body -> HTTP 422 (FastAPI/Pydantic)
- Empty text (your custom rule) -> HTTP 400
- Unknown story ID -> HTTP 404
- Success create -> HTTP 201

## Example request body for `POST /stories`

```json
{
  "title": "Dagon",
  "author": "H. P. Lovecraft",
  "source_url": "https://www.hplovecraft.com/writings/texts/fiction/d.aspx",
  "text": "I am writing this under an appreciable mental strain..."
}
```

## Milestone B done checklist

- You can ingest one story and fetch it through both GET endpoints.
- 404 is clear and intentional.
- Validation errors are understandable.
- Everything runs in-memory only.

## Read while implementing

- Request bodies/models: https://fastapi.tiangolo.com/tutorial/body/
- Path params: https://fastapi.tiangolo.com/tutorial/path-params/
- Error handling: https://fastapi.tiangolo.com/tutorial/handling-errors/
- Response model: https://fastapi.tiangolo.com/tutorial/response-model/
