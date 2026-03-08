# Milestone E Tutorial (Evaluation + Observability)

Goal: make quality and latency measurable so you can improve systematically.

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

## Why this matters

Without evals and observability, tuning is guesswork and regressions go unnoticed.

## Common mistakes

- Using only one eval type
- Tracking answer quality but ignoring latency/cost
- Not storing enough context to debug failures

## Self-check before Milestone F

- Can you identify exactly where a failed answer broke down?
- Can you compare two versions with measurable evidence?
- Are refusal behaviors tracked over time?

## Read now

- RAGAs: https://arxiv.org/abs/2401.01313
- OpenTelemetry traces: https://opentelemetry.io/docs/concepts/signals/traces/
- Lost in the Middle: https://arxiv.org/abs/2307.03172
