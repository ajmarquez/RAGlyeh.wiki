# Phases 5-7 Tutorial (Retrieval MVP)

Goal: ship the first grounded answer flow with citations and refusal behavior.

This tutorial covers:
- Phase 5: Retrieval without any LLM
- Phase 6: Secrets and hosted model setup
- Phase 7: First grounded answer

## You need before starting

- Phases 3-4 complete
- at least one ingested story
- enough text to produce several chunks
- a decision about your first LLM provider

## Required tools and accounts

### For `POST /search`
- no external account required

### For `POST /ask`
- an LLM connection is required
- first good options:
  - OpenAI API key
  - Anthropic API key
  - local Ollama installation with a pulled model

If you are optimizing for the easiest beginner path, use one hosted provider first.

## What you are learning

- chunking and citation discipline
- lexical retrieval fundamentals
- grounded prompting and uncertainty handling
- model integration and secret handling

## Core principles

- Every answer should be traceable to retrieved text.
- "I don't know" is a quality behavior, not failure.
- Keep first retrieval simple; tune later.
- Build retrieval before making the model path more complex.

## Step-by-step

1. Define a chunk shape with `chunk_id`, `story_id`, `chunk_index`, and `text`.
2. Chunk stories with a simple fixed-size splitter first.
3. Add a chunk inspection/debug path if needed.
4. Build lexical retrieval endpoint (`POST /search`) without any LLM.
5. Build the first `POST /ask`:
   - retrieve context
   - pass context to model
   - return `answer` + `citations`
6. Add refusal when support is weak or missing.
7. Only after that, consider tuning chunk size or retrieval quality.

## Suggested implementation path

### Step C0: Chunk data shape
Give each chunk a stable identifier like `story_id:chunk_index`.

### Step C1: Fixed-size chunking
Start with:
- 800-1200 characters
- optional overlap later

Do not start with fancy splitting. You are validating the pipeline first.

Why fixed-size first:
- easier to implement
- easier to debug
- easier to compare across runs

### Step C2: Retrieval before generation
Build `POST /search` before `POST /ask`.

Why:
- it lets you test retrieval quality independently
- it tells you whether failure is in retrieval or generation

### Step C3: First model call
Your first `POST /ask` can be simple:
- use top 1 retrieved chunk
- strict prompt
- return `answer` and cited `chunk_id`

Suggested prompt behavior:
- answer only from the context
- if the answer is not supported, say you do not know
- do not invent details outside the context

### Step C4: Refusal behavior
Test unsupported questions on purpose. This is not a corner case.

### Step C5: Expand carefully
Only after the first answer path works:
- move from top 1 chunk to top k chunks
- consider overlap tuning
- improve lexical scoring

Do not add vectors yet. That belongs to Phases 8-9.

## Verification targets

- A query like "Innsmouth" returns relevant chunks in `POST /search`.
- `POST /ask` returns answer plus citations for supported questions.
- unsupported questions return uncertainty or refusal.
- you can inspect which chunks were used for one answer.

## OpenAI and secret-handling checkpoints

Before you debug answer quality, confirm:
- your API key is loaded from `.env`
- your model name is configured in one place
- your route is not hardcoding secrets
- a missing key fails clearly

## Why this matters

This is where your project becomes grounded QA instead of plain text generation.

## Common mistakes

- Returning answers without citations
- Letting model answer unsupported questions confidently
- Over-optimizing chunk strategy too early
- Trying to add Postgres or pgvector before retrieval works in memory
- Debugging the model before confirming `POST /search` is sane

## Minimum environment additions

If using a hosted provider:
- `.env`
- provider API key
- a small model client wrapper
- see [Secrets and Configuration](Secrets-and-Configuration)
- see [OpenAI Setup and API Basics](OpenAI-Setup-and-API-Basics)

If using Ollama:
- Ollama installed
- one local model pulled
- base URL configured in your app

## Self-check before Phase 8

- Can you inspect exactly which chunks supported an answer?
- Do unsupported queries refuse appropriately?
- Can you reproduce the same answer context twice?
- Do you understand which part needs an LLM connection and which part does not?
- Can you explain why `POST /search` should be debugged before `POST /ask`?

## Read now

- BM25 overview: https://en.wikipedia.org/wiki/Okapi_BM25
- RAG paper: https://arxiv.org/abs/2005.11401
- FastAPI response models: https://fastapi.tiangolo.com/tutorial/response-model/
- OpenAI quickstart: https://platform.openai.com/docs/quickstart
- Anthropic getting started: https://docs.anthropic.com/en/api/getting-started
- Ollama library: https://ollama.com/library
