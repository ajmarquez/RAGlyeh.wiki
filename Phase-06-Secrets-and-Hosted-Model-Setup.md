# Phase 06 Tutorial: Secrets and Hosted Model Setup

Goal: add a safe configuration layer and verify that your app can talk to a model provider before you wire `/ask`.

## Before you start

- Phase 05 complete
- you have chosen a provider for your first model call

## Tools, libraries, and services required

Required:
- `.env`
- one model provider account or one local model runtime

Recommended for the FastAPI/Pydantic path:
- `pydantic-settings`

If you use OpenAI:
- OpenAI API key
- model name for generation, for example `gpt-5 mini`

## Concepts first

### What is a secret?

A secret is any value that should not be committed to the repository, such as an API key.

### Why use environment variables?

Because configuration changes by environment, and secrets should not live in source code.

### Why test provider connectivity before `/ask`?

Because Phase 07 should debug grounding behavior, not secret loading and account setup at the same time.

### Generation model versus embedding model

They are different tools.

- generation model: writes answers
- embedding model: turns text into vectors

Do not assume the same model does both jobs.

## What you are learning

- safe local secret handling
- configuration boundaries in a FastAPI app
- isolated external API testing

## Step-by-step

1. Add `.env` to your local machine and ensure `.gitignore` excludes it.
2. Add `.env.example` with placeholder keys and no real secrets.
3. Create a small settings layer, for example `app/core/config.py`.
4. Load values such as:
   - `OPENAI_API_KEY`
   - `OPENAI_CHAT_MODEL`
5. Keep those values in one place. Do not hardcode them in route files.
6. Create a small client wrapper such as `app/services/llm_client.py`.
7. Test one isolated provider call from a script or tiny internal test helper before touching `/ask`.
8. Make sure missing config fails clearly.

## Verification

You should be able to answer these questions with evidence:
- Is the API key loaded from the environment?
- Is the model name configured in one place?
- Does a missing key fail clearly?
- Can one test call succeed outside the request path?

## Common mistakes

- hardcoding secrets in Python files
- testing provider setup only through `/ask`
- committing `.env` accidentally
- mixing generation and embedding config together without naming them clearly

## Done when

- secrets are loaded from configuration, not hardcoded
- `.env.example` exists without real secrets
- one isolated model call succeeds or fails clearly

## Read now

- [Secrets and Configuration](Secrets-and-Configuration)
- [OpenAI Setup and API Basics](OpenAI-Setup-and-API-Basics)
- Pydantic settings: https://docs.pydantic.dev/latest/concepts/pydantic_settings/

## Next phase

Move to [Phase 07 Tutorial: First Grounded Answer](Phase-07-First-Grounded-Answer).
