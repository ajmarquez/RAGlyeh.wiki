# Phase 04 Tutorial: Ingestion and Local Data Handling

Goal: finish the usable story API by handling local text input, retrieval by ID, and intentional error behavior.

## Before you start

- Phase 03 complete
- `POST /stories` and `GET /stories` working
- one or two local `.txt` files available

## Tools, libraries, and services required

- Python `pathlib`
- FastAPI `HTTPException`
- no external service or account required

## Concepts first

### What is ingestion here?

Ingestion means taking raw local text and turning it into application data your API can store and later retrieve.

### What is the difference between `400`, `404`, and `422`?

- `422`: the JSON body shape is invalid for the schema
- `400`: the JSON shape is valid, but the content breaks a business rule
- `404`: the requested resource does not exist

### Why is in-memory storage still acceptable?

Because the lesson here is still API design and behavior. Data loss on restart is acceptable until Phase 08.

## What you are learning

- local file ingestion
- intentional error handling
- endpoint behavior for single-resource lookup

## Step-by-step

1. Extend `POST /stories` so it can accept either direct `text` or a local `source_path`.
2. Decide and document the rule when both are provided.
3. Use `Path(source_path).read_text(encoding="utf-8")` for local files.
4. Add `GET /stories/{id}`.
5. Return `404` when a story ID does not exist.
6. Return `400` when a local file is missing, unreadable, or the story content is empty.
7. Keep error messages explicit and short.

## Verification

Read one story from a file:

```bash
curl -X POST http://127.0.0.1:8000/stories \
  -H "Content-Type: application/json" \
  -d '{
    "title": "Dagon",
    "source_path": "data/dagon.txt"
  }'
```

Fetch by ID:

```bash
curl http://127.0.0.1:8000/stories/YOUR_STORY_ID
```

Negative checks:
- missing file path should return `400`
- missing story ID should return `404`
- malformed JSON should return `422`

## Common mistakes

- treating every failure as `400`
- hiding file-read failures behind vague error messages
- skipping `GET /stories/{id}` and moving on too early

## Done when

- you can create a story from pasted text or a local file
- `GET /stories/{id}` works
- error codes are intentional and explainable

## Read now

- Path params: https://fastapi.tiangolo.com/tutorial/path-params/
- Handling errors: https://fastapi.tiangolo.com/tutorial/handling-errors/
- `pathlib`: https://docs.python.org/3/library/pathlib.html

## Next phase

Move to [Phase 05 Tutorial: Retrieval without an LLM](Phase-05-Retrieval-without-an-LLM).
