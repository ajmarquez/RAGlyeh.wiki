# Milestone E Tutorial (Evaluation + Observability)

Goal: make quality and latency measurable so you can improve systematically.

This tutorial covers:
- Phase 9: Evaluation
- Phase 10: Traces and observability

## You need before starting

- Milestone D complete
- a stable enough pipeline to run repeatedly
- a small question set you can curate manually

## Required libraries, tools, or services

- local scripts or commands to run repeated checks
- a place to store eval outputs
- a place to store traces

No external SaaS is required for the first version.

## Concepts first

### What is an eval?

An eval is a repeatable way to check system quality.

It answers:
- did the system improve?
- did it regress?
- which kinds of questions fail?

### What is `hit@k`?

`hit@k` asks:
- "Was the correct supporting item present in the top `k` retrieved results?"

It is a retrieval metric, not a full answer metric.

### What is a trace?

A trace is a record of what happened during one request.

It can include:
- request ID
- question
- retrieved chunks
- timings
- answer

That makes debugging possible.

## What you are learning

- eval design for literary QA
- grounded answer measurement
- operational observability fundamentals

## Core principles

- Measure by question type, not only overall score.
- Track both quality and latency.
- Use traces to localize failures.

## Step-by-step

1. Build eval set by type:
   - factual
   - comparative
   - interpretive
   - refusal/unsupported
2. Add retrieval metrics (`hit@k`, etc.).
3. Add full answer eval with citation checks.
4. Save baseline report.
5. Add request IDs and traces.
6. Log per request:
   - retrieval time
   - generation time
   - chunks retrieved
   - prompt tokens
   - completion tokens
   - refusal rate
7. Add simple trace inspection view.

## Suggested implementation path

### Step E0: Tiny eval set first
Start with a small question set, not a perfect one.

### Step E1: Retrieval-only measurement
Measure retrieval before judging answer quality.

### Step E2: Full answer checks
After retrieval metrics exist, add answer and citation checks.

### Step E3: Baseline storage
Save one baseline report before tuning anything.

### Step E4: Trace the request path
Store enough information to reconstruct why one answer happened.

## Why this matters

Without evals and observability, tuning is guesswork and regressions go unnoticed.

## Common mistakes

- Using only one eval type
- Tracking answer quality but ignoring latency/cost
- Not storing enough context to debug failures
- Changing prompts or retrieval settings without saving a baseline first

## Verification targets

- You can run one command and get an eval report.
- You can inspect one trace and understand what happened.
- You can compare two runs in a concrete way.

## Related docs for this milestone

- [RAG Mechanics by Milestone](RAG-Mechanics-by-Milestone)

## Self-check before Milestone F

- Can you identify exactly where a failed answer broke down?
- Can you compare two versions with measurable evidence?
- Are refusal behaviors tracked over time?

## Read now

- RAGAs: https://arxiv.org/abs/2401.01313
- OpenTelemetry traces: https://opentelemetry.io/docs/concepts/signals/traces/
- Lost in the Middle: https://arxiv.org/abs/2307.03172
