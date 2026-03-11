# Milestone B Tutorial (First Usable API)

Goal: build a clean in-memory story API before introducing database complexity.

This tutorial covers:
- Phase 2: Request and response thinking
- Phase 3: Ingestion and local data handling

## You need before starting

- Milestone A complete
- a running FastAPI app
- one or two sample text snippets or `.txt` files

## Concepts first

- Your request schema is the write DTO.
- Your response schema is the read DTO.
- In-memory storage is temporary by design and that is acceptable here.
- This milestone is about API design, not persistence.

### What is a schema here?

In this project, a schema is a Pydantic model used for:
- validating input
- shaping output
- making the API contract explicit

### Why separate request and response models?

Even if the fields look similar today, they serve different jobs.

Example:
- request model: what the client is allowed to send
- response model: what the server returns after adding fields like `id` and `created_at`

### Why in-memory first?

Because persistence is not the lesson yet.

If you mix:
- API design
- validation
- routing
- database setup

you will create too many failure sources at once.

## What you are learning

- API contract design (input vs output models)
- endpoint behavior and status-code correctness
- practical validation and error handling

## Core principles

- Separate write models from read models.
- Return predictable errors (`400`, `404`, `422`).
- Keep persistence in-memory until contract is stable.

## Step-by-step

1. Confirm `GET /health` still works before you edit more code.
2. Create models (`StoryCreate`, `Story`).
3. Add in-memory store (`dict[str, Story]`).
4. Implement `POST /stories`:
   - validate text
   - generate ID
   - set `created_at`
   - return `201`
5. Implement `GET /stories`.
6. Implement `GET /stories/{id}` with `404` if missing.
7. Validate behavior in Swagger (`/docs`) or Bruno.

## Concrete route behavior to aim for

### `POST /stories`
- input:
  - `title`
  - optional `author`
  - optional `source_url`
  - `text`
- output:
  - generated `id`
  - stored story fields
  - `created_at`

### `GET /stories`
- returns a list
- returns `[]` when there are no stories

### `GET /stories/{id}`
- returns one story when found
- returns `404` when missing

## Suggested implementation order

### Step B1: Schemas
Use separate request and response schemas even if fields overlap.

### Step B2: Store
Use one module-level dictionary keyed by story ID.

### Step B3: Create route
Get `POST /stories` working before the read routes.

### Step B4: Read routes
Add `GET /stories` and `GET /stories/{id}` once creation works.

### Step B5: Error behavior
Only after happy-path success, clean up the `400`, `404`, and `422` cases.

## Python and FastAPI concepts used here

### Dictionary as temporary store

This is the first repository, even if it is very simple.

Example mental model:
- key = story ID
- value = story object

### Function annotations

FastAPI uses Python type hints heavily.

That means route signatures are not just documentation. They help:
- request validation
- editor support
- generated API docs

### Status codes

Use them intentionally:
- `201` means a new resource was created
- `404` means the resource does not exist
- `422` means the request body shape is invalid
- `400` means the body shape is valid but the content breaks a business rule

## Why this matters

Most backend issues later come from unclear contracts, not from missing infrastructure. This milestone locks API behavior first.

## Common mistakes

- Using one model for both request and response
- Returning `200` for everything
- Mixing DB concerns into basic API milestone
- Treating `422` and `400` as the same thing

## Expected response rules

- malformed body -> `422`
- business validation fail (e.g. empty text) -> `400`
- missing story ID -> `404`
- successful create -> `201`

## Verification commands

### Create a story

```bash
curl -X POST http://127.0.0.1:8000/stories \
  -H "Content-Type: application/json" \
  -d '{
    "title": "The Call of Cthulhu",
    "author": "H. P. Lovecraft",
    "text": "The most merciful thing in the world..."
  }'
```

### List stories

```bash
curl http://127.0.0.1:8000/stories
```

### Get one story

```bash
curl http://127.0.0.1:8000/stories/YOUR_STORY_ID
```

## Checkpoints against this codebase

- Story routes belong in `app/api/routes/stories.py`
- Pydantic models currently live in `app/models/story.py`
- `app/main.py` should stay focused on app setup and router wiring

## Self-check before Milestone C

- Can you ingest and retrieve a story end-to-end?
- Are errors clear and intentional?
- Can you explain why each status code is used?

## Read now

- Request bodies/models: https://fastapi.tiangolo.com/tutorial/body/
- Path params: https://fastapi.tiangolo.com/tutorial/path-params/
- Error handling: https://fastapi.tiangolo.com/tutorial/handling-errors/
- Response model: https://fastapi.tiangolo.com/tutorial/response-model/
- Pydantic models: https://docs.pydantic.dev/latest/concepts/models/
