# Milestone B Tutorial (First Usable API)

Goal: build a clean in-memory story API before introducing database complexity.

## What you are learning

- API contract design (input vs output models)
- endpoint behavior and status-code correctness
- practical validation and error handling

## Core principles

- Separate write models from read models.
- Return predictable errors (`400`, `404`, `422`).
- Keep persistence in-memory until contract is stable.

## Step-by-step

1. Create models (`StoryCreate`, `Story`).
2. Add in-memory store (`dict[str, Story]`).
3. Implement `POST /stories`:
   - validate text
   - generate ID
   - set `created_at`
   - return `201`
4. Implement `GET /stories`.
5. Implement `GET /stories/{id}` with `404` if missing.
6. Validate behavior in Swagger (`/docs`).

## Why this matters

Most backend issues later come from unclear contracts, not from missing infrastructure. This milestone locks API behavior first.

## Common mistakes

- Using one model for both request and response
- Returning `200` for everything
- Mixing DB concerns into basic API milestone

## Expected response rules

- malformed body -> `422`
- business validation fail (e.g. empty text) -> `400`
- missing story ID -> `404`
- successful create -> `201`

## Self-check before Milestone C

- Can you ingest and retrieve a story end-to-end?
- Are errors clear and intentional?
- Can you explain why each status code is used?

## Read now

- Request bodies/models: https://fastapi.tiangolo.com/tutorial/body/
- Path params: https://fastapi.tiangolo.com/tutorial/path-params/
- Error handling: https://fastapi.tiangolo.com/tutorial/handling-errors/
- Response model: https://fastapi.tiangolo.com/tutorial/response-model/
