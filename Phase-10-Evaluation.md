# Phase 10 Tutorial: Evaluation

Goal: make retrieval and answer quality measurable with a repeatable question set.

## Before you start

- Phase 09 complete
- retrieval and answer flows working end to end

## Tools, libraries, and services required

- local scripts
- a small curated eval dataset
- no external SaaS required for the first version

## Concepts first

### What is an eval?

An eval is a repeatable check that tells you whether the system improved, regressed, or failed in a predictable way.

### What is `hit@k`?

`hit@k` asks whether the correct supporting chunk was present in the top `k` retrieved results.

It measures retrieval, not full answer quality.

### Why save a baseline?

Because you need something concrete to compare against before tuning prompts or retrieval settings.

## What you are learning

- eval dataset design
- retrieval metrics versus answer metrics
- evidence-based iteration

## Step-by-step

1. Create `eval_questions.json`.
2. Start with a small set of questions by type:
   - factual
   - comparative
   - interpretive
   - unsupported/refusal
3. For retrieval evals, include the expected supporting chunk ID or IDs when possible.
4. Build a retrieval eval script that measures at least `hit@k`.
5. Build a simple answer eval script that checks:
   - refusal when unsupported
   - citation presence
   - basic answer sanity
6. Save a baseline report before tuning anything.

## Verification

- one command produces an eval report
- the report distinguishes retrieval failures from answer-generation failures
- you can point to one baseline file and compare future runs to it

## Common mistakes

- using only a tiny happy-path eval set
- measuring answer quality without first checking retrieval quality
- changing several variables without recording a baseline

## Done when

- you can run retrieval evals and answer evals repeatedly
- results are saved in a stable format
- you can explain what got better or worse

## Read now

- RAGAs paper: https://arxiv.org/abs/2401.01313
- TruLens RAG evaluation concepts: https://www.trulens.org/

## Next phase

Move to [Phase 11 Tutorial: Traces and Observability](Phase-11-Traces-and-Observability).
