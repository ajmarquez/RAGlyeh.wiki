# Phase 07 Tutorial: First Grounded Answer

Goal: build `POST /ask` so the system answers from retrieved context and returns citations.

## Before you start

- Phase 05 complete
- Phase 06 complete
- `POST /search` already working
- model connectivity already verified

## Tools, libraries, and services required

- retrieval pipeline from Phase 05
- provider setup from Phase 06

## Concepts first

### What does grounded mean?

It means the answer should be based on retrieved project data, not on general model memory.

### What is a citation here?

A citation is the chunk ID or chunk IDs that support the answer.

### Why is refusal behavior important?

Because when context is weak, a confident answer is worse than an explicit “I don’t know.”

## What you are learning

- prompt construction from retrieved context
- answer shaping with citations
- refusal behavior as a quality feature

## Step-by-step

1. Create request and response schemas for `POST /ask`.
2. Reuse retrieval from Phase 05 instead of inventing a separate path.
3. Start with top 1 chunk or a very small `top_k`.
4. Build a strict prompt that says:
   - answer only from the provided context
   - cite the chunk IDs used
   - say you do not know when the answer is unsupported
5. Call the provider client from Phase 06.
6. Return structured output such as:
   - `answer`
   - `citations`
7. Add a retrieval threshold or empty-result guard so unsupported questions can refuse early.

## Verification

Supported question:
- ask something clearly answered by a stored story
- confirm citations point to the retrieved chunks

Unsupported question:
- ask something not present in the stored stories
- confirm the system refuses or expresses uncertainty

## Common mistakes

- sending all stored text instead of retrieved context
- returning answers without citations
- debugging prompt quality before checking retrieval quality
- letting the model answer unsupported questions confidently

## Done when

- `POST /ask` returns `answer` plus `citations`
- unsupported questions refuse appropriately
- you can inspect which chunks supported one answer

## Read now

- RAG paper: https://arxiv.org/abs/2005.11401
- FastAPI response models: https://fastapi.tiangolo.com/tutorial/response-model/
- [OpenAI Setup and API Basics](OpenAI-Setup-and-API-Basics)

## Next phase

Move to [Phase 08 Tutorial: Persistence](Phase-08-Persistence).
