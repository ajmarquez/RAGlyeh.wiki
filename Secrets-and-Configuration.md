# Secrets and Configuration

This page explains how to handle secrets, environment variables, and configuration in a beginner-friendly but correct way.

## What is a secret?

A secret is any value you should not publish in your repository or logs.

Examples:
- OpenAI API key
- Anthropic API key
- database password
- internal service token

## Why secrets matter

If you commit a real API key:
- other people can use it
- you can be billed for their usage
- you may need to revoke and replace the key

This is avoidable. Treat secrets as operational configuration, not source code.

## Rules for this project

- Never hardcode API keys in Python files.
- Never commit real keys to Git.
- Never paste keys into screenshots or wiki examples.
- Never log secrets in terminal output, traces, or error payloads.

## Recommended setup

Use:
- `.env` for local development
- `.env.example` to document required variables
- Pydantic settings or a small config module to load them

## Local file pattern

Good:
- `.env`
- `.env.example`

Bad:
- API keys directly in `app/main.py`
- API keys directly in route files

## Example environment variables

For early hosted-model experiments:

```env
OPENAI_API_KEY=your_key_here
OPENAI_MODEL=gpt-5-mini
```

Later, when you add embeddings:

```env
OPENAI_EMBEDDING_MODEL=text-embedding-3-small
```

If you use Ollama later:

```env
OLLAMA_BASE_URL=http://localhost:11434
OLLAMA_MODEL=qwen2.5:7b-instruct
```

## What goes in `.env.example`

`.env.example` should document names, not real values.

Example:

```env
OPENAI_API_KEY=
OPENAI_MODEL=gpt-5-mini
OPENAI_EMBEDDING_MODEL=text-embedding-3-small
```

Why:
- it tells future you what must exist
- it makes setup reproducible
- it avoids leaking secrets

## FastAPI and config

Your FastAPI routes should not read environment variables directly.

Better pattern:
- one config layer reads env vars
- routes use that config

Why:
- keeps secrets handling centralized
- makes testing easier
- avoids copying configuration logic into many files

## Good Python/FastAPI practice

Prefer:
- one settings or config module
- clear environment variable names
- fail fast if a required key is missing

Avoid:
- reading `os.getenv()` in many unrelated files
- silently falling back to broken defaults
- mixing secret loading with business logic

## Secret handling during Milestone C

At Milestone C:
- `POST /search` does not need secrets
- `POST /ask` does need model configuration if using a hosted LLM

That separation matters.

If `POST /search` is broken:
- it is not an API-key problem

If `POST /ask` is broken:
- it might be retrieval
- it might be prompt logic
- it might be missing or invalid API configuration

## Logging best practices

Safe to log:
- request IDs
- model name
- latency
- chunk IDs
- token counts if available

Do not log:
- raw API keys
- full authorization headers
- full prompts if they may contain sensitive data
- full story content once your project moves beyond public-domain texts

## Common beginner mistakes

- Putting real API keys in `requirements.txt`, README, or wiki examples
- Committing `.env`
- Printing configuration dictionaries directly
- Returning secret-bearing error payloads to API clients

## If a key is accidentally committed

Do this immediately:
1. revoke the key with the provider
2. generate a new key
3. update local `.env`
4. remove the leaked key from history later if needed

The most important step is revocation. Do not keep using a leaked key.
