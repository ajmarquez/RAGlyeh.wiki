# OpenAI Setup and API Basics

This page explains what you actually need in order to use OpenAI for Milestone C and later milestones.

## When OpenAI enters the project

OpenAI is not needed for:
- Milestone A
- Milestone B
- `POST /search` in Milestone C

OpenAI is needed when:
- you build `POST /ask` with a hosted model
- you later add hosted embeddings in Milestone D

## What you need

- an OpenAI account
- API billing enabled
- an API key
- a local `.env` file

## Suggested beginner setup

For this project, a practical first setup is:
- generation model: `gpt-5-mini`
- embedding model later: `text-embedding-3-small`

Why:
- low cost
- simple API workflow
- good enough for a beginner RAG project

## What the OpenAI API actually does here

For Milestone C:
- you send the question plus retrieved chunks
- OpenAI returns a text answer

For Milestone D:
- you send chunk text
- OpenAI returns embeddings for vector search

Those are separate uses of the API.

## Local configuration

Example `.env`:

```env
OPENAI_API_KEY=your_key_here
OPENAI_MODEL=gpt-5-mini
OPENAI_EMBEDDING_MODEL=text-embedding-3-small
```

## Concept: generation model vs embedding model

They are not the same thing.

Generation model:
- used to write the answer

Embedding model:
- used to convert text into vectors for semantic retrieval

Do not confuse them.

## Concept: prompt

A prompt is the instruction and context you send to the model.

For Milestone C, your prompt should make the rules explicit:
- answer only from the provided context
- if the context is insufficient, say so
- do not invent support

## Concept: tokens

Providers usually charge by tokens, not by request count.

Roughly:
- input tokens are what you send
- output tokens are what the model returns

Why this matters:
- long chunks and large top-k values increase cost
- eval runs multiply usage

## Safe first integration path

1. Get `POST /search` working first.
2. Add a tiny model client wrapper.
3. Load model name and API key from configuration.
4. Send only one top chunk first.
5. Return answer plus citations.
6. Only then expand to top-k context.

This sequencing matters because it keeps failures isolated.

## What to do when the API call fails

Common failure sources:
- missing API key
- invalid key
- network issue
- model name typo
- malformed request payload

What to check first:
1. is the key loaded from `.env`?
2. is the model name correct?
3. is retrieval returning any usable chunks?
4. are you passing the context in the prompt the way you expect?

## Best practices for this project

- Keep model access in one small wrapper instead of spreading it through routes.
- Keep the route focused on HTTP behavior.
- Keep prompt construction explicit and inspectable.
- Keep the first integration small before you optimize.

## What not to do

- Do not build provider switching before your first provider works.
- Do not add embeddings before `POST /ask` works with keyword retrieval.
- Do not hide model failures behind generic "something went wrong" behavior while you are learning.

## What success looks like in Milestone C

You know your OpenAI setup is working when:
- the app can read the API key from configuration
- `POST /ask` returns a real answer
- the answer includes citations
- unsupported questions produce uncertainty instead of hallucinated answers
